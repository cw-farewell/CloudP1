# 项目总览：问题、指标与简历口径

这份文档把整个项目收敛成一页可查的东西：踩过什么问题、量到了什么数字、简历怎么写、面试会被问什么。

统计口径：13 篇文档、18 个证据目录、7 个可执行脚本、5 个工作负载、5 条告警规则、7 块面板、38 次提交。

## 一、项目是什么

在**本地单节点 Kubernetes**（Docker Desktop / WSL2，v1.36.1）上，交付一个 FastAPI 待办服务加 Redis，
跑通「构建 → 部署 → 观测 → 告警 → 故障演练」这条链，并把每一步的测量结果和原始证据留在仓库里。

不是云上部署，不是高可用，Redis 单副本无持久化，告警无通知渠道。**这四个限定词是本项目所有结论的前提。**

## 二、踩过的问题（按类别）

### 环境与网络

| # | 现象 | 根因 | 处理 |
|---|---|---|---|
| 1 | 重建卡在 `ImagePullBackOff` | Docker Hub 直连被网络阻断，配的镜像加速器返回 500 | 等加速器恢复；GHCR 镜像不受影响。已写进 README 前置条件 |
| 2 | 所有 kubectl 命令连接被拒 | Docker Desktop 没运行（一个月内发生 4 次） | 启动 Docker Desktop；重建脚本因此加了预检 |
| 3 | 命名空间整个消失 | 集群被重置 | `bootstrap.ps1` 从零重建，实测 7.8 秒 |

### 配置与清单

| # | 现象 | 根因 | 处理 |
|---|---|---|---|
| 4 | 改了告警规则但 Prometheus 没加载 | `subPath` 挂载不随 ConfigMap 更新刷新 | `kubectl rollout restart`，写进 README 坑位清单 |
| 5 | 改完面板 Grafana 报 `Dashboard not found` | 同上，`subPath` | 同上 |
| 6 | 从零重建时脚本在预检阶段就失败 | 查询不存在的命名空间时 kubectl 把 NotFound 写到 stderr，`$ErrorActionPreference='Stop'` 把它当终止错误 | 新增 `Get-NamespacePhase`，内部临时降级 EAP，只按退出码判断 |
| 7 | NodePort 30080 从主机连不上 | 节点在 WSL2 内，端口不转发到 Windows | 统一用 `kubectl port-forward`，写进文档 |

### 观测与指标

| # | 现象 | 根因 | 处理 |
|---|---|---|---|
| 8 | 面板 P95 恒为 `NaN`，业务速率恒 0 | 抓取目标写成 Service DNS，两个副本混成一个 `instance`，计数器忽增忽减 | 改为 `kubernetes_sd_configs role: pod` + RBAC + relabel，一 Pod 一 target |
| 9 | 没有业务请求时可用性显示 `0%` 红色 | 表达式用 `clamp_min(分母, 0.001)`，把 0/0 变成 0/0.001 | 去掉 clamp_min，分子加 `or vector(0)`：无流量显示 No data，有流量无错误显示 0% |
| 10 | 延迟指标混入失败请求 | 直方图没有 `status` 标签 | 记入口径限制，未改代码（会增加序列基数） |
| 11 | 首批失败被指标吞掉，可用性虚高 | 计数器序列在两次抓取之间出生，`rate()/increase()` 看不到出生值 | 写进 SLO 文档的已知偏差，并用流量发生器保证持续增长 |

### 告警设计

| # | 现象 | 根因 | 处理 |
|---|---|---|---|
| 12 | 依赖故障 211 秒才报警 | 窗口 5 分钟 + `for: 2m` + 评估间隔 60 秒 | 窗口 1 分钟、`for: 1m`、评估 15 秒 → 89 秒 |
| 13 | 服务整体断流，两条告警全程沉默 | 比例类规则在空向量上不触发 | 增加 `absent(up{job="todo-api"})` → 110 秒 |
| 14 | 依赖故障仍要靠 5xx 推断 | 没有直接测用户路径 | 增加 blackbox-exporter，每 5 秒探 `/todos` → 37 秒 |
| 15 | 黑盒探测器自身挂掉无人知晓 | `probe_success` 消失而非变 0 | 增加 `absent(probe_success{...})` 规则 → 71–90 秒 |

### 测量方法（最容易骗自己的部分）

