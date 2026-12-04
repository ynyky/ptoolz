# Spec: `bin/build`

Builds the ptoolz image on the host.

## Usage

```bash
bin/build [local|release]   # default: local
```

## Inputs

These are read from `config/project.json` with `jq`. Paths are resolved from the script's real location, so it can be called from any directory.

| Key | Used as |
|---|---|
| `.docker.repo` | image repository prefix (`$repo`) |
| `.docker.dev.name` | image name (`$project`) |
| `.version` | value of `--build-arg DEV_ENV_VERSION_ARG` (unused by the Dockerfile) |
| `.docker.dev.version` | read but not used |

Host requirements: `bash`, `jq`, `docker`, `realpath`, `date`.

## Actions

| Action | Behavior |
|---|---|
| `local` | `docker build -t $repo/$project:latest <repo root> --target code --progress plain`, then prints `built $repo/$project:latest` |
| `release` | Same build, then also tags `$repo/$project:<timestamp>`, where the timestamp is `date +%Y_%m_%dT%H_%M_00Z` (local time, seconds fixed at `00`). Prints `Pushed $project, Tag: <timestamp>`. **Nothing is pushed**, because both `docker push` lines are commented out. |
| anything else | Prints `unknown action: '<action>'` and **exits 0** |

## Behavior details

- Runs with `set -e`, so a failed `docker build` or `jq` aborts the script.
- Before anything else it prints the resolved `bin/` path.
- With the default `project.json` the image is `docker.io/ynyky/ptoolz:latest`.

## Known gaps

1. `release` says "Pushed" but does not push.
2. The timestamp is labelled `Z` but is not UTC.
3. An unknown action does not return a non-zero exit code.
4. `bin/run build` and `bin/run release` duplicate this script with different behavior (see [run.md](run.md)).
