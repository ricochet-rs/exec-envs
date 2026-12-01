# julia-alma-9

This exec environment is pinned to a digest from the 2026-12 release and is retained through at least 2030-01-01.
A rebuild may move it to a digest carrying operating system security fixes, while its R, Python, Julia, Quarto, Pandoc, and Typst versions stay as recorded below.

| Component        | Version                           |
| ---------------- | --------------------------------- |
| Operating system | AlmaLinux 9.9 (Chartreuse Bobcat) |
| R                | Not installed                     |
| Python           | Not installed                     |
| Julia            | 1.10.14,1.13.4                    |
| Quarto           | 1.11.9                            |
| Pandoc           | 3.10                              |
| Typst            | 0.15.1                            |
| Platforms        | linux/amd64; linux/arm64          |

The [Containerfile](./Containerfile) pins the current multi-platform image digest so repeated builds select the same environment.

- [Docker Hub](https://hub.docker.com/r/ricochetrs/julia-alma/tags?name=2026-12-9)
- [Ricochet Registry](https://reg.ricochet.rs/v2/exec-envs/julia-alma/manifests/2026-12-9)

Build the snapshot locally with:

```sh
docker build -t exec-env:julia-alma-9-2026-12 releases/2026-12/julia-alma-9
```
