# Spec: ptoolz image

Describes the image produced by `Dockerfile` as of the current `main`.

## Build stages

| Item | Value |
|---|---|
| Base image | `python:3.13.18-bookworm` (Debian 12) |
| Stage name | `code` (single stage; `bin/build` builds with `--target code`) |
| Architecture | amd64 only — every downloaded binary is the `amd64`/`x86_64` build |
| Build args | none declared (`bin/build` passes `DEV_ENV_VERSION_ARG`, but the Dockerfile has no matching `ARG`, so the value is unused) |

## Runtime environment

| Setting | Value |
|---|---|
| User | `dev`, uid `1000`, home `/home/dev`, shell `/bin/bash` |
| Groups | `sudo`, `kvm` |
| sudo | passwordless for the whole `sudo` group (`%sudo ALL=(ALL) NOPASSWD:ALL`) |
| WORKDIR | `/home/dev/ptoolz` (`$PTOOLZ_PATH`), owned by `dev` |
| Locale | `LANG=C.UTF-8`, `LC_ALL=C.UTF-8`, `LANGUAGE=en_US:en` |
| Go env | `GOPATH=/home/dev/go`, `GOMODCACHE=/home/dev/go/pkg/mod`, `GOCACHE=/tmp/.gocache` (all owned by `dev`) |
| PATH (prefix) | `/usr/local/bin:/usr/local/sbin:/usr/local/go/bin:/home/dev/go/bin:/opt/nvim-linux-x86_64/bin:` followed by the base image PATH |
| Entrypoint / CMD | inherited from the base image (`python3`); `bin/run` always passes an explicit command |

## APT configuration

- `config/apt_config` → `/etc/apt/apt.conf.d/99ptoolz`: turns off `Check-Valid-Until` and `Check-Date`, so apt works on hosts with a wrong clock.
- `ENV BASE_DATE` exists only to invalidate the layer cache. Change it to force a fresh `apt-get update/upgrade`.
- At build time the base image packages are upgraded (`apt-get upgrade -y`).

## Pinned tools

Versions are pinned through `ENV *_VERSION` unless noted otherwise.

| Tool | Version | Source | Integrity check |
|---|---|---|---|
| Docker CLI (`docker-ce-cli`) | 29.9.2 | download.docker.com apt repo (signed) | apt GPG |
| docker-compose | v5.6.1 | GitHub release binary → `/usr/local/bin` | none |
| Helm | 4.3.1 | get.helm.sh tarball | none |
| kubectl | 1.37.2 | dl.k8s.io | none |
| k9s | 0.51.0 | GitHub `.deb` | none |
| kind | 0.33.0 | GitHub binary | none |
| AWS CLI v2 | 2.39.0 | awscli.amazonaws.com zip | none |
| Session Manager plugin | 1.2.896.0 | S3 `.deb` | none |
| Terraform | **unpinned** (`TERRAFORM_VERSION=1.17.0` is set but apt installs latest `terraform`) | HashiCorp apt repo (signed) | apt GPG |
| mise | **unpinned** (latest) | mise apt repo (signed) | apt GPG |
| Trivy | 0.76.1 | GitHub `.deb` | none |
| eksctl | 0.231.0 | GitHub tarball | none |
| MinIO client `mc` | RELEASE.2025-08-13T08-35-41Z | GitHub release (the repo is archived) | **SHA-256 verified** |
| glab | 1.125.0 | GitLab release `.deb` | none |
| Packer | 1.16.2 (inline in the URL, no ENV) | releases.hashicorp.com zip | none |
| OCI CLI | 3.95.1 | pip | none |
| Go | 1.27.3 | go.dev tarball → `/usr/local/go` | none |
| gore, gopls | **unpinned** (`@latest`) | `go install` | Go checksum DB |
| Neovim | **unpinned** (`latest` release) | GitHub tarball → `/opt/nvim-linux-x86_64` | none |
| lazy.nvim | **unpinned** (default-branch HEAD) | `git clone` → `/opt/nvim-config/lazy/lazy.nvim` | none |
| Python packages | from `requirements/python-requirements.txt` (`requests`, unpinned) | pip | none |

`/etc/pip.conf` sets `break-system-packages = true`, so pip installs go into the system interpreter.

## APT packages (Debian bookworm, unpinned)

Build tools: `build-essential`, `cmake`, `pkg-config`, `g++`, `libyaml-dev`, `libpq-dev`.
Shell and utilities: `bash-completion`, `zsh`, `vim`, `less`, `man-db`, `tmux`, `jq`, `ripgrep`, `rsync`, `zip`, `unzip`, `lftp`, `uuid`, `xclip`, `yamllint`.
Networking: `curl`, `net-tools`, `dnsutils`, `telnet`, `iputils-ping`, `iproute2`, `socat`, `gridsite-clients`.
Database clients: `postgresql-client`, `redis-tools`, `default-mysql-client`.
Documents: `pandoc`, `plantuml`.
Runtime: `openjdk-17-jre-headless`.
Virtualization and display: `qemu-kvm`, `qemu-system-x86`, `qemu-utils`, `libvirt-daemon-system`, `tigervnc-standalone-server`.
Security and packaging: `ca-certificates`, `gnupg`, `gnupg2`, `gnupg-agent`, `apt-transport-https`, `software-properties-common`, `lsb-release`, `sudo`, `git-core`.

## Neovim

- `/opt/nvim-config` holds lazy.nvim and belongs to `dev`.
- `config/init.lua` sets up lazy.nvim with telescope, neo-tree (no icons), lualine, toggleterm (`<C-t>`), plus keymaps `<leader>ff/fg/fb/fh/e`. Neo-tree opens automatically on `VimEnter`.
- **The Dockerfile does not copy `config/init.lua` into the image.** It is only active if the user mounts or links it into `~/.config/nvim/init.lua`.

## Known gaps

These are recorded as observed and have not been fixed.

1. `TERRAFORM_VERSION` is declared but the install ignores it.
2. `DEV_ENV_VERSION_ARG` is passed at build time but no `ARG` consumes it.
3. Several tools are unpinned (mise, neovim, lazy.nvim, gore, gopls, `requests`, all apt packages), so the image cannot be rebuilt reproducibly.
4. Only `mc` has its checksum verified. Every other direct download trusts TLS alone.
5. The image is amd64 only, with no multi-arch support.
6. Files downloaded into `/` (`awscliv2.zip`, `packer.zip`, `trivy.deb`, `nvim-linux-x86_64.tar.gz`) are mostly deleted, except the neovim tarball, which stays in `/`.
7. lualine references the `tokyonight` theme, but the colorscheme plugin is commented out.
