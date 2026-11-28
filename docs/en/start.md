## Getting Started

We recommend installing `ki` globally on the Linux host you use to manage k8s day to day:

```bash
curl xabc.io/ki | bash
```

This installs `ki`, [`di`](en/di) and `kl` (which lists the hosts in `~/.ssh/config`) into `/usr/local/bin`, plus the shell integration `/etc/profile.d/zki.sh` (a prompt that shows the current kubeconfig, kubectl completion and more), which takes effect after you log in again. You can also download the files manually from [github.com/ywgx/ki](https://github.com/ywgx/ki) and place them anywhere on your `PATH`.

!> `ki` uses `/usr/bin/python3` as its interpreter by default. If python3 lives elsewhere on your host, edit the first line of `/usr/local/bin/ki`, `#!/usr/bin/python3`.

### Prepare Your kubeconfigs

Keep one kubeconfig file per cluster in `~/.kube/`, named `kubeconfig-<cluster>`, for example `kubeconfig-edge`, `kubeconfig-test` and `kubeconfig-hongkong`. ki maintains `~/.kube/config` as a symlink to the current cluster, and switching clusters changes where it points.

?> A single regular `~/.kube/config` works as is. ki keeps it as `~/.kube/config-0`.

## List the Namespaces of the Current Cluster

Run `ki` without arguments to list the Namespaces of the current cluster. The host below has 3 clusters, the `config` symlink currently points to `/root/.kube/kubeconfig-edge`, and the shell prompt shows the current kubeconfig in real time.

![](//static.xabc.io/ki/ki-1.png)

## Fuzzy Matching

Give `ki` any fragment of a Namespace name and it picks the closest match, then lists its Pods. Below, `ki sys` matches kube-system; `ki sy` would work just as well.

![](//static.xabc.io/ki/ki-2.png)

## Filtering

Type any string at `select:` to filter the list. You can keep typing to narrow it down further, for example by a keyword such as str, or by the machine 14.8 that a Pod runs on. Once a single Pod is left, press Enter to log in to it.

![](//static.xabc.io/ki/ki-3.png)

## Automatic $KUBECONFIG Switching

When no Namespace matches in the current cluster, ki looks through your other clusters in turn and switches `$KUBECONFIG` as soon as it finds one.

Below, we start in the edge cluster. After `ki test`, ki finds a non-empty Namespace named test in the test cluster and switches to it, and the prompt changes to kubeconfig-test.

![](//static.xabc.io/ki/ki-8.png)

## Manual $KUBECONFIG Switching

A Namespace may exist in several clusters, in which case you can name the cluster yourself. There are two ways: do it in one step with `ki $k8s.$ns`, or switch to the target cluster first with `ki -s`.

Below, `ki sys` shows kube-system of the test cluster, while `ki ho.sys` shows kube-system of the hongkong cluster. ki parses the two parts of `ho.sys` separately: `ho` matches kubeconfig-hongkong and `sys` matches kube-system.

![](//static.xabc.io/ki/ki-19.png)

With many clusters, run `ki -s` to list them all, filter the list and enter an index to switch. `ki -s ho` switches straight to the best match.

![](//static.xabc.io/ki/ki-20.png)

?> Every login session keeps its own current cluster, so switching in one terminal does not affect the terminals you already have open.

## Pod Actions

With the Pods listed, enter an index at `select:` to choose a Pod, optionally followed by an action. Without an action, ki logs in to the Pod.

?> Actions such as `es` and `ei` look up the Service and Ingress by the name of the workload, so we recommend giving a Deployment (StatefulSet), its Service and its Ingress the same name.

### `$index` Log In to a Pod

Enter the index and press Enter. bash is preferred, and sh is used when the image has no bash. If the image has no shell at all (distroless and the like), ki suggests [`$index dbg`](en/debug?id=index-dbg-debug-pods-without-a-shell) instead.

![](//static.xabc.io/ki/ki-4.png)

### `$index l` Follow Logs

Output starts from the latest 200 lines by default. A line count given after `l` is remembered and reused the next time you type a plain `l`.

![](//static.xabc.io/ki/ki-5.png)

### `$index l 10000` Set the Number of Log Lines

A number after `l` sets how many of the latest lines to start from.

![](//static.xabc.io/ki/ki-6.png)

### `$index l chunked` Filter Logs

A string after `l` filters the latest 1024 log lines for that string. `$index g chunked` filters the whole log, and `$index c chunked` also prints 10 lines of context around each match.

![](//static.xabc.io/ki/ki-7.png)

### `$index e` Edit the Owning Workload

ki works out which workload (Deployment, StatefulSet and so on) owns the Pod and opens it for editing.

![](//static.xabc.io/ki/ki-9.png)

### `$index es` Edit the Service of the Same Name

![](//static.xabc.io/ki/ki-10.png)

### `$index ei` Edit the Ingress of the Same Name

![](//static.xabc.io/ki/ki-11.png)

### `$index r` Restart

Runs a rollout restart on the workload that owns the Pod, rather than restarting this one Pod.

![](//static.xabc.io/ki/ki-12.png)

### `$index del` Delete the Pod

Deletes only this Pod. The workload normally brings up a replacement right away.

![](//static.xabc.io/ki/ki-13.png)

### `$index cle` Delete the Owning Workload

!> This deletes the workload that owns the Pod, which takes it offline for good, and asks for confirmation first. `cle` is deliberately three characters long so that you think about what it does and do not trigger it by accident.

![](//static.xabc.io/ki/ki-14.png)

### Pod Actions Quick Reference

| Action | Description |
|---|---|
| `$index` | Log in to the Pod, bash first, then sh |
| `$index l` / `$index l 500` / `$index 500` | Follow logs; the line count is remembered |
| `$index l xxx` / `g xxx` / `c xxx` | Filter logs: latest 1024 lines / whole log / whole log with 10 lines of context |
| `$index v` / `$index v 100` | Logs of the previous, crashed container (--previous) |
| `$index e` / `es` / `ei` | Edit the owning workload / the Service / the Ingress of the same name; likewise `eg` `eh` `eV` `eD` `eE` |
| `$index d` / `dp` / `ds` | Describe the owning workload / the Pod / the Service of the same name |
| `$index o` / `os` / `oi` | Save the owning workload / the Service / the Ingress of the same name as a yml file in the current directory |
| `$index r` / `$index u` | Rollout restart / rollout undo of the owning workload |
| `$index s3` | Scale the owning Deployment / StatefulSet to 3 replicas (asks for confirmation) |
| `$index del` / `delf` | Delete the Pod / force delete the Pod |
| `$index cle` / `destroy` | Delete the owning workload / together with the Service and Ingress of the same name (asks for confirmation) |
| `$index n` | ssh to the Node the Pod runs on |
| `$index dbg` | Enter a Pod without a shell through an ephemeral debug container, see [Debug](en/debug?id=index-dbg-debug-pods-without-a-shell) |

## Other Resources

Besides Pods, you can list Deployments, StatefulSets, DaemonSets, Services, Ingresses, ConfigMaps, Secrets, PVs, PVCs and more. These lists work much like the Pod list: filter, edit (`e`), describe (`d`), save as yml (`o`) and delete (`cle`, asks for confirmation).

| Command | Output |
|---|---|
| `ki test d` | Deployments |
| `ki test f` | StatefulSets |
| `ki test a` | DaemonSets |
| `ki test s` | Services |
| `ki test i` | Ingresses |
| `ki test c` | ConfigMaps |
| `ki test t` | Secrets |
| `ki test v` | PVs |
| `ki test p` | PVCs |
| `ki test e` | Events |
| `ki test j` / `b` / `r` / `q` | CronJobs / Jobs / ReplicaSets / ResourceQuota |
| `ki test g` / `h` | Gateways / HTTPRoutes |
| `ki test V` / `D` / `E` | Istio VirtualServices / DestinationRules / EnvoyFilters |
| `ki test A` | all resources |

## Quick Selection

Besides an index or a filter string, the selection list accepts the following symbols, which can also be followed by actions such as `l`, `e`, `r` and `del`:

- `[` shows the logs of the resource you have operated on most in the current cluster and Namespace, marked with a red `[` in the list.
- `]` shows the logs of the second most operated resource, marked with a blue `]` in the list.
- `~` `!` `@` `#` `$` and other symbols log in to the most operated resource.
- `:` selects the last item in the list. Pods are sorted by creation time, so this is the newest Pod.
- `*` refreshes the list every 3 seconds so you can watch resources change; `Ctrl+C` returns to the selection.

?> History is counted per owning workload, so the Pods of the same Deployment / StatefulSet are still selected after they are recreated under new names. When the current cluster and Namespace have no history yet, the newest item is selected.

![](//static.xabc.io/ki/ki-25.png)

## Node Actions

To look at the Nodes of a cluster, add the argument `n`: `ki test n` lists the Nodes. Note that the middle argument test still matches a Namespace, so what you get are the Nodes of the cluster that contains a non-empty Namespace test.

### `$index` Log In to a Node

Enter the index and press Enter to ssh to the host as root. We recommend adding the ssh public key of your control host to every Node so that you can log in directly.

![](//static.xabc.io/ki/ki-15.png)

### `$index e` Edit a Node

Likewise, `$index d` describes the Node and `$index o` saves it as a yml file.

![](//static.xabc.io/ki/ki-16.png)

### `$index c` Cordon, `$index u` Uncordon

These run `kubectl cordon` and `kubectl uncordon`.

![](//static.xabc.io/ki/ki-17.png)

## Advanced Usage

None of the following is required. Come back to it once you are comfortable with the basics.

### Namespace Feature Strings

When you run `ki`, the part of each Namespace name highlighted in purple is its feature string (computed with feature hashing). Typing just that short string is enough to match the Namespace.

![](//static.xabc.io/ki/hash.png)

### One Step: Log In, View Logs, Edit

Developers and DBAs often care about only a handful of Pods. `ki -i[leo] $ns $pod` goes straight to the target Pod in one step:

- `ki -i d sql` logs in to the Pod: `d` matches the Namespace and `sql` matches the most similar Pod.
- `ki -l d sql` follows the logs of the Pod.
- `ki -e d sql` edits the workload that owns the Pod; `-es` and `-ei` edit the Service and Ingress of the same name.
- `ki -o d sql` saves the workload that owns the Pod as a yml file; `-os` and `-oi` save the Service and Ingress of the same name.

![](//static.xabc.io/ki/ki-21.png)

### Directory Following

This is a management convention: keep the resource files of your clusters under a directory named `K8S`, one subdirectory per cluster, named after the cluster and optionally followed by a suffix. For example, `/cache/sys/K8S/hongkong-k8s` corresponds to `~/.kube/kubeconfig-hongkong`.

Once you are inside the `K8S` directory, ki follows your working directory: whichever cluster's subdirectory you enter, ki switches to that cluster. The prompt is shown in a different color while following, and highlights the switch when one happens. Your directory and your cluster always agree, which goes a long way towards preventing changes to the wrong cluster.

![](//static.xabc.io/ki/ki-22.png)

Sometimes you want to apply a yml file from the directory of cluster A to cluster B. Use `ki --l` to lock temporarily, which stops directory following and shows `(lock)` in the prompt, and `ki --u` to unlock. A lock is released automatically after 1 hour.

?> A lock only affects directory following, not the automatic switching that happens when a Namespace is matched. Switching clusters manually with `ki -s` also counts as a temporary lock.

![](//static.xabc.io/ki/ki-23.png)

## Operation History and Statistics

ki keeps its records in the `$HOME/.history/` directory:

- `YYYY-MM-DD` the operation log of each day, with the command, user, source IP and target cluster.
- `.kube_dict` statistics of cluster switches, `.last` the cluster you were on previously.
- `.pod_dict` the operation history of resources in each cluster and Namespace, used by quick selection such as `[` `]`.
- `.line` the log line count last given to `l`.

`ki --k` prints the most operated resources of each cluster and Namespace, along with the cluster switch statistics.

!> `.ns_dict` is the cache of non-empty Namespaces, which speeds up automatic switching. ki rebuilds it in the background when it notices that Namespaces have changed (disable this with `KI_AUTO_CACHE=false`), and `ki --c` rebuilds it manually.

![](//static.xabc.io/ki/ki-24.png)

## Sorting and Resource Usage

- `ki -r test` lists Pods sorted by restart count, to quickly find unstable Pods.
- `ki -t test` shows the resource usage of Pods sorted by memory, and `ki -t2 test` sorts by CPU. Both require metrics-server in the cluster.
- `ki -a` lists the Pods of the whole cluster, `ki -a s` lists the Services of the whole cluster, and so on for other resources.

## AI Analysis

- `ki --ai` collects the nodes, the Pod status of every Namespace, resource usage and recent events, and generates a cluster health report.
- `ki --ai question` answers operations and development questions. Generated scripts and config files are saved to `/tmp/ki/`.

?> Configure an OpenAI-compatible service with the `KI_AI_URL`, `KI_AI_KEY` and `KI_AI_MODEL` environment variables. The Python requests library is required.

## Environment Variables

| Variable | Description |
|---|---|
| `KI_AUTO_SWITCH=false` | Do not switch to another cluster when no Namespace matches in the current one |
| `KI_AUTO_CACHE=false` | Do not rebuild the Namespace cache in the background; manual `ki --c` still works |
| `KI_LINE` | Default number of log lines for `$index l` |
| `KI_DEBUG_IMAGE` | Debug image used by `$index dbg`, busybox by default |
| `KI_AI_URL` `KI_AI_KEY` `KI_AI_MODEL` | Address, key and model of the AI service |

## Help

`ki --h` shows every usage. In practice, logging in to Pods and viewing their logs covers 90% of daily work, and you can pick up the rest as you go.

![](//static.xabc.io/ki/ki-18.png)
