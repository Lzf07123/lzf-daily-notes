# Kubernetes 实操验收题：发布、更新与回滚

> 起点：集群已初始化，之前主要跟教程操作。目标：从现有集群独立跑通 Web 应用发布闭环。以下是待做题，不是完成记录。

**当前验收状态：待实机验证。** 已做 [聊天理论摸底](life-plan.md#theory-check-20261219)，讲解后基础选择题 6/6；该结果不折算为本卷分数，也不表示已独立跑通。

## 考前约定

- 只在自己的实验集群和新建命名空间操作。若 `web-lab` 已有资源，另起唯一的实验命名空间，不覆盖原资源。
- 自选一个能在集群运行的静态 Web 应用。两版页面必须能明显区分，分别显示 `v1` 和 `v2`；Service 保持同名，用本地转发从 Mac 浏览器验收。不要求公网入口、持久卷或高可用。
- 可以查官方文档。首次做题记录查了什么；独立复做不逐行照抄教程。交卷只留脱敏的 YAML、必要输出和截图，不提交 kubeconfig 或凭据。

## 题目

| 题号 | 任务 | 提交什么 |
| --- | --- | --- |
| Q1 | **确认环境。** 判断当前 context 是否指向自己的实验集群，检查节点；不满足开练条件时写明阻塞，不重置集群。 | Context、目标节点状态和判断。 |
| Q2 | **部署 v1。** 编写 Deployment 和 ClusterIP Service 的 YAML，让应用副本就绪并关联到 Service。 | 两份 YAML、就绪副本数、Service 对应的 EndpointSlice 摘要。 |
| Q3 | **从 Mac 浏览器访问。** 只使用本机临时转发，不开放公网；解释这次访问能证明什么、不能证明什么。 | 浏览器地址栏和 `v1` 页面；一句话说明请求路径。 |
| Q4 | **更新到 v2。** 保留原 Service，让 Deployment 产生新修订并完成更新。 | 更新前后的修订号、更新完成的状态和 `v2` 页面。 |
| Q5 | **回滚到 v1。** 从历史里找到原先对应 v1 的修订，执行 Deployment 回滚。不靠重建 Deployment 或只修改网页文件冒充回滚。 | 回滚的目标修订、重新就绪的状态和 `v1` 页面。 |
| Q6 | **排查 Service 没后端。** 只针对本题自己的实验资源：模拟或复现「Pod 就绪，但 Service 没有可用后端」，定位一处配置错误并修复。 | 修复前后的后端状态、根因和复测结果。 |
| Q7 | **离开教程复做。** 换一个没有本题资源的新命名空间，用自己的 YAML 或清单跑一遍 v1 → v2 → v1。 | 三次页面记录、实际用时，以及是否查了教程。 |

## 自评分与验收

做完再对照。以下各题可分项给分；仅选做一部分时，不把未提交的证据算通过。

| 题号 | 满分 | 判定 |
| --- | ---: | --- |
| Q1 | 10 | 正确确认实验 context（5）；判断目标节点是否 `Ready`，未就绪时停止后续操作并写原因（5）。 |
| Q2 | 20 | YAML 完整且 Service 找到目标工作负载（8）；Deployment 的可用副本达到设定值（6）；对应 EndpointSlice 至少有一个指向目标 Pod 的就绪后端（6）。 |
| Q3 | 15 | 地址栏能见本机地址，页面显示 v1（10）；说明通过 API 临时转发到选中的 Pod，不等于验证 ClusterIP 数据路径或持久入口（5）。 |
| Q4 | 15 | Pod 模板变更产生新修订，原 Service 未重建（5）；滚动更新完成（5）；新转发连接下浏览器看到 v2（5）。 |
| Q5 | 20 | 找对原 v1 修订并做 Deployment 回滚（8）；回滚后副本可用（6）；重连后浏览器显示 v1（6）。回滚后的最新修订号不必等于原 v1 修订号。 |
| Q6 | 10 | 给出后端不可用的证据（3）；定位到可解释的配置根因（4）；修复后后端就绪且页面恢复（3）。 |
| Q7 | 10 | 新命名空间内独立跑通并留下 v1、v2、v1 三次页面证据（7）；记录总用时和使用的帮助（3）。 |

**本轮通过：** 至少 80/100，且 Q1 的 context 与节点检查、Q2 的就绪与后端、Q3 的浏览器 v1、Q4 的更新就绪与 v2、Q5 的实际回滚和恢复 v1 都要满足。环境阻塞记「待验证」，不改成已通过。只有 Q7 的独立重做也通过，才记为「独立跑通」。

<details>
<summary>卡住时看提示</summary>

- Q2 / Q6：先比较 Service 的 selector 和 **Pod** 标签，再看 EndpointSlice 中是否有就绪后端。不要只看 Pod 是否 Running。
- Q3 / Q4 / Q5：临时转发可能随原 Pod 退出而断开。重新建立转发，再刷新页面；要排除浏览器缓存。
- Q4 / Q5：可用两版镜像，或让新 Pod 模板引用不同名称的 ConfigMap，并保留旧配置。Deployment 回滚不会还原被原地修改的 ConfigMap 内容。

</details>

官方参考：[Deployment 发布与回滚](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) · [端口转发](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/) · [EndpointSlice](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)
