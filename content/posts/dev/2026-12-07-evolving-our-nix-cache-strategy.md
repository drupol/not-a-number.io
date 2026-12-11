---
date: 2026-11-29
tags:
  - GitLab
  - Nix
  - CI
  - Caching
  - ncps
title: "Evolving Our Nix Cache Strategy"
featureimage: images/milky-way-2026.jpg
images:
  - images/milky-way-2026.jpg
featureimagecaption: "'Sa bia de sa palla', photo taken the 12th of August 2026, in a very nice place."
draft: false
---

{{< abbr title="Too Long; Didn't Read" >}}TL;DR{{</>}}: _We replaced our read-only Nginx proxy with [`ncps`] so one
server caches both upstream dependencies and our own builds. I also reworked our helper script in [GitLab CI] around
environment variables, added [`nix flake archive`] to cache flake inputs, and wired a Nix [`post-build-hook`] into our
custom container image. Together, these changes remove `--print-out-paths` and `checks.gitlab-cache` from our
repositories, enable verified signatures on our shared cache, and support uploads to 1 or more binary caches._

2 months ago, in [NixCon 2026], I wrote about my ~~struggles~~ adventures setting up a [Nix] cache in [GitLab CI] on
stateless runners. That setup worked well. It cut our pipeline duration from about 20 minutes to about 5 minutes and
stopped our runners from pulling the same build dependencies over the internet on every commit.

Once we rolled that setup out to more repositories, however, its limits became obvious. Our Nginx proxy could only
cache upstream files, and our CI scripts were tied to one local cache directory and one style of job.

In this follow-up, I walk through the new architecture, why we replaced Nginx with [`ncps`], how `nix-cache.sh` and
`post-build-hook.sh` work together, and the security and operational trade-offs that still require care.

<!--break-->

## Where the previous setup fell short

In the [previous setup]({{< ref "2026-10-04-nixcon-2026" >}}), each GitLab CI job called a helper script named
`gitlab-ci-nix-cache` in `before_script` and `after_script`:

- `before_script` received a single directory path (`"$CI_PROJECT_DIR/$NIX_CACHE_DIR"`) and added it as a local
  substituter (`file://...`) with priority `10`.
- The job script had to run `nix flake check --print-out-paths > nix-out-paths` to record the built store paths in a file.
- `after_script` read `nix-out-paths` and ran [`nix copy`] to copy those closures into `"$CI_PROJECT_DIR/$NIX_CACHE_DIR"`.
- GitLab CI automatically saves and restores the content of `"$CI_PROJECT_DIR/$NIX_CACHE_DIR"` on each build.

This approach solved the immediate problem, but it introduced 3 clear friction points:

1. **Every job had to remember `--print-out-paths`**: Each Nix command needed explicit flags and output redirection. If
   a job ran 2 Nix commands, the second redirection could overwrite the file. If a command did not support
   `--print-out-paths`, its outputs never reached the cache.
2. **Tight coupling to Nix >= 2.35**: We upgraded our base image to Nix 2.35 solely because `nix flake check` gained
   `--print-out-paths` in that release ([Nix 2.35 release notes]).
3. **One local directory only**: The helper script took a single positional directory argument. It could not configure
   multiple substituters or push build outputs to an internal {{< abbr title="Hypertext Transfer Protocol" >}}HTTP{{</>}}
   binary cache alongside the GitLab cache directory.

{{< alert icon="comment" >}}
Nothing exposes the shortcuts in a conference prototype faster than rolling it out to ten real repositories !
{{< /alert >}}

We needed a cleaner split of responsibilities. Each repository should stay focused on its own Nix code, while our
custom CI image and shared cache handle caching through environment variables.

{{< figure-code caption="Architectural shift from per-repository workarounds to a shared Nix binary cache" >}}

{{< mermaid >}}
flowchart LR
subgraph Before["Before (October 2026)"]
direction TB
B_JOB["CI job (--print-out-paths + cache.nix)"] --> B_DIR["Local .nix-cache (2GB)"]
B_JOB --> B_NGINX["Nginx proxy (read-only)"]
B_NGINX --> B_UP["cache.nixos.org"]
end
subgraph After["After (December 2026)"]
direction TB
A_JOB["CI job (plain Nix + post-build-hook)"] --> A_DIR["Local .nix-cache (priority 10)"]
A_JOB --> A_NCPS["ncps: proxy + signed cache (priority 20)"]
A_NCPS --> A_UP["cache.nixos.org (priority 40)"]
end
Before ==> After
{{< /mermaid >}}

{{< /figure-code >}}

## Replacing our Nginx proxy with `ncps`

In [NixCon 2026], our internal cache server (`internal-binary-cache`) was a plain Nginx HTTP caching proxy in front of
`cache.nixos.org`. It kept local copies of upstream files, **but it had 1 major limitation**: it could not store the
build outputs of our own internal projects built with Nix.

Because we run on a **self-managed corporate infrastructure**, hosted SaaS caches such as [Cachix] were out of scope.
Self-hosted upload caches such as [Celler] or raw S3 buckets handle build uploads, **but** they do not act as a
pull-through proxy for `cache.nixos.org`, which would leave us maintaining 2 separate services.

We replaced that Nginx-only proxy completely with [`ncps`] (Nix Cache Proxy Server). Moving to [`ncps`] gave us 4 clear
advantages:

1. **Pull-through proxy and writable binary cache in 1 service**: [`ncps`] fetches and caches store paths from
   `cache.nixos.org` on first request, just like Nginx did. With `allowPutVerb = true`, it also accepts HTTP `PUT`
   uploads from [`nix copy`], so CI jobs can push our own internal build outputs to the exact same server.
2. **Nix-aware caching**: Nginx treated every cached path as an opaque HTTP response. [`ncps`] understands Nix binary
   caches natively. It checks upstream signatures (`upstream.publicKeys`), manages `.narinfo` and NAR files properly,
   and can sign cached paths with its own key.
3. **Built-in {{< abbr title="Least Recently Used" >}}LRU{{</>}} garbage collection**: Instead of growing without
   limit, [`ncps`] enforces a maximum disk size (`maxSize`) and removes the least recently used paths on a schedule
   (`lru.schedule`). That lifts GitLab's 2GB cache ceiling for shared builds while keeping disk usage under control.
4. **Native NixOS module, no Nginx required**: Nixpkgs ships a built-in `services.ncps` NixOS module.

Our NixOS configuration for the cache server fits in one concise module:

<details>
<summary>Declarative NixOS configuration for <code>ncps</code> replacing our Nginx proxy</summary>

```nix {lineNos=inline}
{ config, lib, ... }:
{
  networking.firewall.allowedTCPPorts = [ 80 ];

  services.ncps = {
    enable = true;
    server.addr = ":80";
    analytics.reporting.enable = false;

    cache = {
      allowPutVerb = true;
      hostName = config.networking.hostName;
      maxSize = "400G";
      tempPath = "/var/lib/ncps/tmp";

      lru = {
        schedule = "30 19 * * 1-5";
        scheduleTimeZone = config.time.timeZone;
      };

      upstream = {
        publicKeys = [
          "cache.nixos.org-1:6NCHdD59X431o0gWypbMrAURkbJ16ZPMQFGspcDShjY="
        ];

        urls = [
          "https://cache.nixos.org"
        ];
      };
    };
  };
}
```

