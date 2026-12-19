# 云计算运维学习总纲

> 2026-12-19 · 以本人确认的进度为准。

<a id="current"></a>

## 当前进度

| 事项 | 状态 |
| --- | --- |
| Kubernetes 集群 | 已初始化。当前各节点是否就绪、集群网络是否正常，开始训练前现场核对。 |
| Kubernetes 实操 | 过去主要跟着教程动手，暂不把这些练习计为已独立完成。 |
| 最近目标 | 在现有集群独立部署一个 Web 应用，从浏览器访问，完成一次更新，再回滚到上一版本。 |

本轮不以重装集群为起点，不把高可用、Ingress / Gateway、持久化存储列为前置条件。其他学习模块等实际进度确认后再纳入，不填推测的进度、日期或成绩。

<a id="theory-check-20261219"></a>

## 理论摸底｜2026-12-19

在聊天里先做了 **7 道开放题**，随后改成 **一次一题的基础选择题，6 道全部答对**。开放题没有打总分；选择题是在讲解后做的识别和巩固，不能替代独立解释或实机操作。

| 维度 | 本次答题表现 | 接下来验证什么 |
| --- | --- | --- |
| Linux 服务排障 | 开放题能按端口、网络连通性、防火墙排查，并说出每步目的。 | 不给选项时，能区分服务没监听、仅监听本机、网络不通和访问被拦。 |
| VLAN / ACL | 开放题能区分 VLAN 隔离广播域和 ACL 做访问控制，判断单向发起访问不矛盾。 | 用一句话区分主动发起连接与返回流量，结合实际规则核对。 |
| PVE / Cloud-init | 开放题想到静态 IP 分配，但没区分模板和克隆参数；选择题答对每台 VM 应单独设置。 | 不给选项时，能说出先比较两台 VM 收到的配置，再核对客户机实际应用的配置。 |
| Ansible | 开放题对 `changed=1` 与幂等性的关系答「不确定」；选择题答对限定目标主机，以及已安装时无需重复改动。 | 能用一个例子说明「报告 changed」与「实际状态改变」不一定相同。 |
| Kubernetes 资源与排障 | 开放题能说出 Deployment 维持 Pod、Service 提供稳定入口，并指出 Running 不代表能处理业务；提到标签和目标端口，但未说明如何用 Ready 或 EndpointSlice 判断。 | 无提示说出 Service 没有后端时先比对什么、看哪条证据。 |
| Kubernetes 配置与回滚 | 开放题对 ConfigMap 是否随 Deployment 回滚答「不确定」；讲解后答对镜像该回滚 Deployment、普通配置可放 ConfigMap，以及 ConfigMap 不随 Deployment 自动还原。 | 不给选项时，能解释镜像变更和配置变更的回滚边界。 |

**实操状态不变：** 本次只做理论题。集群已初始化，之前主要跟教程操作；当前节点健康、独立部署、浏览器访问、更新与回滚仍待实机验收。没有填写实操分数。

## 本轮项目：Web 应用发布与回滚

选一个轻量静态站点，在专用命名空间 `web-lab` 中用 **Deployment + ClusterIP Service** 部署。两个版本的页面分别显示明显的 `v1` 和 `v2`，便于肉眼核验。第一次从 Mac 浏览器访问时优先用 `kubectl port-forward`，不向公网开放端口。临时转发只用于本轮验证，不代表已经具备稳定的集群外入口。

| 里程碑 | 算通过的标准 |
| --- | --- |
| 0 · 集群检查 | 认清当前 context，预定用于实验的节点为 `Ready`。若不就绪，先排查，不重置集群。 |
| 1 · 部署 v1 | 能独立写出或解释 Deployment 与 Service 的 YAML；Deployment 副本就绪，Service 找到后端，Mac 浏览器显示 `v1`。 |
| 2 · 更新到 v2 | 修改 Deployment 的 Pod 模板，让它产生新修订；更新成功后重新连接浏览器，确认显示 `v2`，并记录修订号。只改同名 ConfigMap 的内容不算验证了 Deployment 更新。 |
| 3 · 回滚到 v1 | 找到实际的 v1 修订并回滚。副本重新就绪，重新连接后浏览器显示 `v1`；保留 v1、v2 和回滚后的证据。 |
| 4 · 独立复做 | 换一个空的测试命名空间，从自己的 YAML 或简短清单重做；不逐行照抄原教程，能说清访问、更新与回滚分别由谁完成。 |

**留档：** 保存脱敏后的 Deployment / Service YAML、版本标记、修订号及浏览器结果。不要记录 kubeconfig、令牌或其他凭据。后续具体顺序和排错见 [穿插复习训练方案](穿插复习训练方案.md#current-cycle)。

**过关自测：** 做完后用 [Kubernetes 实操验收题](kubernetes-practice-check.md) 核对部署、访问、更新与回滚证据；通过独立复做再标为已掌握。

### 本轮之后

- 若临时转发已跑通，再练一个实验网内可持续访问的入口，比较 NodePort 与 Ingress / Gateway 的边界；不默认开放公网。
- 若部署或访问还不稳，先补 Pod、Service 与 EndpointSlice 的排查，再上高可用或存储。

参考：[Kubernetes Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) · [Kubernetes 端口转发](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/)
