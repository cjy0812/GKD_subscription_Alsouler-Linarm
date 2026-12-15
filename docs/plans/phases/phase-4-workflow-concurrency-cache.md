# Phase 4 — Workflow 拓扑、并发与缓存

> 状态：Plan only；未实施。
> 前置：阶段 1 事件/状态模型；阶段 3 AnalysisResult、DesiredIssueState 与 Reconciler 接口。
> 后续依赖：阶段 5、6。

## 1. Objective

将 GitHub Actions Workflow 的职责、权限和并发策略与 Python 架构对齐。分析 Job 只读，协调 Job 执行写操作；并发控制只用于减少竞争，不能替代实时状态校验。

## 2. Scope

主要文件：
- `.github/workflows/issue_content_check.yml`
- 可能新增 Workflow helper 脚本；
- 必要时调整 Artifact/Job Output 传输。

本阶段不实现 Python 业务逻辑；只消费阶段 3 已定义的接口。

## 3. Tasks

- [ ] 4.1 绘制当前 Workflow Job/step/dependency/permission/outputs 图，标出所有 GitHub 写操作。
- [ ] 4.2 设计 Analyze Job：读取事件与当前 Issue、运行纯分析和 reducer，输出版本化 AnalysisResult/DesiredIssueState。
- [ ] 4.3 设计 Reconcile Job：依赖 Analyze 成功，重新读取当前 Issue，校验 fingerprint 后调用 Reconciler。
- [ ] 4.4 明确 Job Output 的大小限制与序列化边界；只有在实测超过限制或不适合传输时才使用 Artifact。
- [ ] 4.5 如使用 Artifact，校验 artifact 来源 run ID、Issue number、schema version、fingerprint 和保留期；拒绝跨运行/跨 Issue 输入。
- [ ] 4.6 按 Issue number 配置 concurrency group，评估 queue: max；记录最多 100 pending 的限制及队列满时的处置。
- [ ] 4.7 不将 concurrency 当作事务锁或 FIFO 保证；Reconcile 必须再次校验实时 state/fingerprint。
- [ ] 4.8 第一阶段移除快照 Cache restore/save，建立无缓存正确性基线。
- [ ] 4.9 只有基准测试证明 Cache 有收益时，才设计不可变 key（快照身份 + schema version）；不得使用宽泛 restore prefix 读入不匹配快照。
- [ ] 4.10 将 Workflow 顶层宽泛 actions: write 移除；按 Job 逐项声明最小 permissions。
- [ ] 4.11 Analyze Job 不授予 issues: write；Reconcile Job 只授予必要写权限。
- [ ] 4.12 检查 GITHUB_TOKEN、第三方 Action 和 checkout 脚本的权限边界；不在日志中输出凭证。
- [ ] 4.13 删除以 Job skipped/success 状态推导业务 recovery 的分支；业务状态只由 DesiredIssueState 决定。
- [ ] 4.14 检查所有 Job 的 if/needs/outputs，确保 Analyze 失败时 Reconcile 不执行，且 Reconcile 失败不会被吞掉。

## 4. Technical Design

### 4.1 两 Job 边界

Analyze：只读，产出结构化决策。
Reconcile：写入，必须在执行前读取最新 Issue 并校验输入身份。

如实测证明单 Job 更简单且能维持同等或更强权限隔离，可提出调整，但必须提供对比证据；不得为了图示而强制拆分。

### 4.2 Concurrency

Concurrency group 至少包含仓库与 Issue 身份，避免不同 Issue 相互阻塞。queue: max 的平台上限、取消行为和重跑语义必须在实施时按 GitHub 当前文档核对。

### 4.3 Cache

Cache 不能作为事实源，不能影响业务正确性。Cache miss、cache save denied 或缓存损坏均应退化为重新计算。

## 5. Verification

- [ ] actionlint 通过。
- [ ] Analyze Job 无 issues: write。
- [ ] Reconcile Job 仅有必要权限。
- [ ] Analyze 失败不会触发写操作。
- [ ] 旧事件排队后因 fingerprint 过期而不会覆盖新状态。
- [ ] 并发重复事件最终状态收敛。
- [ ] 无缓存运行通过所有业务测试。
- [ ] 若恢复 Cache，验证 key 不可变且跨 Issue/schema 不会误命中。
- [ ] Workflow 不再通过 skipped Job 推断业务状态。
- [ ] 失败状态能正确传播到 CI，不被 continue-on-error 隐藏。

## 6. Risks and Mitigations

- queue: max 上限与平台行为可能变化：实施时查验官方文档并记录日期/链接。
- Job Output 超限：先测量，确有需要再用 Artifact。
- 权限不足导致 API 失败：按 Job 最小权限逐项验证，不以全局放宽权限解决。
- Cache 移除增加执行时间：记录基准，不以性能猜测恢复缓存。

## 7. Exit Criteria

Workflow 拓扑与 Python 契约一致；权限最小化；并发和 fingerprint 双重保护；无缓存正确性通过。

## 8. Handoff

向阶段 5 提供完整 Workflow 供静态检查和集成测试。
向阶段 6 提供部署拓扑、权限清单、回滚所需旧版 Workflow 版本。