</details>

{{< alert icon="comment" >}}
Replacing a hand-tuned Nginx caching proxy with a declarative NixOS service that also accepts `nix copy` uploads and
cleans up after itself is hard to beat !
{{< /alert >}}

With [`ncps`] ready to serve both upstream dependencies and internal build outputs, the next step was to update our CI
scripts so pipelines could use one or several caches cleanly.

## Reworking `nix-cache.sh` around environment variables

On the CI side, the first change was to decouple `gitlab-ci-nix-cache` from GitLab's local cache directory.

Instead of taking a positional directory path, the script now accepts only one argument: `before_script` or
`after_script`. All configuration comes from 4 environment variables:

- `$NIX_CONF_EXTRA_SUBSTITUTERS`: a whitespace-separated list of [Nix store URLs] to append to `/etc/nix/nix.conf` as
  [`extra-substituters`]. Each {{< abbr title="Uniform Resource Locator" >}}URL{{</>}} can carry query parameters such
  as `?priority=10&trusted=true` or `?priority=20`.
- `$NIX_CONF_EXTRA_TRUSTED_PUBLIC_KEYS`: a whitespace-separated list of public keys to append to `/etc/nix/nix.conf` as
  [`extra-trusted-public-keys`]. This lets Nix check cryptographic signatures from caches such as [`ncps`] without
  bypassing signature verification.
- `$NIX_OUT_PATHS_FILE`: the file that stores the list of build output paths to publish during `after_script`, one per line.
- `$NIX_CACHE_UPLOAD_URL`: a whitespace-separated list of [Nix store URLs] that receive the build output closures, with
  optional parameters such as `?compression=zstd`.

> [!QUESTION] What is a closure ?
> In [Nix], the [closure] of a store path is that path together with every other `/nix/store` path it directly or
> indirectly references. For a build output, its closure represents the complete set of runtime dependencies (libraries,
> tools, scripts) needed to use it. That is why [`nix copy`] uploads entire closures rather than isolated paths: when a
> fresh CI runner fetches a cached output, it also gets everything required to run it.

This small interface change has a big effect. The script no longer knows or cares whether a cache is a local folder
(`file://...`), an internal HTTP binary cache (`http://...`) or an S3 bucket (`s3://...`). It speaks Nix store URLs
directly.

### Safe array parsing and opt-in behaviour

`$NIX_CONF_EXTRA_SUBSTITUTERS`, `$NIX_CONF_EXTRA_TRUSTED_PUBLIC_KEYS` and `$NIX_CACHE_UPLOAD_URL` can each hold several
values separated by spaces:

```bash {lineNos=inline}
local -a substituters=()
IFS=$' \t\n' read -r -d '' -a substituters < <(printf '%s\0' "$NIX_CONF_EXTRA_SUBSTITUTERS")
```

The script also treats every feature as **opt-in**. Small guard functions check whether each variable is set and
non-blank. In `before_script`, `$NIX_CONF_EXTRA_SUBSTITUTERS` and `$NIX_CONF_EXTRA_TRUSTED_PUBLIC_KEYS` are handled
independently: if either one is unset or blank, the script prints a short message and skips it cleanly. If
`$NIX_CACHE_UPLOAD_URL` is unset, `after_script` skips all cache publication cleanly. Otherwise, `after_script` runs 2
independent steps: `upload_out_paths` (skipped cleanly when `$NIX_OUT_PATHS_FILE` is unset or empty) and
`upload_flake_archive` (skipped cleanly when no `flake.nix` exists in the current directory).

### Collapsible GitLab CI log sections

Uploading hundreds of store paths produces long logs. To keep job output readable, `nix-cache.sh` wraps each
substituter setup, public key setup and cache upload in [GitLab CI custom collapsible sections]:

```bash {lineNos=inline}
section_start() {
  local name="$1"
  shift
  echo -e "\e[0Ksection_start:$(date +%s):${name}[collapsed=true]\r\e[0K$*"
}

section_end() {
  local name="$1"
  echo -e "\e[0Ksection_end:$(date +%s):$name\r\e[0K"
}
```

Because each section sets `[collapsed=true]`, GitLab hides the verbose output by default while still showing the
section header and its exact duration. If something goes wrong, I click the section to inspect the full log.

### Deduplication and best-effort multi-target uploads

In `after_script`, the script reads `$NIX_OUT_PATHS_FILE`, removes duplicate store paths with `sort -u` and ignores
blank lines. Deduplication matters now, because a job can run several Nix builds that append to the same file.

Next, the script loops through every URL in `$NIX_CACHE_UPLOAD_URL` and runs:

```bash {lineNos=inline}
if nix copy --to "$upload_url" "${out_paths[@]}"; then
  echo "Finished publishing build output closures to $upload_url"
else
  report_fail
  echo "Warning: failed to upload paths to $upload_url; continuing" >&2
fi
```

Notice the error handling. If an upload fails, the script prints a warning, closes the section and continues to the
next upload URL. It always returns `0`. A temporary network error on one cache server must not stop the script from
updating a second cache. It must not mark a valid build as failed either.

### Archiving flake inputs with `nix flake archive`

`nix copy` uploads build output closures, **but it does not upload flake inputs** (such as `nixpkgs`, `flake-parts` or
`treefmt-nix`). Nix fetches those source trees during flake evaluation, so normal build outputs rarely reference them
at runtime. Without caching them explicitly, every stateless runner has to download the flake inputs again on every
pipeline.

To handle this centrally in `after_script`, `nix-cache.sh` defines a second helper function, `upload_flake_archive`. When
`flake.nix` is present in the current directory, it runs [`nix flake archive`] against every target in
`$NIX_CACHE_UPLOAD_URL`:

```bash {lineNos=inline}
if nix flake archive --no-update-lock-file --to "$upload_url" .; then
  echo "Finished archiving flake inputs to $upload_url"
else
  report_fail
  echo "Warning: failed to archive flake inputs to $upload_url; continuing" >&2
fi
```

Passing `--no-update-lock-file` makes sure Nix never edits `flake.lock` during `after_script`. Just like `nix copy`,
each target runs inside its own collapsed GitLab CI section and logs a warning instead of failing the job on error.

<details>
<summary>Full source of <code>nix-cache.sh</code></summary>

