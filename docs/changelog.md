## 2026-11-28

?> `v7.2` 修复按关键字匹配集群时被家目录路径干扰的问题

- `ki $k8s.$ns`、`ki -s 关键字`、`ki -s` 列表的过滤和跟随目录切换，改为只匹配 `~/.kube` 下的 kubeconfig 文件名。之前匹配的是完整路径，非 root 用户的 `/home/...` 会让 `ho` 这样的关键字命中所有集群，可能切换到错误的集群

?> [di](di) `v2.1` 最新的容器排在最下面，启动和进入容器更快

- 列表按创建时间排序，最新的容器在最下面，`:` 直接选中；去掉 ID 列
- 启动时只查询一次 `docker ps`，列出容器更快
- 进入容器不再预先探测 shell，一次 exec 完成；没有 shell 的容器自动转调试 shell

## 2026-10-01

?> `v7.1` 修复历史记录丢失，登录、查看日志更快

- 修复使用一个集群时清空其他集群 `[` `]` 操作历史的问题
- 修复 `ki $k8s.$ns` 在当前集群也存在该 Namespace 时匹配不到指定集群的问题
- 修复选择列表中输入未知动作时执行错误命令的问题，改为提示可用动作
- `[` `]` 优先匹配同名工作负载，历史为 api 时不再选中 api-gateway 的 Pod，列表中标记 `[` `]` 将会选中的资源
- 登录、查看日志不再预先查询所属资源和容器列表，每次少 1~2 次 API 请求
- 登录 Pod 优先使用 bash，新增 `$index dbg` 用临时调试容器进入没有 shell 的 Pod
- `select: *` 实时查看时 `Ctrl+C` 返回选择
- `ki --ai` 修正节点版本、事件范围，一次查询所有 Namespace 的 Pod，请求增加超时
- 配套 [di](di) 2.0 发布，简化 Docker 容器管理

## 2022-06-08

?> `v1.8` 智慧排序

## 2022-06-02

?> `v1.7` 优化排序

## 2022-05-31

?> `v1.6` 优化排序

## 2022-05-12

?> `v1.5` 修复 bug

## 2022-05-07

?> `v1.4` 更新了又好像没有更新～

## 2022-03-24

?> `v1.3` 有趣的一次升级，某些场景下更加人性化了

## 2022-03-22

?> `v1.2` `select: *` 实时查看所在 Namespace 资源的变化，切换 kubeconfig 加权

## 2021-12-14

- 扩展支持管理 CronJob

## 2021-12-13

?> `v1.1` 输出所有 Namespace 的资源对象

- `ki -a` 默认输出整个集群的 Pod
- `ki -a s` 输出整个集群的 Service
- `ki -a i` 输出整个集群的 Ingress
- `ki -a c` 输出整个集群的 ConfigMap
- `ki -a t` 输出整个集群的 Secret
- `ki -a v` 输出整个集群的 PersistentVolume
- `ki -a p` 输出整个集群的 PersistentVolumeClaim
- `ki -a f` 输出整个集群的 StatefulSet
- `ki -a a` 输出整个集群的 DaemonSet

## 2021-12-12

- `$index c xxx` 查询关键字日志附近 10 行
- `ki -k` 输出历史操作统计

## 2021-12-11

?> `v1.0` 统计分析资源对象操作历史

## 2021-12-10

?> `v0.9` 使用 Feature Hashing 算法生成特征短字符串

- `ki` 扩展输出 Namespace 的[特征短字符串](https://ki.xabc.io/#/start?id=namespace-的特征短字符串)

## 2021-12-09

?> `v0.8` 启用非空 Namespace 的文件缓存

- `ki -c` 检测每个 k8s 集群的非空 Namespace 列表，落盘存储到 `~/.history/.ns_dict`，减少 `kubectl get ns` 的查询
- 扩展管理 ResourceQuota

## 2021-12-08

- 优化相似匹配算法
- 输出切换时间

## 2021-12-07

?> `v0.7` 优化查询非空 Namespace 的逻辑，加快速度

- 改进目标 Namespace 的查询顺序，统一单集群和多集群的查询逻辑，减少重复查询（kubectl get pod）。k8s 目前没有直接判断 Namespace 是否为空的方法，原先是先相似匹配 Namespace，再通过 kubectl get pod 逐个确认它非空，找到后跳出循环，回到操作的主循环；现在同样先相似匹配 Namespace，然后直接回到主循环，由 kubectl get pod 输出 Pod 列表，输出为空时再继续匹配下一个集群的 Namespace。这样寻找目标非空 Namespace 只需要一次有效的 kubectl get pod

## 2021-12-05

- 简化原始指令输出
- 改进历史操作记录的准确度
- 减少对 Pod 类型判断的调用

## 2021-12-04

?> `v0.6` 优化 Pod 历史查询匹配

- 改进对目标 Pod 类型的精确识别
- 扩展了对 Node 资源的处理（edit、describe）
- 增加了一步到位的操作能力（登录、查看日志、编辑）