| # | 现象 | 根因 | 处理 |
|---|---|---|---|
| 16 | 删一个 Pod 报出 39 次用户失败 | 用 `kubectl port-forward` 探测，隧道固定在被删的 Pod 上，Pod 一死隧道就断 | 改用集群内探针，真实结果 0 次失败 |
| 17 | 黑盒告警测试全程“未观测到” | 脚本里 `-join` 误挂在 `ForEach-Object` 后，状态读取恒为空，所有判断失效 | 修正函数后重测；两次无效测量都保留并标注原因 |

### 工具与编码

| # | 现象 | 根因 | 处理 |
|---|---|---|---|
| 18 | 证据文件被 git 判为二进制 | PowerShell `Tee-Object` 默认写 UTF-16 | 统一转 UTF-8 + `.gitattributes` |
| 19 | kubectl 报 `unrecognized character U+005C` | PowerShell 5.1 给外部程序传参时吃掉双引号 | jsonpath 里避免双引号，改用空格分隔再拆 |
| 20 | `curl -d` 传 JSON 得到 422 | 同上，引号被吃掉 | 请求体写文件用 `--data-binary @file` |
| 21 | 中文标题写入变成 `?????`，显示成乱码 | 发送侧有损替换、接收侧用错解码表 | 区分“不可逆的替换”和“可逆的解码错误”，统一 UTF-8 |

## 三、指标总表

| 指标 | 数值 | 口径 | 证据 |
|---|---|---|---|
| 从零重建 | 7.8 秒（脚本自报）/ 8.2 秒（墙钟） | 删命名空间后重建，镜像已在节点，不含拉取 | `docs/cluster-local.md` |
| 删除命名空间 | 9.7 秒 | 同上 | 同上 |
| CI 运行 | #11，Success，总耗时 39 秒 | GitHub 托管 runner | `evidence/2026-11-18-ci-run/` |
| SLO 长测 | 1200 次请求，可用性 100%，95% 区间 [99.68%, 100%] | 1 小时窗口，每秒 1 次，0 失败 | `docs/slo.md` |
| 依赖故障：用户受影响 | 3.2–3.4 秒 | 每秒探测，首次非 200 | 三份演练记录 |
| 依赖故障：MTTD | 211.2 秒 → 88.9 秒 → **37 秒** | 用户受影响 到 告警 firing | `docs/drills-summary.md` |
| 依赖故障：恢复 | 6.1–6.3 秒 | 恢复操作 到 首次 200 | 同上 |
| 依赖故障：告警解除 | 304.6 秒 → 63.4 秒 | 恢复操作 到 回到 inactive | 同上 |
| 删一个 API Pod | 0 次失败 / 54 条样本，2 秒内自愈 | 集群内探针每秒一次，观察 45 秒 | `docs/drill-2026-11-18-pod-delete.md` |
| 整体断流 | 199 次失败 / 235 条样本，约 3 分钟；MTTD 从“永不触发”到 110 秒 | API 副本改 0 | `docs/drill-2026-11-18-scale-zero.md` |
| 黑盒探测器失联 | pending 20.4 秒，firing 71–90.5 秒，解除 30.2 秒 | 副本改 0 | `docs/phase-observability.md` |
| 面板与规则 | 7 块面板、5 条告警规则、5 个工作负载 | 一致性检查脚本 | `scripts/check-consistency.ps1` |

**所有耗时都带环境前提**：镜像缓存状态、Docker Desktop 是否预热、网络是否通畅，任一不同，数字都会变。

## 四、简历写法

### 中文版

> **云阶｜Kubernetes 应用交付与可观测运维演练平台**（个人项目，2026.10–2026.11）
>
> 在本地单节点 Kubernetes 上交付 FastAPI + Redis 服务，覆盖构建、部署、观测、告警与故障演练，并保留全过程的测量与证据。
>
> - 以声明式清单交付双副本 API + Redis + Prometheus + Grafana + 黑盒探测器，提供一条命令重建（实测 7.8 秒，镜像已缓存）；GitHub Actions 按提交哈希构建镜像，版本可追溯到提交。
> - 制定两条 SLO（可用性 99%、95% 请求 < 100ms，1 小时滚动窗口），以 1200 次请求实测，可用性 100%，用 Wilson 区间给出判定（[99.68%, 100%]），并规定样本不足时的结论口径。
> - 完成三场带计时故障演练：依赖故障下用户 3 秒受影响，告警发现耗时经两轮优化从 211 秒降至 37 秒；单 Pod 删除用户零失败、2 秒自愈；整体断流补 `absent()` 规则后由“无告警”变为 110 秒内告警。
> - 定位并修复三类观测缺陷：双副本被混成一个抓取目标导致分位数失真、比例告警在空数据上不触发、端口转发探测使故障结论失真（误报 39 次失败）。
>
> 技术栈：Kubernetes、Docker、FastAPI、Redis、Prometheus、Grafana、blackbox_exporter、GitHub Actions、PowerShell

