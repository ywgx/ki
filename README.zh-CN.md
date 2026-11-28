<div align="center">

<img src="https://static.xabc.io/icon.svg" width="96" alt="ki logo">

# ki — Kubectl Pro

**更快捷、更简单地管理 Kubernetes：Namespace 相似匹配、多集群自动切换、Pod 常用操作一键完成。**

[![License](https://img.shields.io/github/license/ywgx/ki?color=blue)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.6%2B-3776AB?logo=python&logoColor=white)](#环境要求)
[![Docs](https://img.shields.io/badge/docs-ki.xabc.io-333333)](https://ki.xabc.io)
[![Stars](https://img.shields.io/github/stars/ywgx/ki?style=flat)](https://github.com/ywgx/ki/stargazers)

[English](README.md) · **简体中文**

</div>

`ki` 是构建在 `kubectl` 之上的一层轻量交互工具，为每天在终端里管理集群的人而设计。输入 Namespace 的几个字母即可列出其中的 Pod，再输入序号就能登录容器、查看日志，或者编辑、重启它所属的工作负载。目标 Namespace 在另一个集群时，ki 会自动找到它并切换 `$KUBECONFIG`，终端提示符始终显示当前所在的集群。

ki 只有一个 Python 文件，不依赖任何第三方库，每一步操作背后的 `kubectl` 命令都会显示出来。

![ki 自动切换到 Namespace 所在的集群](https://static.xabc.io/ki/ki-8.png)

## 特性

- **Namespace 相似匹配**：输入名称的任意片段即可，`ki sys` 直接进入 `kube-system`，比自动补全更快。
- **多集群自动切换**：在所有 kubeconfig 中查找最匹配的非空 Namespace，切换到对应的集群，并结合历史切换统计智能选择。`ki ho.sys` 指定匹配 `ho` 的集群，`ki -s` 手动选择集群。
- **一键操作**：输入序号直接登录 Pod（优先 bash，其次 sh）；加 `l` 查看日志，`e` 编辑所属工作负载，`r` 滚动重启，等等。
- **越用越顺手的快捷选择**：`[` `]` 直达最常用的工作负载，`:` 选中最新的 Pod，`*` 实时刷新列表。
- **感知集群的提示符**：终端提示符实时显示当前 kubeconfig，每个终端会话各自保持自己的集群；可选的目录跟随模式会在你 `cd` 进不同集群的目录时自动切换。
- **不止于 Pod**：Deployment、StatefulSet、DaemonSet、Service、Ingress、ConfigMap、Secret、PV / PVC、Job / CronJob、Gateway API 与 Istio 资源，以及 Node，都是同一套操作方式。
- **内置排障能力**：用临时调试容器进入没有 shell 的镜像，查看上一次崩溃退出的日志，按重启次数或 CPU、内存用量排序。
- **AI 助手**：`ki --ai` 生成集群健康报告，并通过任意兼容 OpenAI 接口的服务解答运维问题。
- **Docker 伴侣**：[`di`](#di--docker-pro) 用同样的方式管理 Docker 容器。

## 环境要求

- Linux 与 bash，`PATH` 中有 `kubectl`
- Python 3.6 及以上，默认解释器路径为 `/usr/bin/python3`（路径不同时修改脚本第一行即可）
- 可选：`ki -t` 需要集群安装 metrics-server，`ki --ai` 需要 Python `requests` 库，`dbg` 需要 Kubernetes 1.23 及以上

## 安装

```bash
curl xabc.io/ki | bash
```

该命令会把 `ki`、`di`、`kl` 安装到 `/usr/local/bin`，并把终端集成脚本安装到 `/etc/profile.d/zki.sh`。重新登录终端后输入 `ki` 即可开始使用。

想先看清楚再安装？所有文件都在本仓库中：

```bash
curl -Lo /usr/local/bin/ki https://raw.githubusercontent.com/ywgx/ki/main/ki.py && chmod +x /usr/local/bin/ki
curl -Lo /etc/profile.d/zki.sh https://raw.githubusercontent.com/ywgx/ki/main/zki.sh
```

> `zki.sh` 会设置终端提示符、少量别名和环境变量默认值，可以按自己的习惯调整。

### 集群配置

每个集群一个 kubeconfig，放在 `~/.kube/` 下并命名为 `kubeconfig-<集群名>`：

```
~/.kube/kubeconfig-edge
~/.kube/kubeconfig-test
~/.kube/kubeconfig-hongkong
```

ki 把 `~/.kube/config` 作为指向当前集群的软链接来管理。只有一个普通的 `~/.kube/config` 也可以直接使用，ki 会把它保留为 `~/.kube/config-0`。

## 用法

```bash
ki            # 列出当前集群的 Namespace
ki sys        # 列出与 "sys" 最匹配的 Namespace 中的 Pod
ki test       # 当前集群没有？ki 会找到拥有它的集群并切换过去
ki ho.sys     # 与 "ho" 最匹配的集群（kubeconfig-hongkong）中的 kube-system
ki -s         # 手动选择集群
```

然后在 `select:` 提示符下操作列表：

| 输入 | 动作 |
|---|---|
| `3` | 登录 3 号 Pod |
| `3 l` / `3 l 500` | 实时日志 / 从最新 500 行开始（行数会被记住） |
| `3 l error` / `3 g error` / `3 c error` | 过滤日志：最新 1024 行 / 全部日志 / 全部日志并输出前后 10 行 |
| `3 e` / `3 es` / `3 ei` | 编辑所属工作负载 / 同名 Service / 同名 Ingress |
| `3 r` / `3 u` | 滚动重启 / 回滚 |
| `3 d` / `3 o` | describe 所属工作负载 / 把它的 YAML 保存到当前目录 |
| `3 del` / `3 cle` | 删除 Pod / 删除所属工作负载（需确认） |
| `3 dbg` / `3 v` | 调试没有 shell 的 Pod / 查看上一次崩溃退出的容器日志 |
| `nginx` | 过滤列表，可以连续输入不断缩小范围 |
| `[` / `]` / `:` / `*` | 最常用工作负载的日志 / 次常用工作负载的日志 / 选中最新的 Pod / 实时刷新 |

更多命令：

| 命令 | 说明 |
|---|---|
| `ki <ns> d` | 列出 Deployment；同理 `f` StatefulSet、`a` DaemonSet、`s` Service、`i` Ingress、`c` ConfigMap、`t` Secret、`p` PVC、`v` PV、`j` CronJob |
| `ki <ns> n` | 列出 Node：回车 SSH 登录，`c` / `u` 设为不可调度 / 可调度 |
| `ki -i <ns> <pod>` | 一步到位登录最匹配的 Pod；同理 `-l` 查看日志、`-e` 编辑、`-o` 保存 YAML |
| `ki -a` | 列出整个集群的 Pod；`ki -a s` 列出 Service，其他资源同理 |
| `ki -r <ns>` / `ki -t <ns>` | Pod 按重启次数 / 内存用量排序（`-t2` 按 CPU） |
| `ki --ai` / `ki --ai <问题>` | 集群健康报告 / 提问 |
| `ki --h` | 查看全部用法 |

每个动作的详细说明和截图见[文档](https://ki.xabc.io/#/start)。

## di — Docker Pro

`di` 把同样的思路带到 Docker：列出容器，用序号、名称或高亮的特征串选中其中一个，然后直接操作。

```bash
di                # 列出运行中的容器
di api l 200      # 查看名称匹配 "api" 的容器的实时日志，从最新 200 行开始
di web r          # 重启名称匹配 "web" 的容器
```

选中容器后不输入动作即进入容器：优先 bash，其次 sh，镜像里完全没有 shell 时自动启动调试容器。`l` 查看日志，`x <命令>` 执行命令，`e` 打开 compose 文件，`*` 实时查看 CPU 和内存。详见 [di 文档](https://ki.xabc.io/#/di)。

`di` 也可以单独安装：

```bash
curl -o /usr/local/bin/di https://raw.githubusercontent.com/ywgx/ki/main/di.py && chmod +x /usr/local/bin/di
```

## 仓库内容

| 文件 | 安装位置 | 用途 |
|---|---|---|
| [`ki.py`](ki.py) | `/usr/local/bin/ki` | Kubectl Pro |
| [`di.py`](di.py) | `/usr/local/bin/di` | Docker Pro |
| [`kl.py`](kl.py) | `/usr/local/bin/kl` | 列出 `~/.ssh/config` 中定义的主机 |
| [`zki.sh`](zki.sh) | `/etc/profile.d/zki.sh` | 终端集成：会话级 `$KUBECONFIG`、显示当前集群的提示符、kubectl 补全 |
| [`docs/`](docs) | – | [ki.xabc.io](https://ki.xabc.io) 的文档源文件 |

## 文档

- [上手](https://ki.xabc.io/#/start)：全部操作与截图
- [调试](https://ki.xabc.io/#/debug)：describe、事件、调试容器、崩溃日志
- [di](https://ki.xabc.io/#/di)：Docker Pro
- [更新日志](https://ki.xabc.io/#/changelog)

## 演示视频

[![Kubectl Pro](https://res.cloudinary.com/marcomontalbano/image/upload/v1673013218/video_to_markdown/images/youtube--bkbksY-22Sw-c05b58ac6eb4c4700831b2b3070cd403.jpg)](https://www.bilibili.com/video/BV1vg411P7AM "Kubectl Pro")

在 [Bilibili](https://www.bilibili.com/video/BV1vg411P7AM) 或 [YouTube](https://youtu.be/bkbksY-22Sw) 观看。

## 参与贡献

欢迎提交问题反馈、想法和 Pull Request，可以先[创建一个 Issue](https://github.com/ywgx/ki/issues) 一起讨论。

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=ywgx/ki&type=Date)](https://star-history.com/#ywgx/ki)

## 许可证

代码基于 [Apache License 2.0](LICENSE) 发布，文档基于 CC BY 4.0 发布。