```bash {lineNos=inline}
if [[ $# -ne 1 ]]; then
  echo "Usage: ${0##*/} {before_script|after_script}" >&2
  exit 2
fi

section_start() {
  local name="$1"
  shift
  echo -e "\e[0Ksection_start:$(date +%s):${name}[collapsed=true]\r\e[0K$*"
}

report_fail() {
  echo "!!!FAILED!!! with exit code $?"
}

section_end() {
  local name="$1"
  echo -e "\e[0Ksection_end:$(date +%s):$name\r\e[0K"
}

extra_substituters_enabled() {
  [[ -n ${NIX_CONF_EXTRA_SUBSTITUTERS:-} && -n ${NIX_CONF_EXTRA_SUBSTITUTERS//[[:space:]]/} ]]
}

extra_trusted_public_keys_enabled() {
  [[ -n ${NIX_CONF_EXTRA_TRUSTED_PUBLIC_KEYS:-} && -n ${NIX_CONF_EXTRA_TRUSTED_PUBLIC_KEYS//[[:space:]]/} ]]
}

out_paths_file_enabled() {
  [[ -n ${NIX_OUT_PATHS_FILE:-} && -n ${NIX_OUT_PATHS_FILE//[[:space:]]/} ]]
}

cache_upload_enabled() {
  [[ -n ${NIX_CACHE_UPLOAD_URL:-} ]]
}

upload_out_paths() {
  local -a upload_urls=("$@")

  if ! out_paths_file_enabled; then
    echo "No Nix out paths file configured; skipping build output publication"
    return 0
  fi

  if [[ ! -s $NIX_OUT_PATHS_FILE ]]; then
    echo "No build output paths found in $NIX_OUT_PATHS_FILE; skipping build output publication"
    return 0
  fi

  local sorted_paths
  if ! sorted_paths="$(sort -u "$NIX_OUT_PATHS_FILE")"; then
    echo "Warning: failed to read $NIX_OUT_PATHS_FILE; skipping build output publication" >&2
    return 0
  fi

  local -a out_paths=()
  local line
  while IFS= read -r line; do
    if [[ -n ${line//[[:space:]]/} ]]; then
      out_paths+=("$line")
    fi
  done <<<"$sorted_paths"

  if [[ ${#out_paths[@]} -eq 0 ]]; then
    echo "No build output paths found in $NIX_OUT_PATHS_FILE; skipping build output publication"
    return 0
  fi

  local index=0
  local upload_url
  local section_name
  for upload_url in "${upload_urls[@]}"; do
    index=$((index + 1))
    section_name="nix_cache_upload_${index}"

    section_start "$section_name" "Uploading Nix paths to cache ($upload_url)..."
    if nix copy --to "$upload_url" "${out_paths[@]}"; then
      echo "Finished publishing build output closures to $upload_url"
    else
      report_fail
      echo "Warning: failed to upload paths to $upload_url; continuing" >&2
    fi
    section_end "$section_name"
  done
}

upload_flake_archive() {
  local -a upload_urls=("$@")

  if [[ ! -f flake.nix ]]; then
    echo "No flake.nix found in current directory; skipping flake archive"
    return 0
  fi

  local index=0
  local upload_url
  local section_name
  for upload_url in "${upload_urls[@]}"; do
    index=$((index + 1))
    section_name="nix_flake_archive_${index}"

    section_start "$section_name" "Archiving flake inputs to cache ($upload_url)..."
    if nix flake archive --no-update-lock-file --to "$upload_url" .; then
      echo "Finished archiving flake inputs to $upload_url"
    else
      report_fail
      echo "Warning: failed to archive flake inputs to $upload_url; continuing" >&2
    fi
    section_end "$section_name"
  done
}

before_script() {
  local nix_conf="${NIX_CONF_FILE:-/etc/nix/nix.conf}"

  if extra_substituters_enabled; then
    local -a substituters=()
    IFS=$' \t\n' read -r -d '' -a substituters < <(printf '%s\0' "$NIX_CONF_EXTRA_SUBSTITUTERS")

    local index=0
    local substituter
    local section_name
    for substituter in "${substituters[@]}"; do
      index=$((index + 1))
      section_name="nix_extra_substituter_${index}"

      section_start "$section_name" "Setting up extra substituter ($substituter)..."
      if printf 'extra-substituters = %s\n' "$substituter" >>"$nix_conf"; then
        echo "Nix will use $substituter as an additional substituter"
      else
        report_fail
        section_end "$section_name"
        return 1
      fi
      section_end "$section_name"
    done
  else
    echo "No Nix extra substituters configured; skipping"
  fi

  if extra_trusted_public_keys_enabled; then
    local -a trusted_public_keys=()
    IFS=$' \t\n' read -r -d '' -a trusted_public_keys < <(printf '%s\0' "$NIX_CONF_EXTRA_TRUSTED_PUBLIC_KEYS")

    local index=0
    local public_key
    local section_name
    for public_key in "${trusted_public_keys[@]}"; do
      index=$((index + 1))
      section_name="nix_extra_trusted_public_key_${index}"

      section_start "$section_name" "Setting up extra trusted public key ($public_key)..."
      if printf 'extra-trusted-public-keys = %s\n' "$public_key" >>"$nix_conf"; then
        echo "Nix will trust $public_key as an additional public key"
      else
        report_fail
        section_end "$section_name"
        return 1
      fi
      section_end "$section_name"
    done
  else
    echo "No Nix extra trusted public keys configured; skipping"
  fi
}

after_script() {
  if ! cache_upload_enabled; then
    echo "No Nix cache upload target configured; skipping cache publication"
    return 0
  fi

  local -a upload_urls=()
  IFS=$' \t\n' read -r -d '' -a upload_urls < <(printf '%s\0' "$NIX_CACHE_UPLOAD_URL")

  if [[ ${#upload_urls[@]} -eq 0 ]]; then
    echo "No Nix cache upload target configured; skipping cache publication"
    return 0
  fi

  upload_out_paths "${upload_urls[@]}"
  upload_flake_archive "${upload_urls[@]}"

  return 0
}

case "${1:-}" in
before_script)
  before_script
  ;;
after_script)
  after_script
  ;;
*)
  echo "Usage: ${0##*/} {before_script|after_script}" >&2
  exit 2
  ;;
esac
```

</details>

This cleaned up cache configuration and upload, **but one big annoyance remained**: every CI job still had to pass
`--print-out-paths > nix-out-paths` by hand.

## Enter `post-build-hook`

Nix has a built-in answer for this problem: [`post-build-hook`].

When you set `post-build-hook` in `nix.conf`, Nix runs that executable automatically **after every successful local
build of a derivation**. Nix passes the newly built store paths to the hook through the `$OUT_PATHS` environment
variable (as a space-separated list).

> [!IMPORTANT]
> If a `post-build-hook` exits with a non-zero status code, Nix stops the build loop and fails the build. For this
> reason, the default script shown in the [official `post-build-hook` recipe] is not optimal in CI: it runs `nix copy`
> directly, so a failed upload aborts the entire job. In my view, a cache failure should never break a valid build. Our
> hook script therefore catches upload errors, prints a warning and always exits `0`.

In our custom Nix container image (`package.nix`), I packaged both scripts with [`writeShellApplication`] and
registered `post-build-hook.sh` directly inside `nixConf`:

<details>
<summary>Our custom Nix container image</summary>

