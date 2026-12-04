# Spec: `bin/run`

Starts the ptoolz container. It also has secondary pull, build and release actions.

## Usage

```bash
bin/run                    # interactive shell
bin/run <cmd> [args...]    # run <cmd> in the container
bin/run update             # docker pull $repo/$project:$VERSION
bin/run build              # docker build + tag $VERSION
bin/run release <tag>      # build, push :latest and :<tag>
```

The first argument picks the action. Anything other than `update`, `build` or `release` is treated as a command to run in the container.

## Inputs

From `config/project.json`:

| Key | Used as |
|---|---|
| `.docker.repo`, `.docker.dev.name` | image `$repo/$project` |
| `.docker.dev.tag` | default image tag (`$VERSION` when the env var is unset) |
| `.docker.dev.persisted` | if `"false"`, requires the image to exist locally |
| `.kind.panel.ip` | IP added to the host `lo` interface |
| `.ptoolz.domain` | only printed |
| `.name` | read, not used |
| `.docker.dev.version` | read, not used |

From the environment: `VERSION` (overrides the tag), `SSH_AUTH_SOCK`, `HOME`, `USER`, `UID`.

From optional, git-ignored files under `me/`:

| File | Effect |
|---|---|
| `me/.bashrc` | with no arguments the shell is `/bin/bash --rcfile <repo>/me/.bashrc` |
| `me/env` | passed as `--env-file` |

## Host preconditions and side effects

These run on **every** invocation, including `update`, `build` and `release`, before the action dispatch.

1. If `persisted == "false"` and the image `$repo/$project:$tag` is not present locally, the script prints `Image is not built, please build it first. (run bin/build)` and exits 1.
2. If `lo` does not already have `.kind.panel.ip`, it runs **`sudo ip a add <ip> dev lo`**. The address is not removed on exit.
3. If the current user does not own `/var/run/docker.sock`, it runs **`sudo chown $UID /var/run/docker.sock`**. This changes ownership on the host.
4. If `xhost` exists, it runs `xhost +local:root`, which opens the X server to local root clients.
5. It prints the LB URLs `https://<kind ip>` and `https://<domain>`.

## Container run (default action)

`exec docker run -ti --rm --network host ...` with:

| Kind | Value |
|---|---|
| User | `-u dev` |
| Workdir | `$PTOOLZ_DIR` (the repo root path on the host) |
| Env | `VERSION`, `PTOOLZ_DIR`, `HELM_HOME=$PTOOLZ_DIR/me/helm`, `KUBECONFIG` and `KUBE_CONFIG_PATH=$PTOOLZ_DIR/me/kube/config`, `DISPLAY=:0`, `HOME=$HOME` (host home), `SSH_AUTH_SOCK=/ssh-agent` |
| Mounts | `$SSH_AUTH_SOCK:/ssh-agent`, `$HOME/.ssh:/home/dev/.ssh`, `/var/run/docker.sock`, `/home/$USER:/home/$USER`, `/home/$USER/projects/ptoolz:/home/$USER/projects/ptoolz`, and the GPG socket dir → `/run/user/1000/gnupg` (when `gpgconf` is on the host) |
| Devices | `/dev/kvm`, plus `--group-add` of the host `kvm` GID |
| Network | host |

The full `docker run` command line is printed before `exec`.

## Secondary actions

| Action | Behavior |
|---|---|
| `update` | `docker pull $repo/$project:$VERSION` |
| `build` | `docker build -t $repo/$project:latest <repo root>` (no `--target`), then tags `:$VERSION` |
| `release <tag>` | build, `docker push :latest`, tag and `docker push :<tag>`. Unlike `bin/build release`, this one **does push**. |

## Implicit contracts

- Host paths have to match inside the container. `$HOME` and the repo path are mounted at the same locations, and the workdir is the host repo path, so the repo must sit under `/home/$USER`.
- The host user is assumed to have uid 1000 so that files written as `dev` belong to them.
- Requires Linux with `ip`, `sudo`, `jq`, `docker`, `getent`, `readlink -f`, and a `kvm` group (`getent group kvm` must succeed, otherwise `--group-add` gets an empty value).

## Known gaps

1. The `sudo` side effects run even for `update`, `build` and `release`.
2. The loopback device is hard-coded (there is a `TODO` in the code).
3. `$DEV_VOLUME` is referenced but never set.
4. The `docker run` command is built as a string and word-split, so paths with spaces break.
5. `bin/run release` with no `<tag>` tags and pushes `$repo/$project:` (an empty tag), which fails.
6. Because the first argument always picks the action, you cannot run a container command literally named `update`, `build` or `release`.
7. `xhost +local:root` is left enabled after the container exits.
