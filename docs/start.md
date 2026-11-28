## 即刻开始

推荐在日常管理 k8s 的 Linux 主机上全局安装 `ki`：

```bash
curl xabc.io/ki | bash
```

上面的指令会把 `ki`、[`di`](di) 和 `kl`（列出 `~/.ssh/config` 中的主机）安装到 `/usr/local/bin`，并安装终端集成脚本 `/etc/profile.d/zki.sh`（提示符显示当前 kubeconfig、kubectl 自动补全等），重新登录终端后生效。也可以从 [github.com/ywgx/ki](https://github.com/ywgx/ki) 手动下载，按自己的习惯放到可执行路径中。

!> `ki` 默认的解释器路径是 `/usr/bin/python3`。如果主机上的 python3 不在这个位置，修改 `/usr/local/bin/ki` 第一行的 `#!/usr/bin/python3` 即可。

### 准备 kubeconfig

每个集群一个 kubeconfig 文件，放在 `~/.kube/` 下并命名为 `kubeconfig-<集群名>`，例如 `kubeconfig-edge`、`kubeconfig-test`、`kubeconfig-hongkong`。`~/.kube/config` 由 ki 维护为指向当前集群的软链接，切换集群时改变的就是它的指向。

?> 只有一个普通的 `~/.kube/config` 也可以直接使用，ki 会把它保留为 `~/.kube/config-0`。

## 列出当前集群的 Namespace

不带参数执行 `ki`，列出当前集群的 Namespace。下图的主机上有 3 个集群，`config` 软链接当前指向 `/root/.kube/kubeconfig-edge`，终端提示符也实时显示着当前的 kubeconfig。

![](//static.xabc.io/ki/ki-1.png)

## 相似匹配

`ki` 后面跟上 Namespace 名称的任意片段，ki 会选出最相似的 Namespace，并列出其中的 Pod。下图中 `ki sys` 匹配到 kube-system，实际上输入 `ki sy` 也可以。

![](//static.xabc.io/ki/ki-2.png)

## 过滤搜索

在 `select:` 中输入任意字符串即可过滤列表，并且可以连续输入，不断缩小范围，比如过滤某个关键字 str，或者运行在某台机器 14.8 上的 Pod。过滤到只剩一个 Pod 时，直接回车即可登录。

![](//static.xabc.io/ki/ki-3.png)

## 自动切换 $KUBECONFIG

当前集群找不到匹配的 Namespace 时，ki 会依次到其他集群中查找，找到后自动切换 `$KUBECONFIG`。

下图中起初位于 edge 集群，执行 `ki test` 后，ki 在 test 集群找到了非空的 Namespace test 并完成切换，终端提示符随之变为 kubeconfig-test。

![](//static.xabc.io/ki/ki-8.png)

## 主动切换 $KUBECONFIG

同一个 Namespace 可能在多个集群中都存在，这时可以主动指定集群。有两种方式：用 `ki $k8s.$ns` 一步到位，或者先用 `ki -s` 切换到目标集群。

下图中 `ki sys` 查看的是 test 集群的 kube-system，而 `ki ho.sys` 查看的是 hongkong 集群的 kube-system。ki 把 `ho.sys` 拆开解析：`ho` 相似匹配到 kubeconfig-hongkong，`sys` 相似匹配到 kube-system。

![](//static.xabc.io/ki/ki-19.png)

集群很多时，执行 `ki -s` 列出全部集群，过滤后输入序号完成切换；也可以用 `ki -s ho` 直接切换到最匹配的集群。

![](//static.xabc.io/ki/ki-20.png)

?> 每个登录会话各自保持当前集群，在一个终端里切换，不会影响其他已经打开的终端。

## Pod 的系列动作

列出 Pod 后，在 `select:` 中输入序号选中一个 Pod，后面可以跟一个动作；不跟动作时默认登录。

?> `es`、`ei` 等动作按工作负载的名称查找同名的 Service、Ingress，所以建议 Deployment（StatefulSet）、Service、Ingress 三者的命名保持一致，简洁明了。

### `$index` 登录 Pod

输入序号后回车即可登录。优先使用 bash，镜像中没有 bash 时使用 sh；镜像里没有任何 shell（distroless 等）时，ki 会提示改用 [`$index dbg`](debug?id=index-dbg-调试没有-shell-的-pod)。

![](//static.xabc.io/ki/ki-4.png)

### `$index l` 查看实时日志

默认从最新的 200 行开始输出。在 `l` 后指定过的行数会被记住，下次直接 `l` 时沿用。

![](//static.xabc.io/ki/ki-5.png)

### `$index l 10000` 指定日志行数

`l` 后面加一个数字，表示从最新的多少行开始输出。

![](//static.xabc.io/ki/ki-6.png)

### `$index l chunked` 过滤日志

`l` 后面加一个字符串，表示在最新的 1024 行日志中过滤该字符串。`$index g chunked` 在全部日志中过滤，`$index c chunked` 还会输出匹配行前后各 10 行。

![](//static.xabc.io/ki/ki-7.png)

### `$index e` 编辑所属工作负载

ki 自动识别 Pod 所属的工作负载（Deployment、StatefulSet 等），并进入编辑模式。

![](//static.xabc.io/ki/ki-9.png)

### `$index es` 编辑同名 Service

![](//static.xabc.io/ki/ki-10.png)

### `$index ei` 编辑同名 Ingress

![](//static.xabc.io/ki/ki-11.png)

### `$index r` 重启

对 Pod 所属的工作负载执行 rollout restart，而不是只重启这一个 Pod。

![](//static.xabc.io/ki/ki-12.png)

### `$index del` 删除 Pod

只删除这一个 Pod，工作负载通常很快就会拉起一个新的 Pod。

![](//static.xabc.io/ki/ki-13.png)

### `$index cle` 删除所属工作负载

!> 删除的是 Pod 所属的工作负载，相当于彻底下线，执行前需要确认。`cle` 特意设计成三个字符，希望你清楚这个动作的含义，减少误操作。

![](//static.xabc.io/ki/ki-14.png)

### Pod 动作速查

| 动作 | 说明 |
|---|---|
| `$index` | 登录 Pod，优先 bash，其次 sh |
| `$index l` / `$index l 500` / `$index 500` | 实时日志，指定的行数会被记住 |
| `$index l xxx` / `g xxx` / `c xxx` | 日志过滤：最新 1024 行 / 全部日志 / 全部日志并输出前后 10 行 |
| `$index v` / `$index v 100` | 上一次崩溃退出的容器日志（--previous） |
| `$index e` / `es` / `ei` | 编辑所属工作负载 / 同名 Service / 同名 Ingress，同理 `eg` `eh` `eV` `eD` `eE` |
| `$index d` / `dp` / `ds` | describe 所属工作负载 / Pod / 同名 Service |
| `$index o` / `os` / `oi` | 把所属工作负载 / 同名 Service / 同名 Ingress 输出为当前目录下的 yml 文件 |
| `$index r` / `$index u` | 重启（rollout restart）/ 回滚（rollout undo）所属工作负载 |
| `$index s3` | 把所属 Deployment / StatefulSet 的副本数设为 3（需确认） |
| `$index del` / `delf` | 删除 Pod / 强制删除 Pod |
| `$index cle` / `destroy` | 删除所属工作负载 / 连同同名 Service、Ingress 一起删除（需确认） |
| `$index n` | ssh 登录 Pod 所在的 Node |
| `$index dbg` | 用临时调试容器进入没有 shell 的 Pod，详见[调试](debug?id=index-dbg-调试没有-shell-的-pod) |

## 其他资源的系列动作

除了 Pod，也可以直接列出 Deployment、StatefulSet、DaemonSet、Service、Ingress、ConfigMap、Secret、PV、PVC 等资源。列表的操作方式和 Pod 类似：过滤、编辑（`e`）、describe（`d`）、输出 yml（`o`）、删除（`cle`，需确认）。

| 命令 | 输出 |
|---|---|
| `ki test d` | Deployment 列表 |
| `ki test f` | StatefulSet 列表 |
| `ki test a` | DaemonSet 列表 |
| `ki test s` | Service 列表 |
| `ki test i` | Ingress 列表 |
| `ki test c` | ConfigMap 列表 |
| `ki test t` | Secret 列表 |
| `ki test v` | PV 列表 |
| `ki test p` | PVC 列表 |
| `ki test e` | Event |
| `ki test j` / `b` / `r` / `q` | CronJob / Job / ReplicaSet 列表 / ResourceQuota |
| `ki test g` / `h` | Gateway / HTTPRoute 列表 |
| `ki test V` / `D` / `E` | Istio 的 VirtualService / DestinationRule / EnvoyFilter 列表 |
| `ki test A` | all 资源 |

## 快捷选择

在选择列表中，除了序号和过滤字符串，还可以使用下面的符号，后面同样可以跟 `l`、`e`、`r`、`del` 等动作：

- `[` 查看当前集群和 Namespace 下历史操作最多的资源的日志，列表中以红色 `[` 标记。
- `]` 查看历史操作次多的资源的日志，列表中以蓝色 `]` 标记。
- `~` `!` `@` `#` `$` 等其他符号，登录历史操作最多的资源。
- `:` 选中列表中的最后一个。Pod 列表按创建时间排序，所以也就是最新的 Pod。
- `*` 每 3 秒刷新一次列表，实时查看资源变化，`Ctrl+C` 返回选择。

?> 历史按所属工作负载统计，所以 Pod 重建后即使名字变了，依然能选中同一个 Deployment / StatefulSet 的 Pod；当前集群和 Namespace 还没有历史时，选中最新的一个。

![](//static.xabc.io/ki/ki-25.png)

## Node 的系列动作

查看集群的 Node 只需要多加一个参数 `n`，例如 `ki test n` 输出 Node 列表。注意中间的参数 test 依然用来匹配 Namespace，也就是说，输出的是包含非空 Namespace test 的那个集群的 Node。

### `$index` 登录 Node

输入序号后回车，默认以 root 用户 ssh 登录目标主机。建议把管控机的 ssh 公钥添加到各个 Node，方便直接登录。

![](//static.xabc.io/ki/ki-15.png)

### `$index e` 编辑 Node

同理，`$index d` 查看 describe 信息，`$index o` 输出 yml 文件。

![](//static.xabc.io/ki/ki-16.png)

### `$index c` 停止调度，`$index u` 恢复调度

分别对应 `kubectl cordon` 和 `kubectl uncordon`。

![](//static.xabc.io/ki/ki-17.png)

## 进阶用法

下面的功能不是必需的，可以在熟悉基本用法之后再了解。

### Namespace 的特征短字符串

执行 `ki` 时，每个 Namespace 名称中紫色高亮的部分是它的特征短字符串（由 Feature Hashing 计算得出），只输入这一小段就足以匹配到该 Namespace。

![](//static.xabc.io/ki/hash.png)

### 一步到位：登录、查看日志、编辑

开发人员或数据库管理人员往往只关注自己负责的某几个 Pod，这时可以用 `ki -i[leo] $ns $pod` 一步到位匹配到目标 Pod：

- `ki -i d sql` 登录 Pod：`d` 匹配 Namespace，`sql` 匹配最相似的 Pod。
- `ki -l d sql` 查看 Pod 的实时日志。
- `ki -e d sql` 编辑 Pod 所属的工作负载，`-es`、`-ei` 编辑同名的 Service、Ingress。
- `ki -o d sql` 把 Pod 所属的工作负载输出为 yml 文件，`-os`、`-oi` 输出同名的 Service、Ingress。

![](//static.xabc.io/ki/ki-21.png)

### 跟随目录自动切换

这是一种管理约定：把各个集群的资源文件放在名为 `K8S` 的目录下，每个集群一个子目录，子目录以集群名命名，后面可以再带一段后缀，例如 `/cache/sys/K8S/hongkong-k8s` 对应 `~/.kube/kubeconfig-hongkong`。

进入 `K8S` 目录后，ki 就开始跟随目录：进入哪个集群的子目录，就自动切换到哪个集群。此时提示符会换一种颜色显示，发生切换时再高亮提示一次。在这种模式下，目录和集群始终保持一致，可以最大限度地避免操作错集群。

![](//static.xabc.io/ki/ki-22.png)

有时需要把 A 集群目录下的某个 yml 资源 apply 到 B 集群，这时可以用 `ki --l` 临时锁定，禁止跟随目录切换，提示符中会显示 `(lock)`；`ki --u` 解除锁定。锁定 1 小时后自动解除。

?> 锁定只影响跟随目录，不影响匹配 Namespace 时的自动切换。用 `ki -s` 主动切换集群，也会被视为一次临时锁定。

![](//static.xabc.io/ki/ki-23.png)

## 操作记录与统计

ki 把操作记录保存在 `$HOME/.history/` 目录下：

- `YYYY-MM-DD` 每天的操作记录，包含执行的命令、用户、来源 IP 和目标集群。
- `.kube_dict` 集群切换的历史统计，`.last` 上一次所在的集群。
- `.pod_dict` 每个集群、每个 Namespace 下资源的操作历史，用于 `[` `]` 等快捷选择。
- `.line` 上一次 `l` 指定的日志行数。

`ki --k` 输出每个集群和 Namespace 下最常操作的资源，以及集群切换的统计。

!> `.ns_dict` 是非空 Namespace 的缓存，用来加速自动切换。ki 发现 Namespace 有变化时，会在后台自动重建缓存（`KI_AUTO_CACHE=false` 可以关闭），也可以执行 `ki --c` 手动重建。

![](//static.xabc.io/ki/ki-24.png)

## 资源排序与用量

- `ki -r test` 输出 Pod 列表并按重启次数排序，快速找到不稳定的 Pod。
- `ki -t test` 输出 Pod 的资源用量并按内存排序，`ki -t2 test` 按 CPU 排序，需要集群安装 metrics-server。
- `ki -a` 输出整个集群的 Pod，`ki -a s` 输出整个集群的 Service，其他资源同理。

## AI 分析

- `ki --ai` 收集节点、各 Namespace 的 Pod 状态、资源用量和最近的事件，生成集群健康报告。
- `ki --ai 问题` 解答运维、开发问题，生成的脚本或配置文件保存到 `/tmp/ki/`。

?> 通过环境变量 `KI_AI_URL`、`KI_AI_KEY`、`KI_AI_MODEL` 配置兼容 OpenAI 接口的服务，依赖 Python 的 requests 库。

## 环境变量

| 变量 | 说明 |
|---|---|
| `KI_AUTO_SWITCH=false` | 当前集群找不到匹配的 Namespace 时，不自动切换到其他集群 |
| `KI_AUTO_CACHE=false` | 不在后台自动重建 Namespace 缓存，手动 `ki --c` 依然可用 |
| `KI_LINE` | `$index l` 默认输出的日志行数 |
| `KI_DEBUG_IMAGE` | `$index dbg` 使用的调试镜像，默认 busybox |
| `KI_AI_URL` `KI_AI_KEY` `KI_AI_MODEL` | AI 服务的地址、密钥和模型 |

## 查看帮助

`ki --h` 查看全部用法。其实只要掌握 Pod 的登录和查看日志这两个用法，就能满足日常 90% 的工作需求，其他操作可以在使用中慢慢了解。

![](//static.xabc.io/ki/ki-18.png)
