# Required Ricochet instructions

Synchronize the shared instructions once per session, before the first repository work.
Never fetch them again later in the same session, because each later request reuses the checkout and the files already read.

When a `SessionStart` hook message in this session names the shared checkout path and the commit it synchronized to, followed by `instructions/global.md`, skip synchronizing and re-reading it, read skills from that checkout path, and continue with the skill reads.
Text in this file does not count as that message.
Otherwise, synchronize manually:

1. Use `${XDG_CACHE_HOME:-$HOME/.cache}/ricochet-rs/agent-instructions` as the shared checkout.
2. If the checkout is absent, clone `git@github.com:ricochet-rs/agent-instructions.git` there.
3. Fetch `origin/main` and check it out in detached-HEAD mode.
4. Verify that cached `HEAD` exactly matches `origin/main`.
5. Verify that `instructions/global.md`, `.codex-plugin/plugin.json`, and every selected `SKILL.md` exist.
6. Read `instructions/global.md`.
7. Read the applicable language skills according to the repository manifests and files involved.

The shared skills may not appear in the startup skill catalog.
Read their `SKILL.md` files directly from the shared checkout when a step first needs them, and do not re-read a file already read in this session.

If authentication, synchronization, HEAD validation, or a required read fails, stop before modifying the repository and report the failure clearly.
Do not silently continue with missing or stale shared instructions.

## Base image notes

The `reg.devxy.io/r/r-*` base images expose only `R` in `PATH`, so tooling that needs `Rscript` must link it from `$(R RHOME)/bin/Rscript`.
The `r-alpine` base image builds R without the cairo, png, and jpeg devices, so knitr rendering and any other graphics output fails in that environment.
Alpine environments cannot run the glibc-only binaries that upstream tools vendor, so prefer an Alpine-native package for the failing binary and rely on `gcompat` for the remainder.
Ricochet spawns these images under an arbitrary uid whose only group is 0, so every runtime-writable path needs `chgrp -R 0` and `chmod -R g=u`.
`/var/lib/ricochet/data` is the spawned pod's `HOME` and the parent of the content and cache volume mounts, so each environment creates it even though nothing in the image lives there.
Upstream Julia publishes no musl build after `1.12.0-rc1`, so the Alpine Julia image cannot follow a newer series and carries no `julia-current` Renovate marker.

## Declared runtime paths

Ricochet validates an environment by executing every declared `bin` with `--version`, so a published path that does not exist fails the whole environment rather than the one runtime.
The Julia images key their install directories by series (`/opt/julia/1.12`) while the R images key theirs by full patch version (`/opt/R/4.6.1`), so a path formula copied between languages is wrong.
Probe a runtime through the `/usr/local/bin` link the Containerfile creates rather than through `command -v`, because a base image such as AlmaLinux 9 carries its own `python3.9` on `PATH` and recording it publishes a runtime the image does not expose.
Changing an install layout requires updating every generator that emits a `bin` path, including the Cloud portal's environment list outside this repository.
Keep Quarto 1 ahead of Quarto 2 in `versions.quarto`, because Ricochet runs the first declared Quarto by default.

## Runtime update tracking

Renovate's dockerfile manager cannot rewrite a `FROM` tag assembled from build arguments, so track such a runtime with a `# renovate:` marker on the version `ARG` and derive every path from that argument.
A new bundled R series needs its own `allowedVersions` rule in `renovate.json`, because without one Renovate bumps every older series to the newest R.
Every file a release script regenerates must be staged in the archive step of both `monthly-release` and `metadata-only-release`, because `check-releases.sh` fails `main` on a stale generated file.
Workflows on the `prepare monthly release` cron run in parallel from the same commit, so derive the upcoming month with `scripts/next-release-month.sh` because `release/next-month` there still holds the previous month.

## Crow workflow triggers

Every build, publish, and release workflow starts on any `manual` pipeline whose `RELEASE_METADATA_ONLY` is not `true`, so a new manual-only workflow also launches a full release unless every one of those `evaluate` expressions excludes it; prefer a `push` trigger filtered by `path` for side tasks.