```nix {lineNos=inline}
{
  lib,
  callPackage,
  coreutils,
  dockerTools,
  glab,
  inputs,
  nix,
  writeShellApplication,
  ...
}:
let
  nixCacheScript = writeShellApplication {
    name = "gitlab-ci-nix-cache";
    runtimeInputs = [
      coreutils
      nix
    ];
    text = builtins.readFile ./scripts/nix-cache.sh;
  };

  postBuildHook = writeShellApplication {
    name = "post-build-hook";
    runtimeInputs = [
      coreutils
      nix
    ];
    text = builtins.readFile ./scripts/post-build-hook.sh;
  };
in
dockerTools.buildImage {
  name = "custom-nix-image";

  fromImage = callPackage "${inputs.nix-docker}/docker.nix" {
    inherit nix;

    nixConf = {
      download-buffer-size = "524288000";
      experimental-features = "nix-command flakes";
      http-connections = 0;
      max-substitution-jobs = 0;
      post-build-hook = lib.getExe postBuildHook;

      trusted-users = [
        "root"
        "*"
      ];

      warn-dirty = "false";
    };

    extraPkgs = [
      glab
      nixCacheScript
      postBuildHook
    ];
  };
}
```

</details>

> [!WARNING] Container-only assumptions in `nixConf`
> The details in this configuration assume an **ephemeral, single-user CI container** with no `nix-daemon`:
>
> - **`trusted-users = [ "root" "*" ]`**: Inside an isolated, single-user container, this lets CI jobs configure
>   substituters freely. Do **not** copy `trusted-users = [ "*" ]` to a multi-user NixOS or Linux host running
>   `nix-daemon`, where trusted-user privileges are effectively equivalent to `root`.
> - **Environment variables in `post-build-hook`**: In single-user mode, Nix invokes `post-build-hook` directly from
>   the job process, so the hook inherits `$NIX_OUT_PATHS_FILE` and `$NIX_CACHE_UPLOAD_URL`. On a multi-user host using
>   `nix-daemon`, the daemon runs the hook under its own environment (as `root`), so client shell variables do not reach
>   the hook.

Putting `post-build-hook` in the image changed how our CI jobs look. A `nix flake check` job no longer needs
`--print-out-paths` or output redirection:

{{< tabs >}}

{{< tab label="Before" icon="code" >}}

```yaml {lineNos=inline}
nix-flake-check:
  image: $CI_REGISTRY/<group>/<project>/custom-nix-image:<tag>@sha256:<digest>
  script:
    - nix flake check --print-out-paths > nix-out-paths
```

{{< /tab >}}

{{< tab label="After" icon="code" >}}

```yaml {lineNos=inline}
nix-flake-check:
  image: $CI_REGISTRY/<group>/<project>/custom-nix-image:<tag>@sha256:<digest>
  script:
    - nix flake check
```

{{< /tab >}}

{{< /tabs >}}

This also fixes 3 limitations at once:

- **Plain Nix commands everywhere**: `nix flake check`, `nix build`, `nix run` and multi-step scripts all feed the
  cache automatically without extra flags.
- **Intermediate derivations included**: Nix invokes the hook after every local build, not only for the final top-level
  output.
- **No longer locked to Nix 2.35 for `--print-out-paths`**: Our image now uses the default Nix version from Nixpkgs,
  because our caching mechanism no longer depends on that command-line flag.

{{< alert icon="comment" >}}
The best caching code in a CI job script is no caching code at all !
{{< /alert >}}

## 1 hook, 3 behaviours

Once `post-build-hook` is in place, it opens the door to a clean trick: **let the same hook behave differently depending
on the environment variables set in the GitLab job**.

<details>

<summary>The complete <code>post-build-hook.sh</code> script</summary>

```bash {lineNos=inline}
[[ -n ${OUT_PATHS:-} ]] || exit 0

declare -a out_paths=()
IFS=$' \t\n' read -r -d '' -a out_paths < <(printf '%s\0' "$OUT_PATHS")
[[ ${#out_paths[@]} -gt 0 ]] || exit 0

if [[ -n ${NIX_OUT_PATHS_FILE:-} && -n ${NIX_OUT_PATHS_FILE//[[:space:]]/} ]]; then
  if ! mkdir -p "$(dirname "$NIX_OUT_PATHS_FILE")" || ! printf '%s\n' "${out_paths[@]}" >>"$NIX_OUT_PATHS_FILE"; then
    echo "Warning: failed to record paths to $NIX_OUT_PATHS_FILE; continuing" >&2
  fi
  exit 0
fi

[[ -n ${NIX_CACHE_UPLOAD_URL:-} ]] || exit 0

declare -a upload_urls=()
IFS=$' \t\n' read -r -d '' -a upload_urls < <(printf '%s\0' "$NIX_CACHE_UPLOAD_URL")
[[ ${#upload_urls[@]} -gt 0 ]] || exit 0

for upload_url in "${upload_urls[@]}"; do
  echo "Uploading paths to $upload_url: ${out_paths[*]}"
  if ! nix copy --to "$upload_url" "${out_paths[@]}"; then
    echo "Warning: failed to upload paths to $upload_url; continuing" >&2
  fi
done

exit 0
```

</details>

The decision flow is straightforward:

{{< figure-code caption="How `post-build-hook.sh` chooses its behaviour from environment variables" >}}

{{< mermaid >}}
flowchart TB

A["Nix finishes a local build and passes $OUT_PATHS"] --> B{"Is $OUT_PATHS empty?"}
B -- "Yes (no-op)" --> Z["Exit 0"]
B -- "No" --> C{"Is $NIX_OUT_PATHS_FILE set?"}
C -- "Yes" --> D["Deferred mode: append paths to $NIX_OUT_PATHS_FILE"]
D --> Z
C -- "No" --> F{"Is $NIX_CACHE_UPLOAD_URL set?"}
F -- "Yes" --> G["Immediate mode: run `nix copy ...` for each path and URL"]
F -- "No (no-op)" --> Z
G --> Z

{{< /mermaid >}}

{{< /figure-code >}}

Depending on which environment variables are present, the hook operates in one of 3 modes.

### Mode 1: Deferred batch mode (`$NIX_OUT_PATHS_FILE` is set)

When `$NIX_OUT_PATHS_FILE` is set, the hook does **not** upload anything during the build. It creates the parent
directory if needed, appends each store path from `$OUT_PATHS` to the file and exits `0` right away.

Later, when the job script finishes, `gitlab-ci-nix-cache after_script` reads `$NIX_OUT_PATHS_FILE`, removes duplicates
with `sort -u` and runs a single `nix copy` command per target URL. If `flake.nix` is present, it also runs
[`nix flake archive`] to upload the flake inputs to each target URL.

I prefer this mode for standard GitLab CI jobs for 3 reasons:

- **Minimal build-loop overhead**: Nix runs `post-build-hook` after each build. Appending a line to a local file takes
  a fraction of a millisecond, so it does not slow down the build loop.
- **Deduplicated, batched uploads**: Uploading once at the end avoids running `nix copy` dozens of times and groups all
  upload logs into collapsible sections.
- **Clean fit with GitLab's cache lifecycle**: GitLab runs [`after_script`] right before archiving the local cache
  directory, and it runs [`after_script`] on most job failures too (subject to `after_script`'s own timeout, and not on
  runner crashes or cancelled jobs). Note that GitLab only saves the `.nix-cache` archive on a failed job if you set
  `cache:when: always`, whereas uploads to a remote cache such as [`ncps`] happen directly during `after_script`.

