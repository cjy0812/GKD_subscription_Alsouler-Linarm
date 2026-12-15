# Issue Content Check — 阶段实施 Plan 索引

> 这些文件采用 Claude Code Plan 风格编写，用于阶段化实施、审阅和验收。
> 阶段 0 已完成证据索引与行为契约的部分交付；仍有原始样本缺口。阶段 1–6 仍为计划状态。任何 checklist 只有在代码、测试和证据完成后才能勾选。

## 阶段计划

| 阶段 | 状态 | 文件 | 核心交付 |
|---|---|---|---|
| 0 | 部分完成 | [行为契约与测试样本冻结](phase-0-contract-and-fixtures.md) | P01–P12 证据 manifest、事件矩阵、标签/评论边界；P03 完整 Markdown 样本及 P04/P09/P12 原始附件待补 |
| 1 | 未开始 | [事件适配与输入边界](phase-1-event-adapter.md) | EventContext、CurrentIssueState、评论历史路径移除、输入校验 |
| 2 | 未开始 | [链接提取、附件与快照解析](phase-2-extraction-and-parser.md) | LinkInfo、ParseResult、ZIP 安全、legacy/null Activity 处理 |
| 3 | 未开始 | [网络结果、Reducer 与 Reconciler](phase-3-reducer-and-reconciler.md) | NetworkResult、纯函数 Reducer、单一幂等 Reconciler |
| 4 | 未开始 | [Workflow、并发与缓存](phase-4-workflow-concurrency-cache.md) | Analyze/Reconcile Job、最小权限、并发与无缓存基线 |
| 5 | 未开始 | [自动化测试与 CI 门禁](phase-5-tests-and-ci.md) | unittest、Ruff、actionlint、集成测试和必需检查 |
| 6 | 未开始 | [文档、上线切换与回滚](phase-6-rollout-and-rollback.md) | 文档同步、隔离环境 E2E、分批切换、回滚演练 |

## 执行规则

1. 阶段 0 先冻结证据和行为契约；阶段 1/2 可在接口边界明确后并行。
2. 阶段 3 必须消费阶段 1/2 的稳定模型；阶段 4 消费阶段 3 的接口。
3. 测试从阶段 0 起贯穿所有阶段；阶段 5 负责把测试变成正式 CI 门禁。
4. 每个阶段必须完成自身 Exit Criteria，才允许进入依赖阶段。
5. 每次实施先更新 Claude Code 官方 Plan，再按计划执行；本目录是可审阅的仓库级书面计划，不替代 Claude Code 会话内的官方 Plan 状态。
6. 所有执行项初始保持 [ ]；只有有代码/测试/CI 证据时才能勾选。
7. 不引入数据库；GitHub 当前 Issue 是事实源；Cache 只能是可丢弃性能层。
8. 未经用户明确批准，不合并 PR、不修改上游、不对生产 Issue 做破坏性测试。
