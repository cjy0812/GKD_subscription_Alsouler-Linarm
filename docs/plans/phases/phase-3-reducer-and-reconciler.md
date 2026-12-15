# Phase 3 — 网络结果、State Reducer 与 Reconciler

> 状态：Plan only；未实施。
> 前置：阶段 0 行为契约；阶段 1 CurrentIssueState/EventContext；阶段 2 AnalysisResult 输入结构。
> 后续依赖：阶段 4、5、6。
> 核心原则：分析决策纯函数化，GitHub 写操作集中化，最终状态可验证且可重入。

## 1. Objective

消除网络检查汇总状态与 GitHub 副作用之间的隐式耦合。通过逐链接结果、纯函数 State Reducer 和单一 Reconciler，使系统能够根据实时 GitHub 状态安全收敛。

## 2. Scope

主要文件：
- `scripts/python/api/base.py`
- `scripts/python/core/checker.py`
- 新增 `scripts/python/core/state_reducer.py`
- 新增 `scripts/python/api/reconciler.py`
- `scripts/python/utils/models.py`
- 对应单元测试。

不引入数据库、外部状态服务或新的持久化层。

## 3. Tasks

- [ ] 3.1 盘点网络请求结果当前如何汇总、重试、分类及传递给 IssueChecker。
- [ ] 3.2 建立逐链接 NetworkResult，保留 URL 身份、状态、HTTP 状态码、错误类别、是否可重试和诊断信息。
- [ ] 3.3 统一错误分类：404 与 timeout/403/5xx 必须分开；网络不确定不能伪装为资源不存在。
- [ ] 3.4 明确 skipped 的语义，避免把“未检查”解释为“检查成功”。
- [ ] 3.5 修复 recovery 判定：存在 good link 不足以恢复；仍存在阻断性 404/uncertain 时不得清除警告或 reopen。
- [ ] 3.6 定义 AnalysisResult，汇总解析结果、逐链接检查结果、分析输入 fingerprint 和 schema version。
- [ ] 3.7 新增纯函数 state_reducer(CurrentIssueState, AnalysisResult) -> DesiredIssueState。
- [ ] 3.8 定义 no-op、warning、close、recovery、partial、failed 状态及其允许/禁止副作用矩阵。
- [ ] 3.9 将标签增删规则移入 reducer 输出；仅管理明确归本 Workflow 所有的标签。
- [ ] 3.10 为警告评论定义稳定 marker/唯一键；不能依赖“第一条匹配评论”或评论顺序。
- [ ] 3.11 新增单一 Reconciler，负责比较当前状态与 DesiredIssueState，并执行评论 upsert、标签差异、Issue 状态变更。
- [ ] 3.12 明确写入顺序、部分失败策略和重试语义；任何写入失败必须保留诊断并使 Job 失败。
- [ ] 3.13 Reconciler 写入前重新读取 CurrentIssueState，校验 state、body fingerprint 和分析结果版本。
- [ ] 3.14 对过期 fingerprint、已关闭状态或关键输入变化执行 no-op/abort，不使用旧分析结果写入。
- [ ] 3.15 写入后重新读取 Issue/labels/comments，比较实际状态与 DesiredIssueState。
- [ ] 3.16 对相同 DesiredIssueState 连续执行两次，验证第二次不会重复创建评论或产生无意义写入。
- [ ] 3.17 恢复时只移除本 Workflow 管理的 marker/标签，不删除用户评论和用户标签。
- [ ] 3.18 对部分成功后重试、API 失败、状态在分析期间变化等情况建立测试。

## 4. Technical Design

### 4.1 NetworkResult

每个链接独立记录：
- identity / normalized URL；
- status: ok / not_found / uncertain / skipped；
- HTTP status（若有）；
- error category；
- retryable；
- safe diagnostic。

### 4.2 DesiredIssueState

描述目标状态而不是直接执行动作。建议包含：
- 目标 Issue state；
- 本 Workflow 管理的目标标签集合；
- 警告评论 marker 和目标正文；
- 结果状态及原因；
- 来源 fingerprint。

### 4.3 Reconciler

Reconciler 应使用“读取 → 计算差异 → 写入 → 重新读取验证”的流程。幂等性依靠稳定 marker、差异更新和实时状态校验共同实现；GitHub API 不提供跨评论/标签/Issue state 的原子事务，因此不得宣称具备数据库事务或 exactly-once 保证。

## 5. Verification

- [ ] good + 404 不触发错误 recovery。
- [ ] good + uncertain 不触发错误 recovery。
- [ ] timeout/403/5xx 不被分类为 404。
- [ ] reducer 对相同输入始终产生相同输出，无网络/API 副作用。
- [ ] 所有状态的允许/禁止副作用都有表驱动测试。
- [ ] Reconciler 连续执行两次结果稳定。
- [ ] 部分写入失败后重试能够收敛，且不会删除用户内容。
- [ ] 写入前 fingerprint 变化时拒绝旧结果。
- [ ] 写入后实际状态与 DesiredIssueState 一致，否则任务失败并输出诊断。

## 6. Risks and Mitigations

- GitHub 多 API 写入无法原子提交：明确部分失败状态；依靠幂等重试和最终验证恢复。
- 评论 marker 冲突：定义稳定且带项目命名空间的 marker，并测试历史评论兼容。
- 状态矩阵过度复杂：先以现有业务规则建立最小决策表，新增规则必须有生产样本或明确需求。
- fingerprint 计算不一致：统一规范化函数并版本化，避免不同 Job 对同一输入算出不同值。

## 7. Exit Criteria

Reducer 纯函数测试通过；Reconciler 幂等和失败恢复测试通过；所有写操作集中于 Reconciler；过期分析结果不能写入。

## 8. Handoff

向阶段 4 提供 Analyze/Reconcile Job 输入输出契约、schema version 和写入接口。
向阶段 5 提供状态转换与幂等测试矩阵。