### Mode 2: Immediate upload mode (`$NIX_OUT_PATHS_FILE` is unset, `$NIX_CACHE_UPLOAD_URL` is set)

If `$NIX_OUT_PATHS_FILE` is unset and `$NIX_CACHE_UPLOAD_URL` is set, the hook switches to **immediate upload mode**. As
soon as Nix builds a derivation, the hook runs `nix copy --to "$upload_url" "${out_paths[@]}"` for each URL in
`$NIX_CACHE_UPLOAD_URL`.

This mode opens the door to workflows where `after_script` is absent or too late:

- **Parallel and matrix builds**: Imagine a pipeline that builds 10 container images in parallel. While 2 jobs that
  start at the exact same instant can still race on the same derivation, immediate mode lets later or staggered sibling
  jobs reuse shared intermediate derivations as soon as the first runner finishes them.
- **Jobs without `after_script`**: Any job or standalone container run that uses our base image can populate a remote
  binary cache by setting a single environment variable (`$NIX_CACHE_UPLOAD_URL`).
- **Long-running builds**: If a job hits a runner timeout before `after_script` can run, derivations built earlier in
  the job are already safe in the remote binary cache.

### Mode 3: Disabled mode (neither variable is set)

If both `$NIX_OUT_PATHS_FILE` and `$NIX_CACHE_UPLOAD_URL` are unset, the hook exits `0` immediately and does nothing.
This guarantees that the same container image works cleanly in local tests, air-gapped jobs or any environment where
you do not want caching side effects.

> [!TIP]
> Both `post-build-hook.sh` and `nix-cache.sh` deliberately print warnings and exit `0` when an upload fails. **A
> binary cache is an optimisation**, so a cache outage should never break a valid build. The trade-off is observability:
> silent warnings can mask a broken cache unless you monitor `ncps` logs or upload failure rates, and setting explicit
> Nix network timeouts (such as `connect-timeout` and `stalled-download-timeout`) helps prevent a stalled server from
> hanging a job.

## Putting it together in GitLab CI

With both scripts in place, a GitLab CI job becomes much more capable while keeping the `script` section simple.
Compare the October 2026 configuration with the updated version:

{{< tabs >}}

{{< tab label="Before (October 2026)" icon="code" >}}

```yaml {lineNos=inline}
nix-flake-check:
  image: $CI_REGISTRY/<group>/<project>/custom-nix-image:<tag>@sha256:<digest>
  cache:
    key: "nix-$CI_COMMIT_REF_SLUG"
    fallback_keys:
      - "nix-$CI_DEFAULT_BRANCH"
    paths:
      - "$NIX_CACHE_DIR/"
  variables:
    NIX_CACHE_DIR: "$CI_PROJECT_DIR/.nix-cache"
  before_script:
    - gitlab-ci-nix-cache before_script "$NIX_CACHE_DIR"
  script:
    - nix flake check --print-out-paths > nix-out-paths
  after_script:
    - gitlab-ci-nix-cache after_script "$NIX_CACHE_DIR"
```

{{< /tab >}}

{{< tab label="After (December 2026)" icon="code" >}}

```yaml {lineNos=inline}
nix-flake-check:
  image: $CI_REGISTRY/<group>/<project>/custom-nix-image:<tag>@sha256:<digest>
  cache:
    key: "nix-$CI_COMMIT_REF_SLUG"
    fallback_keys:
      - "nix-$CI_DEFAULT_BRANCH"
    paths:
      - "$NIX_CACHE_DIR/"
  variables:
    NIX_CACHE_DIR: "$CI_PROJECT_DIR/.nix-cache"
    NIX_OUT_PATHS_FILE: "$CI_PROJECT_DIR/.nix-out-paths"
    NIX_CACHE_UPLOAD_URL: "file://$CI_PROJECT_DIR/.nix-cache?compression=zstd http://internal-binary-cache/upload?compression=zstd"
    NIX_CONF_EXTRA_SUBSTITUTERS: "file://$CI_PROJECT_DIR/.nix-cache?priority=10&trusted=true http://internal-binary-cache?priority=20"
    NIX_CONF_EXTRA_TRUSTED_PUBLIC_KEYS: "internal-binary-cache:<base64-public-key>"
  before_script:
    - gitlab-ci-nix-cache before_script
  script:
    - nix flake check
  after_script:
    - gitlab-ci-nix-cache after_script
```

{{< /tab >}}

{{< /tabs >}}

Look closely at `$NIX_CONF_EXTRA_SUBSTITUTERS`, `$NIX_CONF_EXTRA_TRUSTED_PUBLIC_KEYS` and `$NIX_CACHE_UPLOAD_URL`. All
3 variables accept **1 or several values**, separated by whitespace. In the job above, we configure **2** caches in
priority order, which creates a tiered binary cache:

1. **Priority 10 — Local GitLab cache (`file://$CI_PROJECT_DIR/.nix-cache`)**: Nix checks the local disk first. If GitLab
   already extracted the store path, Nix copies it locally without any network traffic.
2. **Priority 20 — Shared HTTP binary cache (`http://internal-binary-cache`)**: If the local cache misses (for example,
   on a brand-new project or after a cache eviction), Nix queries our shared [`ncps`] server and checks its
   cryptographic signatures against the public key in `$NIX_CONF_EXTRA_TRUSTED_PUBLIC_KEYS` (notice there is no
   `trusted=true` on this URL).
3. **Priority 40 — Upstream `cache.nixos.org`**: Only paths missing from all configured substituters ever leave our
   network.

In this job, `$NIX_CACHE_UPLOAD_URL` also lists 2 targets, so Nix writes compressed closures (`?compression=zstd`) to
both the local GitLab cache directory and the shared HTTP binary cache. Any job can adjust these variables to use a
single cache, add more caches, or turn uploads off.

From start to finish, a job running in deferred mode now follows these steps:

{{< steps >}}
{{< step number="1" title="Restore the GitLab cache" >}}GitLab restores `$CI_PROJECT_DIR/.nix-cache` using the branch key or `fallback_keys`.{{< /step >}}
{{< step number="2" title="Register substituters and public keys" >}}`gitlab-ci-nix-cache before_script` appends URLs from `$NIX_CONF_EXTRA_SUBSTITUTERS` and keys from `$NIX_CONF_EXTRA_TRUSTED_PUBLIC_KEYS` to `/etc/nix/nix.conf`.{{< /step >}}
{{< step number="3" title="Run plain Nix commands" >}}The job runs `nix flake check` or `nix build` with no `--print-out-paths` flags.{{< /step >}}
{{< step number="4" title="Record built store paths" >}}After each local build, `post-build-hook.sh` appends `$OUT_PATHS` to `$NIX_OUT_PATHS_FILE`.{{< /step >}}
{{< step number="5" title="Upload closures and flake inputs" >}}`gitlab-ci-nix-cache after_script` deduplicates `$NIX_OUT_PATHS_FILE` with `sort -u`, runs `nix copy` for each target in `$NIX_CACHE_UPLOAD_URL`, and runs `nix flake archive` when `flake.nix` is present.{{< /step >}}
{{< step number="6" title="Save the GitLab cache" >}}GitLab compresses and uploads `$CI_PROJECT_DIR/.nix-cache` for later pipelines.{{< /step >}}
{{< /steps >}}

