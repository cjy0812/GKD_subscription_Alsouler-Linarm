# Phase 0 — 行为契约与测试样本冻结

> 状态：**部分完成；证据与行为矩阵已提交，原始附件样本仍有缺口。**
> 前置：PR #162 总体重构方案获用户批准。
> 后续依赖：阶段 1、2、3、5。
> 原则：先固定现有证据与产品行为，不以未经复现的猜测定义新规则。

## 1. Objective

建立可重复、可审查的行为契约与生产问题回归样本，使后续重构能够区分：
- 已证实的代码行为；
- 已观察到的生产现象；
- 尚未证实的根因；
- 用户/维护者已明确确认的产品边界。

本阶段不修改业务逻辑，不清理无关代码，不改变快照识别规则。

## 2. Scope

- tests/fixtures/issues/README.md 与 manifest.json：P01–P12 证据/最小输入登记；
- 本文件：事件矩阵、标签与评论 marker 所有权、恢复边界；
- 复用 scripts/python/tests/test_extractor.py 作为既有 unittest 样本入口。

禁止：
- 在 fixture 中保存访问令牌、个人隐私或未脱敏设备标识；
- 为了让测试通过而修改生产行为；
- 将未复现根因写成已确认结论；
- 将人工合成/从 Bot 输出推导的 JSON 当作生产原始快照。

## 3. Task status

- [x] 0.1 检查现有测试资产：发现 scripts/python/tests/test_extractor.py（unittest）；未发现同路径 parser 专项测试文件；未声称穷尽整个仓库。
- [x] 0.2 建立 P01–P12 追踪与最小输入登记：见 tests/fixtures/issues/manifest.json。原始 payload/ZIP 不可得的条目已明确标记，不伪造生产原件。
- [x] 0.3 建立 P01–P12 证据追踪表：manifest 记录 Issue/Run、症状、代码/生产证据、根因状态、输入类型与预期行为。
- [x] 0.4 固化事件矩阵：见第 4 节。
- [x] 0.5 固化评论边界：只接受 Issue 作者当前评论；历史评论不作为输入；非作者评论 no-op；不转换评论区快照、不发布评论区转换 Bot 评论。
- [x] 0.6 固化正文边界：opened/edited 只检查当前正文；评论恢复后，后续正文编辑仍独立校验当前正文。
- [x] 0.7 固化标签和评论 marker 所有权：见第 5 节。
- [ ] 0.8 P03 完整 Markdown 场景：已有 #260 引用块生产文本；代码块、图片链接、多链接混合场景仍为合成输入，待维护者评审后转为正式回归夹具。
- [ ] 0.9 P04/P09/P12 原始 JSON/ZIP：#268 仅有 Bot 输出可作为 legacy 行为观察；#405/#465 原始 ZIP 本次无法重新下载。
- [x] 0.10 Activity 样本：#422 完整限定类名与 helper 截断行为可证；null 由 parser/helper 代码路径与 #274 维护者评论支持；HTML 特殊字符目前仅为合成安全输入。
- [x] 0.11 未复现问题均标记证据等级与根因状态；未把 #395 描述为已证实并发竞态，也未把 #465 的 setup-uv cache 日志归因为快照缓存失败。
- [x] 0.12 对无法取得的原始数据明确记录 unavailable，不以人工样本冒充生产原件。

## 4. Event matrix

| 事件/条件 | 允许输入 | 行为契约 | 禁止行为 | 证据状态 |
|---|---|---|---|---|
| issues.opened | 当前 Issue body + 当前 Issue 状态 | 分析当前正文；按期望状态协调 | 读取历史评论补链接 | 产品边界已确认；状态细节由后续 reducer 阶段定义 |
| issues.edited | 编辑后当前 Issue body + 实时状态 | 重新分析当前正文；写入前复核状态/输入版本 | 使用旧 webhook payload 覆盖较新状态 | 当前 workflow 缺少实时读取由代码确认 |
| closed Issue + issues.edited | 实时 Issue state | 不执行正文分析副作用 | 仅凭旧事件 payload 执行写操作 | 计划契约；需事件重放测试 |
| Issue 作者 issue_comment.created | 当前这条评论 body + 当前 Issue 状态 | 仅在当前评论含有效快照且满足恢复条件时执行窄范围恢复 | 历史评论合并、评论区快照转换、评论区转换 Bot 评论 | 用户/维护者已确认产品边界 |
| 非作者 issue_comment.created | 作者身份/当前评论元数据 | no-op | 启动完整分析链或写 Issue | 当前 workflow 有作者过滤；需回归测试 |
| 重复/并发事件 | 同一 Issue 的多个事件 + 实时状态 | 最终收敛到最新状态；副作用幂等 | 假定 concurrency 是事务锁/FIFO 队列 | #273 现象 observed；实现策略待后续阶段 |

