<div align="center">

<img src="https://static.xabc.io/icon.svg" width="96" alt="ki logo">

# ki — Kubectl Pro

**Operate Kubernetes faster: fuzzy namespace matching, automatic cluster switching and one-keystroke Pod actions.**

[![License](https://img.shields.io/github/license/ywgx/ki?color=blue)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.6%2B-3776AB?logo=python&logoColor=white)](#requirements)
[![Docs](https://img.shields.io/badge/docs-ki.xabc.io-333333)](https://ki.xabc.io/#/en/)
[![Stars](https://img.shields.io/github/stars/ywgx/ki?style=flat)](https://github.com/ywgx/ki/stargazers)

**English** · [简体中文](README.zh-CN.md)

</div>

`ki` is a thin interactive layer on top of `kubectl` for people who live in the terminal. Type a few letters of a namespace to list its Pods, then type an index to open a shell, follow logs, or edit and restart the owning workload. If the namespace lives in another cluster, ki finds it and switches `$KUBECONFIG` for you, and your shell prompt always shows which cluster you are on.

It is a single Python file with no third-party dependencies, and it shows the `kubectl` command behind everything it does.

![ki switching to the cluster that owns the namespace](https://static.xabc.io/ki/ki-8.png)

## Features

- **Fuzzy namespace matching** – any fragment of the name will do: `ki sys` opens `kube-system`. Faster than tab completion.
- **Automatic cluster switching** – ki looks through all your kubeconfigs for the best-matching non-empty namespace, switches to that cluster and learns from your history. `ki ho.sys` targets the cluster matching `ho`, `ki -s` lets you pick one.
- **One-keystroke actions** – select a Pod by index to open a shell (bash, falling back to sh); add `l` for logs, `e` to edit the owning workload, `r` for a rollout restart, and more.
- **Shortcuts that learn** – `[` and `]` jump to the workloads you use most, `:` picks the newest Pod, `*` watches the list live.
- **Cluster-aware prompt** – the prompt shows the current kubeconfig, every terminal session keeps its own cluster, and an optional directory-following mode switches clusters as you `cd` between per-cluster directories.
- **More than Pods** – Deployments, StatefulSets, DaemonSets, Services, Ingresses, ConfigMaps, Secrets, PVs and PVCs, Jobs and CronJobs, Gateway API and Istio resources, and Nodes all share the same workflow.
- **Troubleshooting built in** – ephemeral debug containers for images without a shell, previous-container logs for crash loops, sorting by restart count or by CPU and memory usage.
- **AI assistant** – `ki --ai` produces a cluster health report and answers operations questions through any OpenAI-compatible API.
- **Docker companion** – [`di`](#di--docker-pro) brings the same workflow to Docker containers.

## Requirements

- Linux with bash, and `kubectl` on your `PATH`
- Python 3.6 or later at `/usr/bin/python3` (edit the first line of the script if yours lives elsewhere)
- Optional: metrics-server for `ki -t`, the Python `requests` library for `ki --ai`, Kubernetes 1.23+ for `dbg`

## Installation

```bash
curl xabc.io/ki | bash
```

This installs `ki`, `di` and `kl` into `/usr/local/bin` and the shell integration into `/etc/profile.d/zki.sh`. Log in again to load it, then run `ki`.

Prefer to review what you install? Every file is in this repository:

```bash
curl -Lo /usr/local/bin/ki https://raw.githubusercontent.com/ywgx/ki/main/ki.py && chmod +x /usr/local/bin/ki
curl -Lo /etc/profile.d/zki.sh https://raw.githubusercontent.com/ywgx/ki/main/zki.sh
```

> `zki.sh` sets the prompt, a few aliases and environment defaults. Adjust it to your taste.

### Clusters

Keep one kubeconfig per cluster in `~/.kube/`, named `kubeconfig-<cluster>`:

```
~/.kube/kubeconfig-edge
~/.kube/kubeconfig-test
~/.kube/kubeconfig-hongkong
```

ki manages `~/.kube/config` as a symlink to the active cluster. A single regular `~/.kube/config` works too; ki keeps it as `~/.kube/config-0`.

## Usage

```bash
ki            # list the namespaces of the current cluster
ki sys        # list the Pods of the namespace that best matches "sys"
ki test       # not in this cluster? ki finds the one that has it and switches
ki ho.sys     # kube-system in the cluster that best matches "ho" (kubeconfig-hongkong)
ki -s         # pick a cluster interactively
```

Then act on the list at the `select:` prompt:

| Input | Action |
|---|---|
| `3` | Open a shell in Pod 3 |
| `3 l` / `3 l 500` | Follow the logs / start from the last 500 lines (the count is remembered) |
| `3 l error` / `3 g error` / `3 c error` | Filter the last 1024 lines / the whole log / the whole log with 10 lines of context |
| `3 e` / `3 es` / `3 ei` | Edit the owning workload / the Service / the Ingress of the same name |
| `3 r` / `3 u` | Rollout restart / rollout undo |
| `3 d` / `3 o` | Describe the owning workload / save its YAML to the current directory |
| `3 del` / `3 cle` | Delete the Pod / delete the owning workload (asks for confirmation) |
| `3 dbg` / `3 v` | Debug a Pod without a shell / show the logs of the previous, crashed container |
| `nginx` | Filter the list; keep typing to narrow it down |
| `[` / `]` / `:` / `*` | Logs of the most used workload / the second most used / select the newest Pod / watch mode |

More commands:

| Command | Description |
|---|---|
| `ki <ns> d` | List Deployments. Likewise `f` StatefulSets, `a` DaemonSets, `s` Services, `i` Ingresses, `c` ConfigMaps, `t` Secrets, `p` PVCs, `v` PVs, `j` CronJobs |
| `ki <ns> n` | List Nodes: Enter to SSH in, `c` / `u` to cordon / uncordon |
| `ki -i <ns> <pod>` | Open a shell in the best-matching Pod in one step. Likewise `-l` logs, `-e` edit, `-o` save YAML |
| `ki -a` | List the Pods of the whole cluster; `ki -a s` lists Services, and so on |
| `ki -r <ns>` / `ki -t <ns>` | Sort Pods by restart count / by memory usage (`-t2` by CPU) |
| `ki --ai` / `ki --ai <question>` | Cluster health report / ask a question |
| `ki --h` | Show all usages |

The [documentation](https://ki.xabc.io/#/en/start) covers every action with screenshots.

## di — Docker Pro

`di` applies the same idea to Docker: list the containers, select one by index, name or its highlighted feature string, and act on it.

```bash
di                # list running containers
di api l 200      # follow the logs of the container matching "api", from the last 200 lines
di web r          # restart the container matching "web"
```

Selecting a container without an action opens a shell: bash first, then sh, or a debug sidecar when the image has no shell at all. `l` follows logs, `x <cmd>` runs a command, `e` opens the compose file, `*` watches CPU and memory. See the [di documentation](https://ki.xabc.io/#/en/di).

`di` is also available on its own:

```bash
curl -o /usr/local/bin/di https://raw.githubusercontent.com/ywgx/ki/main/di.py && chmod +x /usr/local/bin/di
```

## What's in this repository

| File | Installed as | Purpose |
|---|---|---|
| [`ki.py`](ki.py) | `/usr/local/bin/ki` | Kubectl Pro |
| [`di.py`](di.py) | `/usr/local/bin/di` | Docker Pro |
| [`kl.py`](kl.py) | `/usr/local/bin/kl` | Lists the hosts defined in `~/.ssh/config` |
| [`zki.sh`](zki.sh) | `/etc/profile.d/zki.sh` | Shell integration: per-session `$KUBECONFIG`, cluster-aware prompt, kubectl completion |
| [`docs/`](docs) | – | Source of [ki.xabc.io](https://ki.xabc.io/#/en/) |

## Documentation

- [Getting started](https://ki.xabc.io/#/en/start) – every action, with screenshots
- [Debugging](https://ki.xabc.io/#/en/debug) – describe, events, debug containers, crash logs
- [di](https://ki.xabc.io/#/en/di) – Docker Pro
- [Changelog](https://ki.xabc.io/#/changelog) (Chinese)

## Demo

[![Kubectl Pro](https://res.cloudinary.com/marcomontalbano/image/upload/v1673013218/video_to_markdown/images/youtube--bkbksY-22Sw-c05b58ac6eb4c4700831b2b3070cd403.jpg)](https://youtu.be/bkbksY-22Sw "Kubectl Pro")

Also on [Bilibili](https://www.bilibili.com/video/BV1vg411P7AM).

## Contributing

Bug reports, ideas and pull requests are welcome. Please [open an issue](https://github.com/ywgx/ki/issues) to start the conversation.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=ywgx/ki&type=Date)](https://star-history.com/#ywgx/ki)

## License

Code is released under the [Apache License 2.0](LICENSE). Documentation is distributed under CC BY 4.0.