The sequence diagram below shows the complete workflow across GitLab CI, our cache scripts and Nix. It covers cache
hits, cache misses, deferred uploads, immediate uploads and `after_script`:

{{< figure-code caption="End-to-end Nix build workflow in GitLab CI with binary cache management" >}}

{{< mermaid >}}
sequenceDiagram
participant CI as GitLab CI
participant Scripts as Cache Scripts
participant Nix as Nix

Note over CI: Start custom-nix-image container (/etc/nix/nix.conf and post-build-hook)
CI->>Scripts: Run gitlab-ci-nix-cache before_script
alt NIX_CONF_EXTRA_SUBSTITUTERS is set
Note over Scripts: Append each URL as extra-substituters to /etc/nix/nix.conf (one section per URL)
else Not set
Note over Scripts: Skip extra substituters
end
alt NIX_CONF_EXTRA_TRUSTED_PUBLIC_KEYS is set
Note over Scripts: Append each key as extra-trusted-public-keys to /etc/nix/nix.conf (one section per key)
else Not set
Note over Scripts: Skip extra trusted public keys
end
Scripts-->>CI: Return (exit 0, or 1 on write error)

CI->>Nix: Run script (nix flake check or nix build)
Note over Nix: Read /etc/nix/nix.conf (substituters, trusted public keys and post-build-hook)

loop More derivations are needed
alt Output is in a substituter cache (cache hit)
Note over Nix: Download NAR in priority order into /nix/store (no local build, hook does not run)
else Cache miss
Note over Nix: Build derivation locally and write OUT_PATHS to /nix/store
Nix->>Scripts: Run post-build-hook synchronously with OUT_PATHS
alt NIX_OUT_PATHS_FILE is set (deferred mode)
Note over Scripts: Create parent directory if needed and append OUT_PATHS to NIX_OUT_PATHS_FILE (warn on error)
else NIX_CACHE_UPLOAD_URL is set (immediate mode)
Note over Scripts: For each upload URL, run nix copy (warn and continue on error)
else Neither variable is set (disabled mode)
Note over Scripts: Do not upload
end
Scripts-->>Nix: Always exit 0 (never fail the build)
end
end
Nix-->>CI: Job script finishes

CI->>Scripts: Run gitlab-ci-nix-cache after_script (pass or fail)
alt NIX_CACHE_UPLOAD_URL is set
alt NIX_OUT_PATHS_FILE is set and non-empty
Note over Scripts: Read NIX_OUT_PATHS_FILE, remove duplicates (sort -u) and ignore empty lines
Note over Scripts: For each upload URL, open a section and run nix copy (warn and continue on error)
else No out paths to publish
Note over Scripts: Skip build output publication
end
alt flake.nix exists in current directory
Note over Scripts: For each upload URL, open a section and run nix flake archive --no-update-lock-file (warn and continue on error)
else No flake.nix
Note over Scripts: Skip flake archive
end
else NIX_CACHE_UPLOAD_URL is not set
Note over Scripts: Skip cache publication
end
Scripts-->>CI: Always exit 0
{{< /mermaid >}}

{{< /figure-code >}}

Want to skip GitLab's local directory cache completely and stream every build directly to the shared HTTP binary cache
instead ? You do not have to edit a single script. You simply configure the job without `$NIX_OUT_PATHS_FILE`, `cache`
or `after_script`.

Because `$NIX_OUT_PATHS_FILE` is unset, `post-build-hook.sh` runs in immediate upload mode and publishes each build
output as soon as Nix builds it. If you also want flake inputs archived in this mode, keep
`after_script: [gitlab-ci-nix-cache after_script]`: with `$NIX_OUT_PATHS_FILE` unset, `upload_out_paths` skips build
outputs and only `upload_flake_archive` runs. Same container image, same scripts, completely different caching
strategy.

## Farewell `checks.gitlab-cache`

At the end of [NixCon 2026], I left one question open: _could build-time tool dependencies reach our cache without a
synthetic `checks.gitlab-cache` derivation in every repository ?_

Back then, to keep `treefmt` formatters and flake inputs in GitLab's cache, I had to add a `cache.nix` module to each
project.

<details>
<summary>The <code>cache.nix</code> workaround from the previous article (now completely gone!)</summary>

```nix {lineNos=inline}
# cache.nix
{ inputs, ... }:
{
  perSystem =
    {
      config,
      lib,
      pkgs,
      ...
    }:
    {
      checks.gitlab-cache = pkgs.linkFarm "gitlab-cache" (
        [
          {
            name = "treefmt-wrapper-inputderivation";
            path = config.treefmt.build.wrapper.inputDerivation;
          }
        ]
        ++ lib.mapAttrsToList (name: input: {
          name = "inputs/${name}";
          path = input.outPath;
        }) (removeAttrs inputs [ "self" ])
      );
    };
}
```

</details>

That workaround did its job, but it had a real maintenance cost. Every repository needed its own `cache.nix` file. Each
time a project added a new check or tool, we had to remember to wire its `inputDerivation` into [`linkFarm`] and make
sure we never included `self` input by mistake.

At first, I thought `post-build-hook.sh` and our configured caches were enough to delete `checks.gitlab-cache` right
away. **That turned out to be a mistake.**

