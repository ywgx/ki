## 2026-11-28

?> `v7.2` Fixed cluster keyword matching being thrown off by the home directory path

- `ki $k8s.$ns`, `ki -s keyword`, the filter of the `ki -s` list and directory following now match only the kubeconfig file name under `~/.kube`. They used to match the full path, so for non-root users the `/home/...` part made a keyword like `ho` match every cluster, and ki could switch to the wrong one

?> [di](en/di) `v2.1` The newest container sits at the bottom; faster startup and faster entering

- The list is ordered by creation time with the newest container at the bottom, where `:` selects it; the ID column is gone
- `docker ps` runs only once at startup, so the list appears sooner
- Entering a container no longer probes for a shell first and takes a single exec; containers without a shell fall back to the debug shell automatically

## 2026-10-01

?> `v7.1` Fixed lost history; faster login and log viewing

- Fixed using one cluster wiping the `[` `]` operation history of the other clusters
- Fixed `ki $k8s.$ns` not reaching the named cluster when the Namespace also exists in the current cluster
- Fixed an unknown action in the selection list running a wrong command; the available actions are shown instead
- `[` `]` prefer the workload of the same name, so a history entry for api no longer selects the Pods of api-gateway; the resources that `[` `]` will select are marked in the list
- Login and log viewing no longer query the owning resource and the container list up front, saving 1 to 2 API requests each time
- Logging in to a Pod prefers bash; the new `$index dbg` enters a Pod without a shell through an ephemeral debug container
- `Ctrl+C` returns to the selection while watching with `select: *`
- `ki --ai` fixes node versions and the event scope, queries the Pods of all Namespaces in one request, and adds a request timeout
- Companion [di](en/di) 2.0 released, simplifying Docker container management

## 2022-06-08

?> `v1.8` Smart sorting

## 2022-06-02

?> `v1.7` Sorting improvements

## 2022-05-31

?> `v1.6` Sorting improvements

## 2022-05-12

?> `v1.5` Bug fixes

## 2022-05-07

?> `v1.4` Updated, and yet it feels like nothing changed ~

## 2022-03-24

?> `v1.3` A fun upgrade that feels more natural in some scenarios

## 2022-03-22

?> `v1.2` `select: *` watches the resources of the current Namespace in real time; weighted kubeconfig switching

## 2021-12-14

- Added CronJob management

## 2021-12-13

?> `v1.1` List resources across all Namespaces

- `ki -a` lists the Pods of the whole cluster by default
- `ki -a s` lists the Services of the whole cluster
- `ki -a i` lists the Ingresses of the whole cluster
- `ki -a c` lists the ConfigMaps of the whole cluster
- `ki -a t` lists the Secrets of the whole cluster
- `ki -a v` lists the PersistentVolumes of the whole cluster
- `ki -a p` lists the PersistentVolumeClaims of the whole cluster
- `ki -a f` lists the StatefulSets of the whole cluster
- `ki -a a` lists the DaemonSets of the whole cluster

## 2021-12-12

- `$index c xxx` shows the 10 lines around each log line that matches a keyword
- `ki -k` prints operation history statistics

## 2021-12-11

?> `v1.0` Statistics of resource operation history

## 2021-12-10

?> `v0.9` Feature strings generated with the Feature Hashing algorithm

- `ki` also shows the [feature string](en/start?id=namespace-feature-strings) of each Namespace

## 2021-12-09

?> `v0.8` File cache of non-empty Namespaces

- `ki -c` detects the non-empty Namespaces of every k8s cluster and stores them in `~/.history/.ns_dict`, reducing `kubectl get ns` queries
- Added ResourceQuota management

## 2021-12-08

- Improved the fuzzy matching algorithm
- Show how long a switch took

## 2021-12-07

?> `v0.7` Faster lookup of non-empty Namespaces

- Improved the order in which the target Namespace is looked up, unified the single-cluster and multi-cluster logic, and reduced repeated queries (kubectl get pod). k8s has no direct way to tell whether a Namespace is empty. ki used to fuzzy-match the Namespace and then confirm, one by one with kubectl get pod, that it was non-empty before returning to the main loop. Now it fuzzy-matches the Namespace and returns to the main loop right away, where kubectl get pod lists the Pods; only when the output is empty does it go on to match a Namespace in the next cluster. Finding the target non-empty Namespace now takes a single effective kubectl get pod

## 2021-12-05

- Simplified the output of the underlying commands
- More accurate operation history
- Fewer calls to determine the type of a Pod

## 2021-12-04

?> `v0.6` Better matching of Pod history

- More precise detection of the type of the target Pod
- Extended Node handling (edit, describe)
- Added one-step operations (log in, view logs, edit)
