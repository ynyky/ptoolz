# Spec: configuration

## `config/project.json`

The single source of settings for `bin/build` and `bin/run`.

| Key | Type | Default value | Consumed by | Purpose |
|---|---|---|---|---|
| `name` | string | `ptoolz` | `bin/run` (read, unused) | project name |
| `path` | string | `work/ptoolz` | — | unused |
| `version` | string | `0.1.0` | `bin/build` | passed as `DEV_ENV_VERSION_ARG` (no effect, see [image.md](image.md)) |
| `git_base` | string | `github.com/ynyky` | — | unused |
| `docker.provider` | string | `docker` | — | unused |
| `docker.repo` | string | `docker.io/ynyky` | both | image repository |
| `docker.dev.name` | string | `ptoolz` | both | image name |
| `docker.dev.version` | string | `v1` | both (read, unused) | — |
| `docker.dev.tag` | string | `latest` | `bin/run` | default tag to run, pull or build |
| `docker.dev.persisted` | bool | `true` | `bin/run` | compared as the string `"false"`: when false, require a local image |
| `ptoolz.logging_level` | string | `warn` | — | unused |
| `ptoolz.domain` | string | `dev.example.com` | `bin/run` | only printed as the LB hostname |
| `kind.panel.ip` | IPv4 string | `192.168.90.11` | `bin/run` | added to host `lo` with sudo |
| `kind.network.mask` | CIDR | `192.168.91.0/24` | — | unused |
| `kind.network.gateway` | IPv4 | `192.168.91.1` | — | unused |

There is no schema validation. A missing key makes `jq -r` return the literal string `null`, and the scripts then use it, for example as the image name `null/null:null`.

## Per-user overrides: `me/`

Git-ignored. Nothing in it is required.

| Path | Effect |
|---|---|
| `me/.bashrc` | rcfile for the default interactive shell |
| `me/env` | `docker run --env-file` |
| `me/kube/config` | target of `KUBECONFIG` and `KUBE_CONFIG_PATH` (the env var is always set, even when the file is missing) |
| `me/helm` | target of `HELM_HOME` (the env var is always set) |

`me/env` is how credentials and tokens get into the container. Keep them there and never put them in `project.json` or the `Dockerfile`.

## Other config files

| File | Destination | Purpose |
|---|---|---|
| `config/apt_config` | `/etc/apt/apt.conf.d/99ptoolz` (baked into the image) | turns off apt date and validity checks |
| `config/init.lua` | **not installed** | neovim config (see [image.md](image.md)) |
| `requirements/python-requirements.txt` | installed with pip at build time | extra Python packages (`requests`) |