Deleting `checks.gitlab-cache` worked for build-time tools and intermediate derivations, **but it stopped caching our
flake inputs**. Why ? Because Nix does not build flake inputs locally as derivations; it fetches and unpacks them into
`/nix/store` during flake evaluation, even when the final build outputs are cache hits (see [NixOS/nix#9570] and
[this NixOS Discourse thread]). Since Nix never runs a local build for a flake input, `post-build-hook` never fires for
it, and normal build output closures do not include it either. Without the `inputs` entries from `checks.gitlab-cache`,
every fresh runner downloaded the flake inputs from upstream on every run.

Instead of bringing `cache.nix` back into every repository, I fixed the gap centrally by adding
`nix flake archive --no-update-lock-file --to "$upload_url" .` to `gitlab-ci-nix-cache after_script`.

Now **both** halves of the old `checks.gitlab-cache` workaround have clean, automatic replacements:

- `post-build-hook.sh` captures every locally built derivation automatically, including intermediate wrappers such as
  `treefmt`, not just the empty final output of a check. When `nix copy` runs, it copies the full runtime closures of
  those derivations to every cache listed in `$NIX_CACHE_UPLOAD_URL`, whether you configure 1 cache or several.
- `upload_flake_archive` runs [`nix flake archive`] in `after_script` to push the flake and all its locked inputs to
  every cache listed in `$NIX_CACHE_UPLOAD_URL`. On the next run, Nix fetches those `/nix/store/<hash>-source` paths
  directly from the substituters in `$NIX_CONF_EXTRA_SUBSTITUTERS` instead of downloading them from the internet.

Consuming repositories do not need `checks.gitlab-cache`, `inputDerivation` tricks or [`linkFarm`] plumbing anymore.
They keep their normal flake checks and let the CI image and configured caches handle both build outputs and flake
inputs.

{{< alert icon="comment" >}}
Less code is better code, and solving flake input caching once in `nix-cache.sh` instead of maintaining `cache.nix` in
every repository is a much cleaner win !
{{< /alert >}}

## Security, trade-offs and remaining caveats

This evolution removes most of the rough edges from our first version, **but it is not magic**. Below is an example
build log from a warm-cache pipeline (illustrative only), followed by the security and operational limits that still
some attention.

<details>
<summary>An example of a GitLab CI build log</summary>

```
Running with gitlab-runner 19.5.4 (676142bb) on <redacted>, system ID: <redacted>
Resolving secrets
Preparing the "docker-autoscaler" executor 00:02
Dialing instance i-04a6b7505f6e09fdf...
Instance i-04a6b7505f6e09fdf connected
Using Docker executor with image <redacted>/custom-nix-image:<tag>@sha256:<digest> ...
Using effective pull policy of [if-not-present] for container <redacted>/custom-nix-image:<tag>@sha256:<digest>
Using locally found image version due to "if-not-present" pull policy
Using docker image sha256:<digest> for <redacted>/custom-nix-image:<tag>@sha256:<digest> with digest <redacted>/custom-nix-image:<tag>@sha256:<digest> ...
Preparing environment 00:01
Using effective pull policy of [always] for container sha256:<redacted>
Running on <redacted> via <redacted>...
Running on CPU: AMD EPYC 7571 (avx, avx2)
Getting source from Git repository 00:01
Gitaly correlation ID: 01M9808RS2F8FQHWXS920MWQ32
Fetching changes with git depth set to 20...
Initialized empty Git repository in /builds/<redacted>/.git/
Created fresh repository.
Checking out 33ffc50c as detached HEAD (ref is main)...
Skipping Git submodules setup
Restoring cache 00:01
Checking cache for nix-main-protected...
Using presigned URL for cache download
Selecting primary cache URL                         primary_url=https://<redacted>/nix-main-protected
WARNING: file does not exist
Failed to extract cache
Checking cache for nix-main-protected...
Using presigned URL for cache download
Selecting primary cache URL                         primary_url=https://<redacted>/nix-main-protected
WARNING: file does not exist
Failed to extract cache
Executing "step_script" stage of the job script 00:36
Using effective pull policy of [if-not-present] for container <redacted>/custom-nix-image:<tag>@sha256:<digest>

$ gitlab-ci-nix-cache before_script
Setting up extra substituter (file:///builds/<redacted>/.nix-cache?priority=10&trusted=true)...
Nix will use file:///builds/<redacted>/.nix-cache?priority=10&trusted=true as an additional substituter
Setting up extra substituter (http://<internal-redacted-ip>?priority=20)...
Nix will use http://<internal-redacted-ip>?priority=20 as an additional substituter
Setting up extra trusted public key (<redacted>)...
Nix will trust <redacted> as an additional public key

$ nix flake check
evaluating flake...
copying path '/nix/store/6xr58mfvs42ixw6428x3vm9l5h88l2z7-source' from 'file:///builds/<redacted>/.cache'...
copying path '/nix/store/qmfsk97pj6aczmbna0mqk2465ihkl98x-source' from 'file:///builds/<redacted>/.cache'...
copying path '/nix/store/nn7wy3jyly4ab8rz6k3jgb1l48afh98c-source' from 'file:///builds/<redacted>/.cache'...
copying path '/nix/store/infyqbld1n6ksyf591v5d72n56f0003p-source' from 'file:///builds/<redacted>/.cache'...
copying path '/nix/store/mk5plyv9rrsck1mz8yjra5zphcjai2lj-source' from 'file:///builds/<redacted>/.cache'...
copying path '/nix/store/szg47x85332195zi9zy4ns6sg3zzjyqq-source' from 'file:///builds/<redacted>/.cache'...
copying path '/nix/store/qd8sw35iv1vxavbljvlakxyyndwq29jk-source' from 'file:///builds/<redacted>/.cache'...
copying path '/nix/store/sr0db3sf5w5898axapzsxklxqg3j2iyv-source' from 'file:///builds/<redacted>/.cache'...
copying path '/nix/store/bv9qz2vw6amni2wgcrfhv8ixrvyw4g0w-source' from 'file:///builds/<redacted>/.cache'...
copying path '/nix/store/l71j9r6cdv6srnfdsyp5k5jh0ij5ymmy-source' from 'file:///builds/<redacted>/.cache'...
checking flake output 'apps'...
checking app 'apps.x86_64-linux.watch-documentation'...
checking flake output 'checks'...
checking derivation checks.x86_64-linux.check-flake-file...
derivation evaluated to /nix/store/qn6b7qckqjfk7f196p9nc9l3jxs49fhl-check-flake-file.drv
checking derivation checks.x86_64-linux.treefmt...
derivation evaluated to /nix/store/jck5fzxypi9wh6bg7x29qr97zq86q1xl-treefmt-check.drv
checking flake output 'devShells'...
checking flake output 'formatter'...
checking derivation formatter.x86_64-linux...
derivation evaluated to /nix/store/ns148vmfcbm04mb0ppxzpa4dxj92s2pi-treefmt.drv
checking flake output 'legacyPackages'...
checking flake output 'nixosConfigurations'...
checking flake output 'nixosModules'...
checking flake output 'overlays'...
checking flake output 'packages'...
checking derivation packages.x86_64-linux.write-inputs...
derivation evaluated to /nix/store/x2ka6209kfk6s311rpbjx5ygglanrr4x-write-inputs.drv
checking derivation packages.x86_64-linux.write-lock...
derivation evaluated to /nix/store/xxz7b0z6vdvkax652kqr6wazjpqb29zj-write-lock.drv
checking derivation packages.x86_64-linux.write-flake...
derivation evaluated to /nix/store/f1hx9i88mpk16zxrxynfah9p77hzwg2z-write-flake.drv
checking derivation packages.x86_64-linux.documentation...
derivation evaluated to /nix/store/7571pb97p1jphm2ws421jfsmcnlfaxzq-mkdocs-flake-documentation.drv
checking flake output 'modules'...
warning: unknown flake output 'modules'
running 4 flake checks...
copying path '/nix/store/rp9ld1f6h83xmf2rb5fpib5wmr46fy9f-git-lfs-3.8.0' from 'http://<internal-redacted-ip>'...
...
copying path '/nix/store/54w4xy0gmniipg6fk3pqswpazl77210z-treefmt.toml' from 'http://<internal-redacted-ip>'...
building '/nix/store/iq4pnl4pvhn9gv76wbz8rccszzffr74s-inputDerivation-treefmt.drv'...
building '/nix/store/ns148vmfcbm04mb0ppxzpa4dxj92s2pi-treefmt.drv'...
building '/nix/store/jck5fzxypi9wh6bg7x29qr97zq86q1xl-treefmt-check.drv'...
all checks passed!
warning: The check omitted these incompatible systems: aarch64-darwin, aarch64-linux, armv6l-linux, armv7l-linux, i686-linux, powerpc64le-linux, riscv64-linux, x86_64-freebsd
Use '--all-systems' to check all.
Running after_script 00:08
Running after script...

$ gitlab-ci-nix-cache after_script
Uploading Nix paths to cache (file:///builds/<redacted>/.nix-cache?compression=zstd)...
Finished publishing build output closures to file:///builds/<redacted>/.nix-cache?compression=zstd
Uploading Nix paths to cache (http://<internal-redacted-ip>/upload?compression=zstd)...
Finished publishing build output closures to http://<internal-redacted-ip>/upload?compression=zstd
Archiving flake inputs to cache (file:///builds/<redacted>/.cache?compression=zstd)...
Archiving flake inputs to cache (http://<internal-redacted-ip>/upload?compression=zstd)...
Saving cache for successful
Creating cache nix-main-protected...
/builds/<redacted>/.nix-cache/: found 351 matching artifact files and directories
Using presigned URL for cache upload
Uploading cache.zip to https://<redacted>/nix-main-protected
Created cache
Cleaning up project directory and file based variables 00:00
Job succeeded
Duration 57 seconds
```

</details>

### Security and trust boundaries

1. **Signature laundering and branch trust boundaries (`requireTrustedSignature = true`)**: Our corporate GitLab instance
   is private with strict user onboarding (no anonymous or external merge requests), and network access to [`ncps`] is
   restricted by IP address to our GitLab runners. Even so, [`ncps`] currently accepts unsigned uploads and signs them
   with its own key (_a risk known as **signature laundering**_). Verifying [`ncps`]'s public key on download proves the
   path came from [`ncps`], not that the upload originated from a reviewed build. For stronger defence in depth,
   enabling `requireTrustedSignature = true` in [`ncps`] should be paired with exposing the CI signing private key only
   to **protected branches and tags** (e.g., via GitLab protected variables). That way, unreviewed feature branches can read
   from [`ncps`] without being able to write to it, preserving the same separation that GitLab enforces by default
   between protected and unprotected caches.
2. **Confidentiality of `self` with `nix flake archive`**: `nix flake archive` uploads the current repository (`self`)
   alongside its locked inputs. Moving from per-project GitLab caches to a shared [`ncps`] instance changes the
   confidentiality boundary: any runner or host that can read [`ncps`] can potentially fetch those archived source
   trees. In our setup, the projects sharing this [`ncps`] instance belong to the same internal access boundary, so this
   is _IMO_ acceptable. If you adopt this pattern across projects with different confidentiality levels, use separate [`ncps`]
   instances per trust boundary.

### Operational caveats

1. **`post-build-hook` does not run for substituted paths**: Nix only runs `post-build-hook` after a local build, not
   when it substitutes a prebuilt store path from an upstream cache. With [`ncps`] in `$NIX_CONF_EXTRA_SUBSTITUTERS`,
   the pull-through proxy caches those upstream paths automatically. However, if you use only a local `file://` cache
   with no pull-through proxy behind it, a substituted path reaches `.nix-cache` only if it belongs to the runtime
   closure of a locally built derivation.
2. **Keeping GitLab's local `.nix-cache` (`trusted=true`, 2GB limit and overhead)**: The local `file://` cache still
   requires `trusted=true` (_runners copy unsigned outputs into that folder_) and still fails with `EntityTooLarge` past
   2GB (with `nix flake archive` adding a small `self` tree on each commit). Removing it may even make builds faster:
   every job currently waits for GitLab to download and extract the entire cache archive before running, then
   re-compress and upload the whole directory at the end, whereas [`ncps`] only transfers the exact store paths each job
   needs. Once we measure `ncps`-only pipelines against the two-tier setup on the same repositories, retiring
   `.nix-cache` will remove the 2GB limit, the extra transfer overhead and the last `trusted=true` flag.
3. **Immediate mode adds per-build latency**: In immediate mode, Nix waits synchronously for `post-build-hook.sh` after
   each built derivation. For builds with many small derivations, deferred mode stays faster because it batches all
   transfers into one single `nix copy` call at the end.

## Wrapping up

Looking back at [NixCon 2026], the real win of this second iteration is not any single tool, but **where
responsibilities live**. Consuming repositories no longer maintain `cache.nix` files or wrap commands with
`--print-out-paths`. Instead, 1 custom Nix image, 2 small environment-driven scripts and 1 shared [`ncps`] service
handle upstream proxying, build outputs and flake inputs across every project.

2 concrete steps come next:

1. Sign build outputs on protected branches and enable `requireTrustedSignature = true` in [`ncps`] to close the
   signature laundering gap.
2. Benchmark `ncps`-only runs against the combined `.nix-cache` + `ncps` setup so we can retire GitLab's 2GB cache
   archive (and its remaining `trusted=true`) with real numbers.

[NixCon 2026]: {{< ref "2026-10-04-nixcon-2026" >}}
[Nix]: https://nixos.org/
[GitLab CI]: https://docs.gitlab.com/ci/
[Cachix]: https://www.cachix.org/
[`post-build-hook`]: https://nix.dev/manual/nix/stable/command-ref/conf-file.html#conf-post-build-hook
[official `post-build-hook` recipe]: https://nix.dev/guides/recipes/post-build-hook.html
[`nix copy`]: https://nix.dev/manual/nix/stable/command-ref/new-cli/nix3-copy.html
[`nix flake archive`]: https://nix.dev/manual/nix/stable/command-ref/new-cli/nix3-flake-archive.html
[`extra-substituters`]: https://nix.dev/manual/nix/stable/command-ref/conf-file.html#conf-extra-substituters
[`extra-trusted-public-keys`]: https://nix.dev/manual/nix/stable/command-ref/conf-file.html#conf-trusted-public-keys
[Nix store URLs]: https://nix.dev/manual/nix/stable/store/types/
[closure]: https://nix.dev/manual/nix/stable/glossary.html#gloss-closure
[Nix 2.35 release notes]: https://discourse.nixos.org/t/nix-2-35-0-released/78914
[GitLab CI custom collapsible sections]: https://docs.gitlab.com/ci/jobs/job_logs/#custom-collapsible-sections
[`after_script`]: https://docs.gitlab.com/ci/yaml/#after_script
[`fallback_keys`]: https://docs.gitlab.com/ci/caching/#use-a-fallback-cache-key
[`writeShellApplication`]: https://nixos.org/manual/nixpkgs/stable/#trivial-builder-writeShellApplication
[`linkFarm`]: https://noogle.dev/f/pkgs/linkFarm/
[`ncps`]: https://github.com/kalbasit/ncps
[NixOS/nix#9570]: https://github.com/NixOS/nix/issues/9570
[this NixOS Discourse thread]: https://discourse.nixos.org/t/provide-flake-nixpkgs-input-from-a-binary-cache/72577/4
[Celler]: https://github.com/celler-cache/celler
