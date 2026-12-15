# Phase 1 — 事件适配与输入边界

> 状态：Plan only；未实施。
> 前置：阶段 0 行为契约通过审查。
> 后续依赖：阶段 3、4、5。
> 约束：只在 Fork 的 PR 分支实施；不修改上游仓库。

## 1. Objective

将 GitHub webhook payload 转换为明确、经过校验的 EventContext，并建立读取实时 Issue 状态的边界。确保旧事件、非作者评论和过期分析结果不能直接触发写操作。

## 2. Scope

预期检查/修改：
- `.github/workflows/issue_content_check.yml`
- `scripts/python/entry/check_issue.py`
- `scripts/python/api/issue_checker.py`
- `scripts/python/utils/models.py`
- 现有环境变量/事件解析辅助模块及其测试。

新增模型建议：
- `EventContext`
- `CurrentIssueState`

不在本阶段实现完整 State Reducer 或 Reconciler；只定义其需要的输入边界。

## 3. Tasks

- [ ] 1.1 梳理当前 Workflow 的 event/action 过滤、Job 条件、环境变量和 Python 入口，形成旧流程映射。
- [ ] 1.2 定义允许事件矩阵：issues.opened、issues.edited、issue_comment.created；其他组合明确 no-op。
- [ ] 1.3 新增 EventContext，统一 event name、action、Issue number、actor、Issue author、comment ID/body 和触发来源。
- [ ] 1.4 对 webhook payload 做结构校验；区分字段缺失、null、类型错误和合法空字符串。
- [ ] 1.5 实现 CurrentIssueState Loader，从 GitHub API 读取 state、body、labels、author、updated_at；API 错误不得伪装成空 Issue。
- [ ] 1.6 对 issue_comment.created 限定 Issue 作者本人当前评论；非作者评论必须在任何写操作前 no-op。
- [ ] 1.7 评论事件只传递当前 comment ID/body；禁止读取历史评论作为分析输入。
- [ ] 1.8 删除 Workflow 中查找旧 Bot 评论、读取历史评论、查询旧评论 Node ID、GraphQL minimize/hide 旧评论的步骤。
- [ ] 1.9 删除 Python 的 history_content、history_source、_merge_links() 及调用方；移除 HISTORY_* 环境变量。
- [ ] 1.10 审查 pre-check/needs_analysis 和 SKIP_ANALYSIS；无消费方或固定值死逻辑应删除，有保留必要时必须提供测试证明。
- [ ] 1.11 为 null body、null comment、缺失 author/labels、错误 JSON 类型增加显式错误或 no-op 语义。
- [ ] 1.12 用户可控输入不得拼接进 shell 命令；使用安全参数数组或结构化文件传递。
- [ ] 1.13 写入前复核设计：阶段 3 Reconciler 必须重新读取 Issue，并检查 state/body fingerprint；本阶段先定义所需字段和接口契约。
- [ ] 1.14 按 Job 拆分权限意图：分析所需只读权限与后续写入权限分离；具体 Workflow permissions 在阶段 4 落地。

## 4. Technical Design

### 4.1 EventContext

模型只保存后续处理必需的事件事实，不复制整个 webhook payload。建议字段：
- event_name、action；
- issue_number；
- actor_login、issue_author_login；
- comment_id、comment_body（仅评论事件）；
- source_fingerprint 或生成 fingerprint 所需的正文输入。

字段命名以现有项目风格为准，避免为了计划而强制重复模型。

### 4.2 CurrentIssueState

至少包含：
- number；
- state；
- body；
- labels；
- author；
- updated_at。

### 4.3 Fingerprint

fingerprint 必须由规范化后的实际分析输入计算，并带算法/版本说明。不能只用 Issue updated_at 代替内容身份。评论事件与正文事件应明确各自 fingerprint 输入范围。

## 5. Verification

- [ ] 事件矩阵每个分支都有测试。
- [ ] 非作者评论执行后没有 GitHub 写请求。
- [ ] 评论历史 API/GraphQL 路径从执行链中删除。
- [ ] 当前作者评论只使用当前 comment ID/body。
- [ ] 缺失/null/错误类型输入得到可诊断结果，不产生未处理异常。
- [ ] 实时 Issue API 失败时 fail closed，不执行过期写操作。
- [ ] shell 参数处理通过含空格、引号、换行和 shell 元字符的输入测试。
- [ ] 变更未影响 issues.opened/edited 的正文分析职责。

## 6. Risks and Mitigations

- GitHub API 限流/暂时失败：不以 webhook payload 作为写操作最终事实；明确失败并让 Job 可重试。
- 删除历史评论逻辑可能影响旧行为：该范围已由用户/维护者确认；通过边界测试防止旧路径残留。
- 事件字段在不同 action 下不一致：按事件类型解析，不假设 comment 字段总存在。

## 7. Exit Criteria

EventContext 与 CurrentIssueState 接口稳定；事件矩阵通过；历史评论处理路径删除；没有过期 payload 直接触发写操作的路径。

## 8. Handoff

向阶段 3 交付稳定事件/当前状态模型及 fingerprint 输入定义。
向阶段 4 交付 Job 权限需求和事件触发边界。