### 英文版

> **CloudStep — Kubernetes Delivery & Observability Drill Platform** (personal project)
>
> Delivered a FastAPI + Redis service on a single-node local Kubernetes cluster with declarative manifests and one-command rebuild (7.8 s, cached images). Built CI that tags images by commit SHA for traceability. Defined two SLOs (99% availability, 95% of requests < 100 ms over a 1-hour window), measured with 1,200 requests and judged with Wilson intervals. Ran three timed failure drills: dependency failure (user impact in 3 s, alert detection reduced from 211 s to 37 s), single-pod deletion (zero failed requests, self-healed in 2 s), and total outage (from no alert to 110 s after adding an `absent()` rule). Fixed three observability defects: replicas collapsed into one scrape target, ratio alerts silent on empty data, and a port-forward probe that produced 39 false failures.

### 一句话版（自我介绍用）

> 我在单节点 Kubernetes 上做了个交付与可观测演练项目，重点不是部署成功，是把三场故障演练的发现耗时从 211 秒一路压到 37 秒，每一步都有测量和证据。

## 五、必须一起说出口的限定词

单节点 · 本地 Docker Desktop · 非高可用 · Redis 单副本无持久化 · 告警无通知渠道

**红线**：不说"3 台 ECS""云上部署""生产级高可用""99.9% 可用性"。说了会在追问里崩。

## 六、面试追问准备

**1. 为什么最后做在本地，不是云上？**
预算与真实性权衡。3 台小规格 ECS 上做不出真正的高可用，写出来的"容灾"无法验证。宁可范围小、每个数字都能复现。

**2. 7.8 秒重建能说明什么？**
说明重建流程是自动化的、可重复的；不能说明冷启动性能——镜像已经缓存在节点上，没算拉取时间。冷启动没测。

**3. MTTD 怎么算的？**
从"用户首次受影响"到"告警进入 firing"，首尾都用机器时间戳，探针每秒一次。**不包含通知延迟**，因为没有通知渠道。

**4. 为什么用 Wilson 区间而不是正态近似？**
失败数很小时正态近似会越界：300 次样本、297 次成功算出 [97.87%, 100.13%]，上限超过 100% 不可能成立。Wilson 在比例接近 0 或 1 时仍然合理。

**5. 为什么 4xx 也算失败？**
口径选择：用户遇到 422 和遇到 500 的体验一样糟。代价是客户端乱发请求会消耗错误预算，这个代价写进了文档。

**6. 双副本删一个为什么用户无感？**
ReplicaSet 立刻补 Pod；就绪探针保证新 Pod 就绪前不进后端；旧 Pod 终止期间仍在服务。实测后端数量始终是 2。

**7. `absent()` 和 `== 0` 的区别？**
`== 0` 要求序列存在且值为 0；目标全消失时序列根本不存在，`== 0` 得到空结果，不触发。`absent()` 正是在序列不存在时返回 1。

**8. 这套离生产还差什么？**
Redis 换持久化多副本并做切换演练；节点扩到 3 个加反亲和与 PDB；接通知渠道测"人收到"的延迟；Prometheus 自身失联要靠外部监控；再加 TLS 与认证。

## 七、这个项目真正的价值在哪

不是"部署成功"，而是三件事：

1. **每个数字都有口径和证据**，能回答"你怎么测的""样本多少""窗口多长"。
2. **两次改进都是先预测再复测**：211→89 秒预测 75–105 秒、89→37 秒预测 35–50 秒，都命中。
3. **保留了测错的那两次**（port-forward 误报、脚本无效测量），并写清为什么错——诚实是可验证的，不是口号。