## 5. Label and comment-marker ownership

### 5.1 Labels

| Label | 所有权 | Workflow 可执行动作 | 备注 |
|---|---|---|---|
| 缺失快照(no-snapshot) | Workflow-managed | 按期望状态 add/remove | 缺失快照阻断状态恢复 |
| 需补充链接(needs-link) | Workflow-managed | 按期望状态 add/remove | 提醒补充可访问链接 |
| 链接失效(broken-link) | Workflow-managed | 按期望状态 add/remove | 现有 Workflow 同时用于 404/uncertain，后续需保留区分结果 |
| !bot | Maintainer/user-managed | 只读；不得由自动化删除或覆盖 | 人工豁免开关；Workflow 仅检查其存在 |

### 5.2 Comment markers

| Marker | 语义/所有权 | 本 Workflow 允许的动作 |
|---|---|---|
| &lt;!-- gkd-warning-missing --&gt; | Workflow warning | 仅更新/清理本 marker 所属评论 |
| &lt;!-- gkd-warning-unreachable --&gt; | Workflow warning | 仅更新/清理本 marker 所属评论 |
| &lt;!-- gkd-warning-404 --&gt; | Workflow warning | 仅更新/清理本 marker 所属评论 |
| &lt;!-- gkd-warning-uncertain --&gt; | Workflow warning | 仅更新/清理本 marker 所属评论 |
| &lt;!-- gkd-warning-recovery --&gt; | Workflow recovery notice | 仅更新/清理本 marker 所属评论 |
| &lt;!-- gkd-bot-comment --&gt; | 现有 Bot 转换输出 | 评论事件不再读取/合并/隐藏历史内容；正文事件是否创建转换输出由后续阶段实现 |

保护条件：不删除用户评论；不删除非本 Workflow marker 的 Bot 评论；不删除/覆盖用户管理标签；不得把 !bot 当作 Workflow-owned label。

## 6. Fixture format and evidence levels

manifest.json 每条 case 包含 case_id、Issue/Run URL、event、evidence、symptom、代码证据、fixture_input、expected、root_cause 与 redactions。

- confirmed：当前代码或原始运行/Issue 记录直接证明。
- observed：时间线/评论/日志记录了现象，但根因未必确定。
- unverified：无法取得原始输入或缺少足够证据。

合成输入、从 Bot 展示推导的最小结构均明确标注，不可冒充生产原件。

## 7. Verification

- [x] P01–P12 均有证据等级与 fixture 输入类型登记；原始附件缺失已显式标记。
- [x] 事件矩阵覆盖 opened/edited/closed-edited/作者评论/非作者评论/重复事件。
- [x] 评论与正文边界对应 PR #162 已确认产品决策。
- [x] 标签/marker 所有权和用户内容保护规则已记录。
- [ ] P03 完整 Markdown 场景通过真实脱敏输入复核。
- [ ] P04/P09/P12 原始 JSON/ZIP 可用性与成员结构复核。
- [ ] HTML 特殊字符在真实 GitHub 评论中的渲染验证（留待隔离环境验收）。
- [ ] 每条 fixture 接入可执行 unittest（阶段 5 建立完整回归门禁）。

## 8. Exit Criteria

当前阶段 **部分完成**。已冻结可证实的事件/评论/正文边界、标签/marker 所有权和 P01–P12 证据索引；但 P03 的完整上下文样本、P04/P09/P12 原始附件仍有缺口。阶段 1/2/3 的实现不得把这些未完成项解释为根因已证实；不得宣告 Phase 0 fully accepted。

## 9. Handoff

向阶段 1 提供事件矩阵、CurrentIssueState 所需字段和评论事件边界。
向阶段 2 提供链接提取与快照解析的正反例，并明确 P03/P04/P09/P12 的原始样本缺口。
向阶段 3/5 提供状态转换预期与回归用例 ID。
