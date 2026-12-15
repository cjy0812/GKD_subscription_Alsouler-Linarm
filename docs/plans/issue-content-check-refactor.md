# Issue Content Check 生产问题驱动重构计划

> 状态：**方案待审阅；未进入业务实现**
> 目标分支：`refactor/issue-content-check`
> 上游仓库：`Lin-arm/GKD_subscription`
> 本仓库：`cjy0812/GKD_subscription_Alsouler-Linarm`
> 计划依据：上游当前 `main` 的工作流与 Python 实现，以及生产问题跟踪 Issue #262 的记录。
>
> 本文是实施 Plan，不代表下列所有问题的根因均已证实。症状、代码事实、根因假设分别标注；进入实现前应先补齐可复现测试和必要的运行日志证据。

## 1. 重构目标

将现有 Issue 快照自动化从“事件触发后按多个 Job 分支执行副作用”的流程，调整为**基于当前 GitHub Issue 状态的幂等协调（State Reconciliation）**。

核心目标：

1. 生产问题优先：修复事件误触发、空值崩溃、链接误提取、快照识别错误、状态被并发运行覆盖、恢复条件不一致等已记录问题。
2. 状态一致性优先：每次运行都根据明确输入计算期望状态，再将 GitHub 当前状态收敛到期望状态；不依赖旧 Bot 评论作为隐式数据库。
3. 职责清晰：Python 负责纯分析与结果建模；GitHub Actions 负责事件适配、GitHub 状态读取和副作用执行。
4. 控制复杂度：不为本次重构引入数据库、服务端或新的第三方 Python 依赖；不以“通用框架化”为目标。
5. 保留可验证性：每类生产问题都必须有回归测试；CI 应真正执行测试，而不是仅存在本地测试脚本。
6. 控制运行成本：合并提交批次，减少无意义的 Push；不通过跳过必需检查来节省 CI。

## 2. 范围与明确决策

### 2.1 事件职责

| 事件 | 允许职责 | 明确不做 |
| --- | --- | --- |
| `issues.opened` | 分析 Issue 正文、检查链接、解析快照、协调标签/警告评论/Issue 状态；必要时发布正文快照转换结果 | 不分析历史评论 |
| `issues.edited` | 重新分析当前 Issue 正文并协调状态 | 不从历史评论补齐快照，不把旧 Bot 输出当输入 |
| `issue_comment.created` | 仅接受 Issue 作者本人当前这条评论；检查当前评论是否包含有效快照；满足恢复条件时恢复 Issue | 不合并历史评论、不读取旧 Bot 转换评论、不转换评论区快照、不发布评论区转换 Bot 评论、不查找/隐藏旧转换评论 |
| 其他评论作者 | 不执行恢复副作用 | 不触发完整分析链 |

**评论功能收缩是已确定的产品边界，不是待评估选项。** 其结果是：评论只承担“当前作者评论补充有效快照后恢复”的窄职责；后续正文编辑仍按正文自身内容判定，不回溯历史评论。用户若希望正文编辑后继续通过正文校验，应将快照链接保留在正文中。

### 2.2 本次不做

- 不引入 D1、SQLite、Redis 或其他数据库。
- 不引入新的 Python 第三方依赖；若后续证明必须引入，单独提交依赖与 ROI 说明并等待确认。
- 不将评论历史解析、评论区转换、旧 Bot 评论隐藏重新纳入范围。
- 不重写与 Issue 自动化无关的工作流。
- 不在缺乏证据时改变业务规则（例如哪些链接算快照、何时关闭 Issue、何时重新打开）。
- 不修改上游仓库；所有实现只在本 Fork 分支进行。

## 3. 生产问题基线

问题来源为上游 [Issue #262：近期 CI 自动化事件清单](https://github.com/Lin-arm/GKD_subscription/issues/262)。Issue 正文列出 1–6 项，后续评论补充 7–12 项。下表记录的是生产现象/待解决事项，不等同于根因已查明。

| 编号 | 生产问题 | 当前证据 | 计划处理方向 | 根因状态 |
| --- | --- | --- | --- | --- |
| P01 | 已关闭 Issue 编辑标题仍触发快照解析 | [#262](https://github.com/Lin-arm/GKD_subscription/issues/262) 第 1 项；当前 issues 只订阅 opened/edited，Job 条件使用 github.event.issue.state != 'CLOSED'。GitHub Actions 表达式字符串比较不区分大小写，因此大小写不是缺陷；真正缺口是仅信任事件 payload，没有在副作用前重新读取当前 Issue。 | 保留明确的活动类型过滤；State Loader 读取当前 Issue state/body/labels；Reconciler 写入前再次校验实时 state 与 input fingerprint，当前已关闭或输入已过期时不执行正文分析结果的写操作。 | 事件过滤意图存在；过期 payload 风险已由架构确认。当前代码尚无实时状态复核。 |
| P02 | 空安全事件崩溃，例如 activity id 为 null | [#274 Actions 记录](https://github.com/Lin-arm/GKD_subscription/actions/runs/30454964267)；#262 第 2 项；Lin-arm 确认 activityId 在应用启动、系统应用和高负载等情况下可能为 null | 将 null 视为可能出现的元数据缺失状态；在格式化前做空值保护，提供明确提示，不得让整个分析 Job 崩溃 | **崩溃路径已由当前代码确认**：`_parse_snapshot()` 用 `data.get("activityId", "")`，JSON 显式 null 会保留为 `None`；`short_activity_name()` 随后执行 `"." in activity_id` 会触发 `TypeError`。生产日志是否正好走到该栈仍待核对 |
| P03 | issues-commit body 中引用的快照链接被误解析 | [#260 评论](https://github.com/Lin-arm/GKD_subscription/issues/260#issuecomment-5060273502)；#262 第 3 项。维护者明确表示：引用内容中的快照链接不应作为本次 Issue 输入 | 链接提取增加 Markdown 上下文/边界规则，排除引用块、代码块和说明文本中的非目标链接；用反例测试固定边界 | 误提取现象与预期边界有记录；具体解析规则仍需通过样本测试确定 |
| P04 | 旧版快照判定问题 | [#268](https://github.com/Lin-arm/GKD_subscription/issues/268) 的实际 Bot 评论已标注 ⚠️旧版快照，设备/GKD 信息也被正常解析。当前 snapshot_parser.py 将缺少 appInfo（或为 null）的 JSON 标记为 legacy，formatter.py 负责展示警告。 | 暂不把“旧版快照”当作解析故障。保留兼容解析与明确的 legacy 标记；补充旧格式/新格式样本测试，确认旧格式是否按预期降级展示。只有找到错误输出或兼容性回归证据，才改变版本接受策略。 | 现有样本支持“旧版标记正常工作”；原始问题是否另有诉求未证实。不应未经证据改成拒绝旧版。 |
| P05 | 快照缓存功能不可靠 | #262 第 5 项；当前 workflow 使用固定 key `snapshots-${issue.number}`，并设置 `restore-keys: snapshots-`；save-cache Job 另有 `continue-on-error: true`。注意：[#465 运行日志](https://github.com/Lin-arm/GKD_subscription/actions/runs/42582510538)中的 `cache write denied` 来自 setup-uv 的**依赖缓存**，不是快照缓存；该次 `snapshots-465` 未命中，快照缓存保存 Job 因没有 `snapshots.json` 而跳过 | 缓存仅作可丢弃性能层；若保留，使用快照身份和 schema version 生成不可变 key；缓存失败不得影响业务结果 | 固定 Issue key 与 GitHub Cache 不可变语义构成结构性更新风险；#465 日志不构成“快照缓存写入权限失败”的证据。参考 [GitHub 缓存文档](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching#cache-hits-and-misses) |
| P06 | Issue 创建后短时间内再次编辑，触发重复 CI 和重复 Bot 评论 | [#262 第 6 项](https://github.com/Lin-arm/GKD_subscription/issues/262)；[#273 时间线](https://github.com/Lin-arm/GKD_subscription/issues/273)：Issue 在 15:15:53 与 15:16:18 各触发一次 `issues` Workflow（运行 [#30372498246](https://github.com/Lin-arm/GKD_subscription/actions/runs/30372498246)、[#30372532838](https://github.com/Lin-arm/GKD_subscription/actions/runs/30372532838)）；随后在 15:16:21、15:16:36 产生两条内容相同的 Bot 评论 | 增加按 Issue 编号的并发协调；执行副作用前重新读取最新状态并做幂等差异更新；明确 pending run 的队列策略 | **重复运行与重复评论已由时间线/运行记录确认**；当前 workflow 没有 concurrency 配置。GitHub 默认允许并发运行；并发组默认只保留一个 pending，后来的 pending 会替换之前的 pending，不能把它当 FIFO 队列 |
| P07 | 多次评论补充快照后，Bot 汇总丢失先前评论中的快照 | [#353](https://github.com/Lin-arm/GKD_subscription/issues/353) 时间线：较早的 Bot 汇总包含 `ActivitySearch`，后续汇总加入 `PlayDetailActvity` 却遗漏 `ActivitySearch`。当前 `find-comment@v4` 未设置 `direction`，其默认值为 `first`、`nth=0`，会返回第一条匹配评论；Workflow 随后把该评论作为历史来源。隐藏旧评论的 GraphQL 查询也使用 `comments(first: 100)` 后 `head -1` | 按已确定边界删除历史评论合并、评论区转换和旧 Bot 评论查找/隐藏；正文事件只分析正文，评论事件只处理当前评论恢复 | **历史来源选取过旧评论的结构性原因已确认**；具体输出丢失由 #353 时间线佐证。参考 [find-comment v4 action.yml](https://github.com/peter-evans/find-comment/blob/v4/action.yml) |
| P08 | 评论补充快照后，后续正文编辑再次触发缺失快照 | [#395](https://github.com/Lin-arm/GKD_subscription/issues/395) 对应运行依次为：issues [#37961646450](https://github.com/Lin-arm/GKD_subscription/actions/runs/37961646450)（16:47）、issue_comment [#37966225036](https://github.com/Lin-arm/GKD_subscription/actions/runs/37966225036)（17:26）、issues [#37967823979](https://github.com/Lin-arm/GKD_subscription/actions/runs/37967823979)（17:39）。评论运行恢复并重新打开 Issue；之后正文编辑运行仍只看到不含快照的正文，因而再次添加缺失标签并关闭 | 按已确认边界，评论事件只恢复当前评论所补充的快照；后续正文编辑只检查正文。将此作为明确的行为边界和回归测试，不把该样本误判为并发竞态 | **这组运行时间不重叠**，不能证明并发覆盖；它证明的是评论输入与正文输入的来源不同，以及正文不含快照时再次编辑会重新判缺失 |
| P09 | 用户上传的文件并非快照，却被当作可转换链接 | [#405](https://github.com/Lin-arm/GKD_subscription/issues/405) 附件 ZIP 实际只包含 `Screenshot_2026-10-19-13-54-15-663_li.songe.gkd.jpg`，没有 JSON 快照文件；Bot 仍把它作为普通 GKD 链接展示 | 将“附件 URL 存在”“附件可下载”“附件是有效快照”分开判断；ZIP 内必须存在并通过结构校验的快照 JSON，否则返回附件无效提示 | **无效附件样本已实际检查**；当前提取器按 GitHub attachment URL 分类，解析失败后仍可能进入通用链接展示分支 |
| P10 | Activity 名称截断过多 | #262 评论补充 [#422](https://github.com/Lin-arm/GKD_subscription/issues/422)，记录 `com.fanli.android.basicarc.ui.activity.SplashActivity` 被截断为 `SplashActivity`；当前 `short_activity_name()` 会取最后一个点号后的片段 | **默认显示简写**（如 `SplashActivity`），同时在该 Activity 名称旁提供默认折叠的 HTML `<details><summary>`，展开后显示完整类名。Tooltip（`title` 属性）仅作为可选增强，不作为唯一信息载体 | 展示决策已由用户确认；GitHub 官方文档确认 `<details>` 可用于 Issue/PR 评论等 Markdown 内容并默认折叠；Tooltip 在不同客户端的悬停体验不作为兼容性保证 |
| P11 | 评论补充快照后，编辑正文又重新触发“缺失快照” | #262 评论补充 [#445](https://github.com/Lin-arm/GKD_subscription/issues/445)。当前 `_merge_links()` 在评论事件中合并旧 Bot 评论与当前评论；正文编辑时只提取正文。2026-12-05 用户提出删除评论区链接识别/转换，维护者同意，理由是新旧评论快照混杂、难以辨认链接归属 | 按已确认产品边界：评论只负责当前评论恢复；正文编辑只分析正文，不读取历史评论。明确告知用户正文编辑后不继承评论里的快照 | 现象与当前实现行为已确认；删除历史评论支持是用户与维护者明确同意的范围收缩 |
| P12 | 有效快照未加载出具体信息 | [#465](https://github.com/Lin-arm/GKD_subscription/issues/465) 的 Issue 附件是 MarketingPopupWebViewActivity ZIP；此前对原始 ZIP 的检查记录为包含时间戳命名的 JSON 与 WEBP，JSON 有 id/appId/activityId/appInfo/gkdAppInfo/device/nodes 等字段。当前 snapshot_parser.py 会优先找 snapshot.json，再回退到任意 .json；下载、ZIP 读取、JSON 解码异常均被 except 静默转成 None。上层收到 None 后会把附件回退成通用 GKD 链接，解释了用户看到的降级输出，但不能确定最初失败点。 | 为下载、HTTP 响应、ZIP 成员列表、JSON 候选、JSON 解码、结构校验、SnapshotInfo 构建、formatter 输出分别增加非敏感阶段诊断；保留明确 parse_failed 结果，不把解析失败伪装成普通 GKD 链接。用 #465 原始附件做端到端回归。 | 降级路径已由代码确认；具体失败阶段仍未证实。当前解析器允许任意 .json，但对失败原因全部吞错。 |

### 3.1 生产样本与 Actions 运行证据复核

本节将原始 Issue 现象与真实 Workflow 运行记录分开，防止把时间相关性直接当成根因：

1. **#273 重复运行：** 两次 `issues` 运行分别在 15:15:53、15:16:18 启动，之后出现两条相同 Bot 评论。Issue 时间线记录了中间的标题重命名事件；这与 `issues.opened` 后紧接 `issues.edited` 的触发序列一致。当前 Workflow 没有 `concurrency` 配置，因此两次运行可并行执行。GitHub 文档说明默认允许并发；配置 concurrency 后默认也只保留一个 pending，后续 pending 会替换先前 pending。若需要保留排队事件，应显式评估 `queue: max`，但仍必须依赖每次执行时读取最新 Issue 状态来收敛，不能把它当作事务锁。参考 [GitHub concurrency 文档](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency)。

2. **#353 历史评论选取：** `peter-evans/find-comment@v4` 的默认 `direction` 是 `first`，默认 `nth` 是 `0`；当前 Workflow 没有覆盖这两个参数。它不是“自动取最新 Bot 评论”。因此后续评论事件可能拿到早期 Bot 汇总作为历史输入。另一个 GraphQL 查询也只取 `comments(first: 100)` 后用 `head -1` 选择第一条匹配评论。此历史评论路径已按产品决定整体删除，不需要再修补为复杂的历史合并器。

3. **#395 不应作为并发证据：** 三次对应运行按时间先后完成，没有观察到运行重叠。评论事件恢复 Issue 后，后续正文编辑仍按正文自身内容判断；如果正文不含快照，再次添加缺失标签并关闭是当前边界下的预期行为。该样本应测试“评论恢复”和“正文重新校验”的语义，而不是据此声称发生了并发覆盖。

4. **#405 与 #465 是不同类型的解析失败：** #405 附件只是 JPEG 截图 ZIP，不是快照；#465 附件则包含结构完整的 JSON 快照。两者都只输出通用 GKD 链接，说明当前用户可见结果没有区分“无效附件”和“有效附件下载/解析失败”。

5. **缓存日志必须分清对象：** #465 运行中的 `snapshots-465` 是快照缓存 miss，保存 Job 因没有缓存文件而跳过；日志中 `cache write denied` 出现在 setup-uv 的 Post 步骤，属于 Python 依赖缓存。不得把它记录为快照缓存写权限失败。固定快照缓存 key 的不可变更新风险仍然存在，但需要独立验证。

6. **#262 的评论功能收缩已有明确共识：** 2026-12-05 用户提出删除后续评论链接识别/转换，维护者回复同意。实施时应直接删除旧历史评论状态路径，而不是尝试修补旧 Bot 评论的排序、去重和隐藏逻辑。

### 3.2 Activity 名称展示约定（P10）

用户已确认采用“单行摘要入口、点击展开完整值”的展示方式：

- 默认只显示一行：`<strong>Activity：</strong> <code>SplashActivity</code>`。
- 该行整体作为 `<details>` 的 `<summary>`，点击 Activity 简写即可展开完整限定类名；不额外增加“查看完整 Activity”一行，也不另设 Tooltip。
- 推荐输出结构：

```html
<details>
<summary><strong>Activity：</strong> <code>SplashActivity</code></summary>

<code>com.fanli.android.basicarc.ui.activity.SplashActivity</code>
</details>
```

- 完整 Activity 类名必须保留在分析数据中，不得在解析阶段丢弃包名；展示层只负责生成简写和展开内容。
- GitHub 官方文档确认 `<details>` / `<summary>` 可用于 Markdown 内容并默认折叠。实现时仍需通过实际 GitHub Issue/PR 评论渲染验证该嵌套 HTML 结构；若 GitHub 清洗或客户端渲染不符合预期，再回退到独立折叠块。
- 测试需验证：短类名、完整限定类名、Activity 缺失/null、默认折叠、点击摘要可展开、完整字符串未截断/转义损坏，以及最终评论只占一行默认可见空间。

### 3.2 当前代码可直接确认的结构性风险

以下不是根因推断，而是当前上游代码/配置中可直接观察到的事实：

1. `issue_content_check.yml` 的 `issue_comment.created` 路径会查找旧 Bot 转换评论、读取历史链接，并在转换 Job 中查询 GraphQL Node ID、隐藏旧评论。这与本计划确定的评论功能边界不符。
2. Workflow 定义了 `pre-check` 并输出 `needs_analysis`，但后续分析步骤使用的 `SKIP_ANALYSIS` 被固定表达式设置为 false；当前文件中未见将 `pre-check.outputs.needs_analysis` 接入分析条件的引用。应删除死逻辑或完成真实接线，不能保留误导性预检查。
3. 当前缓存使用固定 Issue 级 key，且保存 Job `continue-on-error: true`。GitHub Actions Cache 的既有 key 内容不可修改，固定 Issue key 无法可靠保存后续更新；但 #465 日志中的 `cache write denied` 属于 setup-uv 依赖缓存，不是快照缓存。
4. `IssueChecker.analyze()` 同时接收正文、当前评论、历史评论内容和历史来源，并通过 `_merge_links()` 混合输入；`find-comment@v4` 当前又使用默认 `direction=first`、`nth=0`，因此旧 Bot 评论可能成为过期的隐式状态来源。
5. 当前 NetworkCheckResult 保留 good/fail/uncertain 三类链接；IssueChecker 的最终状态是 fail-first。需重点验证混合结果下 warning_type='recovery' 是否错误覆盖仍存在的失败/不确定链接。
6. 当前 `handle-recovery` 依赖多个 handler Job 的 skipped/result 状态；恢复路径与多个并行副作用节点耦合，增加了状态组合数量。
7. 已检查当前 `.github/workflows/` 下全部 5 个 Workflow；没有任何一个调用 `scripts/python/tests/run_tests.sh`。`check_fix_push.yml` 与 `pull_request_check.yml` 执行的是 pnpm check/format/lint，并未运行 Python unittest/Ruff；Python 测试目前没有接入真实 CI 门禁。
8. 当前 workflow 对分析输出和缓存数据使用 Job outputs 传递；需要为输出缺失、空字符串、超长数据和步骤失败定义明确行为。
9. `issue_content_check.yml` 在 Workflow 顶层授予 `actions: write`，分析 Job 因而也继承写缓存权限；应按 Job 实际需要拆分权限，分析 Job 只读缓存，保存缓存的 Job 单独获得写权限。

## 4. 目标架构

### 4.1 数据流

```text
GitHub Event
    |
    v
Event Adapter
  - 识别 issues / issue_comment
  - 校验 action、作者、模板白名单、!bot 豁免
  - 生成规范化输入
    |
    v
State Loader (GitHub Actions / gh)
  - 读取当前 Issue state、labels、body
  - 仅在 issue_comment 时读取当前 event comment
  - 不读取历史 Bot 转换评论
    |
    v
Pure Analyzer (Python)
  - Markdown 边界识别与链接提取
  - 快照类型/版本/附件结构识别
  - activity 元数据空值安全
  - 逐链接网络检查与快照解析
  - 输出结构化 AnalysisResult
    |
    v
State Reducer (Python，纯函数)
  - 输入：当前状态 + AnalysisResult + 事件意图
  - 输出：DesiredIssueState
  - 不调用 GitHub API，不执行副作用
    |
    v
Single Reconciler (GitHub Actions / gh)
  - 重新确认关键状态/输入未过期
  - 按差异幂等更新 labels / comments / issue state
  - 每个 Issue 串行协调
    |
    v
Verification
  - 读取最终状态
  - 对照 DesiredIssueState
  - 失败时明确失败，不静默吞错
```

### 4.2 模块职责

| 模块 | 职责 | 禁止事项 |
| --- | --- | --- |
| Event Adapter（Workflow） | 事件过滤、输入规范化、权限最小化 | 不在 YAML 中复制复杂业务规则 |
| State Loader（Workflow） | 读取 GitHub 当前状态与本次事件输入 | 不把旧 Bot 评论作为业务状态数据库 |
| Extractor（Python） | Markdown 边界、URL 提取、类型分类 | 不根据任意 URL 命中推断快照有效 |
| Snapshot Inspector（Python） | 快照文件结构、版本与元数据解析 | 不吞掉解析异常并伪装成功 |
| Network Checker（Python） | 每条链接独立记录 ok / 404 / uncertain / skipped | 不用单一汇总状态覆盖逐链接结果 |
| Analyzer（Python） | 组合各项检查，生成不可变结构化结果 | 不读写 GitHub 状态 |
| State Reducer（Python） | 将当前状态与分析结果映射为期望状态 | 不执行 API 调用或网络副作用 |
| Reconciler（Workflow） | 幂等执行标签、评论、开关 Issue 等变更 | 不根据过期的 Job 输出盲目执行 |
| Cache Adapter（Workflow/Python） | 缓存已解析快照的可复用数据 | 不决定 Issue 是否关闭/恢复 |

### 4.3 AnalysisResult 最小数据模型

实施时按 dataclass 建模，建议包含：

- `event_kind`、`event_action`、`issue_number`、`actor_login`
- `input_fingerprint`：本次正文/当前评论相关输入的稳定摘要，用于识别过期分析结果
- `links[]`：原始 URL、规范化 URL、来源（body/current_comment）、类型、提取位置
- `network_result`：逐链接状态、HTTP 状态码、错误类别、可重试标记
- `snapshot_result`：是否为有效快照、版本、解析状态、activity 原始值、可展示元数据
- `warnings[]`：稳定 warning code、关联链接、面向用户的说明
- `recovery_eligible`：是否满足当前事件的恢复条件
- `diagnostics[]`：可供 Actions 日志和测试断言的诊断信息

不得只输出 `has_snapshot`、`network_status` 这类相互独立但语义模糊的布尔/字符串集合，再由多个 Job 各自解释。旧输出变量可在迁移期间保留兼容层，但最终应由一个明确的 DesiredIssueState 驱动副作用。

### 4.4 DesiredIssueState 与幂等协调

Reducer 输出明确的期望状态，例如：

- 需要保留/添加/移除哪些工作流管理标签；
- 每种 warning marker 对应的评论内容或删除/替换动作；
- Issue 应保持 open、保持 closed，或在满足恢复条件时 reopen；
- 是否需要发布正文转换评论（仅 issues 正文事件）；
- 本次事件是否无副作用（例如非作者评论）。

Reconciler 先读取当前状态，再计算差异并执行。标签操作只处理本工作流管理的标签，不覆盖用户标签；评论通过稳定 HTML marker 定位并更新；Issue 状态变更必须满足明确前置条件。重复执行相同 DesiredIssueState 不应产生重复评论或额外状态变更。

**禁止**将“某个 Job skipped”作为领域状态本身。Job 运行结果只属于编排层，业务状态由 AnalysisResult/DesiredIssueState 表达。

## 5. 具体实施阶段

### 阶段 0：冻结行为契约与生产样本

- [ ] 0.1 将 P01–P12 建立为测试追踪矩阵，给每个问题指定输入样本、预期分析结果、预期 GitHub 副作用。
- [ ] 0.2 保存可公开复现的 Issue body、评论、附件元数据和必要日志片段；隐去 token、个人敏感信息。
- [ ] 0.3 明确现有业务规则：模板白名单、`!bot` 豁免、作者评论限制、标签语义、关闭/恢复条件、警告 marker。
- [ ] 0.4 固化评论功能边界：仅当前作者评论可触发恢复；不读取历史评论，不转换评论链接，不隐藏旧转换评论。
- [ ] 0.5 对每个问题标注“已证实现象 / 待证根因 / 回归测试”，不得用问题标题代替根因分析。

**验收：** P01–P12 均有可追踪记录；无法取得样本的条目标记为待验证，不阻断其他已证实问题的修复。

### 阶段 1：输入与事件边界修复

- [ ] 1.1 将事件类型与事件 action 映射为显式输入模型；拒绝未知事件，不让缺失字段隐式落入默认分支。
- [ ] 1.2 对 `issues.opened/edited` 检查模板标记、`!bot`、Issue 当前状态；已关闭 Issue 的编辑不得触发正文转换或关闭/恢复副作用。
- [ ] 1.3 对 `issue_comment.created` 仅分析当前评论；要求评论作者等于 Issue 作者，且当前 Issue 确有可恢复的工作流警告状态。
- [ ] 1.4 删除 `find-old-bot`、`get-history`、旧 Bot Node ID 查询、GraphQL minimize 相关步骤和 Python 历史评论参数/解析函数调用。
- [ ] 1.5 删除无效的 `pre-check/needs_analysis` 死逻辑，或在有明确需求和测试后接入；不得保留当前“计算但不消费”的状态。
- [ ] 1.6 对 event payload 的 `body`、`comment`、`labels`、用户字段和 activity id 做空值/类型验证；activity id 为 null 时返回结构化的“元数据缺失”结果，不崩溃。
- [ ] 1.7 对 Workflow 权限按 Job 实际副作用收敛；分析 Job 不需要写权限时不授予写权限。

**验收：** closed Issue edited 不触发业务副作用；非作者评论不恢复；作者评论仅检查当前评论；null activity id 不抛未处理异常；评论历史相关代码路径完全移除。

### 阶段 2：快照识别与解析可靠性

- [ ] 2.1 将 Markdown 链接提取改为可测试的边界规则；覆盖引用块、代码块、普通文本、GitHub 引用、commit body、图片/附件链接及多链接场景。
- [ ] 2.2 为每个 LinkInfo 保留 source、原始 URL、规范化 URL、display text 和位置；不得在归一化过程中丢失来源信息。
- [ ] 2.3 分离“URL 属于受支持类型”“附件可访问”“附件内容是有效快照”“快照解析成功”“元数据完整”五个判断。
- [ ] 2.4 通过 ZIP 结构/必要文件/版本字段验证附件，普通图片或任意文件不得仅凭 GitHub attachment URL 被认定为快照。
- [ ] 2.5 明确旧版快照的识别规则；旧版是否接受、警告或拒绝必须由样本与产品规则确定，不在实现中猜测。
- [ ] 2.6 Activity ID 缺失时保留原始 package/activity 信息；展示截断只发生在 formatter 层，不得破坏原始值。
- [ ] 2.7 快照元数据加载失败时保留失败阶段和原因；区分下载失败、ZIP 无效、版本不支持、字段缺失和 activity 信息缺失。
- [ ] 2.8 网络检查按链接逐项保存结果；允许同一 Issue 同时存在有效、404 和 uncertain 链接。汇总状态不得掩盖逐链接失败信息。

**验收：** P02–P04、P09、P10、P12 对应测试通过；混合网络结果不会把失败链接误报为全部成功；任何“有效快照”结论都能追溯到具体验证步骤。

### 阶段 3：状态归约与副作用协调

- [ ] 3.1 新增纯函数 reducer：输入当前 Issue 状态与 AnalysisResult，输出 DesiredIssueState。
- [ ] 3.2 将标签、评论、Issue open/closed 状态的决策从多个 Job 的 `if/needs/skipped` 组合中迁出。
- [ ] 3.3 将现有多个 handler 的副作用收敛到单一 Reconciler Job，按固定顺序执行；分析阶段不执行 GitHub 写操作。
- [ ] 3.4 通过稳定 marker 对每类警告评论执行 upsert；不依赖“查找第一条评论”来代表全部历史状态。
- [ ] 3.5 Recovery 只清理本工作流明确拥有的标签和评论 marker；不得批量删除不属于本工作流的 Bot 评论。
- [ ] 3.6 任何关闭/重新打开操作前再次确认当前 Issue 状态及本次 DesiredIssueState 仍有效；命令失败不得使用 `|| true` 静默伪装成功。
- [ ] 3.7 Reconciler 完成后读取最终状态并验证；不一致时让 Job 失败并输出诊断信息。

**验收：** 同一输入重复执行两次，第二次不产生额外评论/标签变更；恢复不会误删其他评论；失败可被 Actions 明确识别。

### 阶段 4：并发、过期输入与缓存

- [ ] 4.1 配置按 Issue 编号分组的 concurrency，避免同一 Issue 的 Reconciler 同时写状态。
- [ ] 4.2 明确 `cancel-in-progress` 策略；不得取消正在执行的状态写入后留下半完成状态。
- [ ] 4.3 注意 GitHub concurrency 对 pending run 的限制：同组最多保留一个 pending，新的 pending 可能替换旧 pending。因此不能依赖“每个事件一定按 FIFO 执行”；每次真正执行时必须读取当前 Issue 最新状态并重新协调。
- [ ] 4.4 在执行副作用前核对 input fingerprint / 当前状态；若输入已过期则不执行旧结果，退出并依赖最新事件或受控重试完成收敛。
- [ ] 4.5 暂缓缓存重构，先让无缓存路径正确。缓存不得参与快照有效性、警告、关闭或恢复的业务决策。
- [ ] 4.6 若保留缓存，改为按规范化快照身份 + schema version 构造不可变 key；只精确读取对应 key，避免用过宽 restore prefix 读入其他 Issue 的无关数据。
- [ ] 4.7 缓存写入失败只记录 warning/metric，不改变业务分析结果；移除用 `continue-on-error: true` 掩盖关键业务失败的做法。缓存专用 Job 的失败可单独降级。
- [ ] 4.8 不把 GitHub Actions Cache 当作可更新数据库；若未来确实需要跨事件事务状态、持久队列或可靠重试，再单独论证外部持久化方案。

**验收：** 并发事件不会由旧结果覆盖新状态；输入过期时不执行副作用；关闭缓存后所有业务测试仍通过；缓存 miss/write failure 不影响结果正确性。

### 阶段 5：测试与 CI 门禁

- [ ] 5.1 将 P01–P12 映射到单元测试、场景测试和必要的 Workflow 集成测试。
- [ ] 5.2 为 extractor、snapshot inspector、network aggregation、reducer、reconciler 分别建立边界测试。
- [ ] 5.3 覆盖事件矩阵：opened、edited、closed Issue edited、作者评论、非作者评论、无评论正文、空 body、null activity id、重复事件、并发事件。
- [ ] 5.4 覆盖状态矩阵：缺失快照、有效快照、旧版快照、普通附件、部分 404、403/5xx uncertain、解析失败、恢复成功、恢复条件不满足。
- [ ] 5.5 将 Ruff 与 unittest 接入真实 GitHub Actions CI；确认 workflow 实际调用测试命令，且测试失败会使必需检查失败。
- [ ] 5.6 修正测试脚本对 `origin/main..HEAD` 的依赖风险；CI checkout 深度和远端引用缺失时不得静默跳过测试。
- [ ] 5.7 增加 workflow YAML 静态校验；对关键表达式和权限变更做审查。
- [ ] 5.8 对关键生产样本做回归验证；必要时在测试仓库/测试 Issue 中验证真实 GitHub 副作用，不直接用生产 Issue 做破坏性试验。

**验收：** Python/YAML 变更必定执行对应测试；测试失败不能绿灯；P01–P12 的可复现样本均有自动化覆盖或明确记录无法自动化的原因。

### 阶段 6：文档与迁移交付

- [ ] 6.1 更新 `.claude/skills/gkd-issue-ci/SKILL.md`，移除与实际架构不一致的 Orchestrator/Worker 旧流程描述。
- [ ] 6.2 更新 `scripts/python/README.md`、`reference.md`、测试场景文档和 workflow 注释。
- [ ] 6.3 提供旧 Job → 新模块的迁移映射，列出删除的评论转换路径和保留的正文转换/评论恢复路径。
- [ ] 6.4 在 PR 中记录每一阶段的改动文件、测试结果、CI run 链接、未解决问题与风险。
- [ ] 6.5 只有所有必需验收项通过并经人工审阅后，才将 Draft PR 标记为 Ready for review。

**验收：** 文档、代码、测试和真实 Workflow 行为一致；未完成项与已知限制显式列出。

## 6. 建议的目标 Workflow 形态

目标不是机械地把所有步骤塞进一个巨大脚本，而是减少跨 Job 状态传递和分支组合：

1. 一个 `reconcile-issue` Job：负责 checkout、环境准备、读取当前 Issue 状态、执行分析/reducer、执行幂等写入和最终验证。
2. Python 在该 Job 中运行一次；Analyzer/Reducer 纯计算，不调用 GitHub API。
3. GitHub 写操作集中在 Reconciler，按固定顺序执行。
4. 缓存作为独立可选优化，不作为 Reconciler 的前置依赖；缓存失败不阻断正确业务结果。
5. Workflow 只保留清晰的事件过滤、权限、并发策略和必要的步骤边界。

是否能将全部 handler Job 合并为单 Job，需先核对 GitHub API 权限、运行时长和日志可诊断性；若单 Job 造成超时或权限扩大，则保留少量有明确边界的 Job，但不得恢复依赖 Job skipped 状态推导业务语义的设计。

## 7. GitHub Actions 与现成 Action 的采用原则

- 保留官方 `actions/checkout`、`actions/setup-python`、`astral-sh/setup-uv` 等环境准备工具，前提是版本和权限经审查。
- 评论 upsert 若用现成 Action，必须确认其行为能表达稳定 marker、更新已有评论、避免重复创建；不能只因减少 YAML 行数而引入。
- 复杂状态决策、Markdown 解析和快照判断仍属于项目业务逻辑，不应转交给通用 Action。
- 任何第三方 Action 必须评估维护状态、固定到完整 commit SHA 的供应链风险、权限和输入注入面。
- 在完成候选比较前，不承诺新增任何第三方 Action；默认优先复用 GitHub CLI/API 与现有 Python 代码。

## 8. 提交与 CI 资源策略

1. 先完成纯只读调查与测试设计；实现按阶段形成完整变更批次。
2. 每阶段本地先运行 Ruff、unittest、YAML 检查，再集中 Push。
3. Push 前检查本次变更会触发哪些 Workflow；避免无关文件导致额外 CI。
4. 不使用跳过必需检查的 commit message 标记，不通过弱化测试门禁来减少运行次数。
5. PR 保持 Draft，直到所有阶段验收完成；每次更新在 PR 描述中维护阶段状态和验证证据。

## 9. 工作量估算

以下是工程估算，不是 GitHub 运行数据或历史工时统计。需在阶段 0 完成复现后再校准。

| 工作包 | 预计投入 | 说明 |
| --- | ---: | --- |
| 生产样本整理与行为契约 | 2–4 h | P01–P12 的输入、预期结果和证据 |
| 事件边界与评论路径收缩 | 2–4 h | 删除历史评论关联/转换路径，保留当前评论恢复 |
| 提取、快照识别与元数据健壮性 | 5–9 h | P02–P04、P09、P10、P12 |
| 状态 Reducer 与 Reconciler | 5–9 h | 幂等差异更新、统一恢复与警告状态 |
| 并发与缓存策略 | 2–4 h | concurrency、过期输入、缓存降级 |
| 测试/CI/文档/验收 | 4–7 h | 场景测试、真实 CI 门禁、文档同步 |
| **合计** | **20–37 h** | 依赖问题复现难度与现有测试覆盖 |

评论区历史链接合并、评论转换、旧 Bot 评论关联与隐藏已从本次范围删除。此前对该功能线的粗略估算为原方案约 12–21 h、收缩后约 4–8 h，节省约 8–13 h；这是**该功能线的估算差值**，不能解释为整个重构减少 50%–65%。

## 10. 风险与待确认项

- **旧版快照规则：** 需依据 #268 样本和上游规则确认，不预设“旧版一定拒绝”。
- **activity id null：** Lin-arm 已确认 null 在部分环境下属于正常输入；具体失败堆栈仍需从 #274 Actions 日志核验。
- **混合网络状态：** 当前聚合逻辑存在成功链接优先返回 ok 的实现，必须先补测试确认是否与业务期望冲突。
- **concurrency：** 同组 pending run 可能被替换，不能将 concurrency 当作持久队列或事务锁。
- **评论边界变化：** 评论历史转换删除后，正文编辑不会再从旧评论恢复快照；该行为是明确取舍，需在文档/用户提示中说明。
- **缓存：** Actions Cache 是可丢弃缓存，不保证更新同一个 key；不能用它保存必须一致的 Issue 状态。
- **副作用部分成功：** GitHub API 多次写操作不是事务；Reconciler 必须可重复执行，并在每次执行时重新读取状态以完成收敛。

## 11. 实施门槛

本 PR 当前只交付设计，不包含业务实现。开始实施前必须完成：

- [ ] 用户审阅并确认本 Plan 的目标架构与评论功能边界。
- [ ] P01–P12 的生产样本/证据矩阵已建立。
- [ ] 所有涉及关闭、重新打开、删除评论的副作用均有明确保护条件。
- [ ] 测试矩阵和 CI 门禁已确定。
- [ ] 实施批次、预期 CI 触发和回滚方式已列出。

未满足上述门槛前，不修改生产业务 Workflow/Python 实现。


## 12. 阶段 0 复核结论与最终实施基线（2026-12-15）

本节是对前文调查项的证据校正与实施约束。若本节与前文旧描述冲突，以本节的复核结论为准。

### 12.1 已纠正的判断

1. **P01：大小写不是根因。** GitHub Actions 表达式字符串比较不区分大小写，故 CLOSED 与 closed 的比较不会仅因大小写而失效。当前缺口是 Workflow 只依据事件 payload 的状态；事件延迟或重放时，payload 可能不是执行时的最新状态。执行副作用前必须通过 GitHub API 重新读取当前 Issue。
2. **P04：#268 当前证据更像兼容标记而非解析故障。** 原始 Bot 评论已成功输出 App、Activity、Android/GKD 版本与设备表，并显示“⚠️旧版快照”。当前 parser 在缺少 appInfo 时标记 legacy，formatter 显示警告。没有证据证明旧版标记本身错误；不得直接把旧格式改成拒绝。
3. **网络归约：撤销“成功优先掩盖失败”的旧判断。** IssueChecker._get_network_status() 明确先检查 fail_urls，再检查 uncertain_urls，最后才是 good_links。但 recovery 逻辑存在更实质的问题：has_valid_snapshot 只要求任意一条链接进入 good_links，再加上存在任一工作流警告标签，就可能设置 warning_type='recovery'；它没有要求所有相关链接均无 404/uncertain。结果可能是失败警告与 recovery 同时生成，Recovery Job 随后清理失败标签/评论。Reducer 必须定义“全部必要条件通过”才允许恢复。
4. **P12：已确认失败会被静默降级，尚未定位最初失败点。** parser 将下载/ZIP/JSON 异常吞成 None；上层再把无法解析的附件显示成通用 GKD 链接。因此“通用链接”不能证明解析成功。必须增加阶段诊断后才能确定 #465 最初在哪一步失败。
5. **P06：并发建议更新。** GitHub 当前支持 concurrency.queue: max，同一组最多允许 100 个 pending，并按进入等待队列的时间 FIFO 处理；队列满时额外运行会被取消。不得同时配置 queue: max 与 cancel-in-progress: true。仍需用实时状态复核与 fingerprint 防止旧事件写回。
6. **CI：最新两个相关检查已完成成功。** 当前 head 665cbf3345d31129ac1b7313ec867e70928bceeb 的 pull_request_check Run 49471494559 与 check_fix_push Run 49471485117 均为 completed/success。它们只验证当前文档变更触发的现有检查，不代表未来 Python/Workflow 测试门禁已建立。

### 12.2 最终目标数据契约

**EventContext**
- event_name、event_action、delivery_id/run_id、issue_number、actor_login
- issue_author_login、event_comment_id（仅评论事件）
- event_body（事件输入原文，仅用于区分当前评论等必要用途）

**CurrentIssueState**
- 从 GitHub API 实时读取：state、body、labels、author、updated_at
- 不以旧 Bot 评论、Job skipped 状态或 Cache 作为事实源

**AnalysisResult**
- input_fingerprint：对规范化后的当前 Issue body、事件类型/动作、当前评论 ID 与评论正文生成稳定摘要
- links[]：原始 URL、规范化 URL、来源（body/current_comment）、类型、提取位置
- network_checks[]：逐链接 ok/404/uncertain/skipped、HTTP 状态码、可重试性与错误类别
- snapshots[]：有效性、格式版本、解析阶段、Activity 原始值及展示元数据
- warnings[]：稳定 warning code、关联链接、用户可见文案
- diagnostics[]：不含 token/隐私数据的阶段诊断
- analysis_status：complete/partial/failed，不得把解析失败当作成功

**DesiredIssueState**
- 仅包含本 Workflow 管理的标签差异、marker 评论 upsert/delete、Issue open/closed 目标状态、正文转换评论动作
- recovery_allowed 必须由完整规则计算，不允许由“存在任意一条成功链接”推断
- 对混合链接，默认保留每条链接结果；只要仍存在应阻断恢复的 404/uncertain，就不得清除相应警告或 reopen
- 对评论事件，只分析当前 Issue 作者的当前评论；不把正文和历史评论合并为快照输入

### 12.3 推荐 Workflow 拓扑与权限

采用 **Analyze（只读）→ Reconcile（写入）** 两个 Job，而不是把所有业务副作用散落到多个 handler Job：

1. analyze：事件适配、读取当前 Issue、提取链接、快照解析、网络检查、纯函数 reducer；不执行 GitHub 写操作。
2. reconcile：依赖 analyze 的结构化结果；重新读取当前 Issue，校验 fingerprint/state；只按差异写入标签、marker 评论和 Issue 状态；最后重新读取并验证结果。
3. 两个 Job 之间只传递有 schema/version 的 JSON 结果；限制输出体积，使用安全编码，不将用户输入拼入 shell 命令。若分析结果可能超过 Job Output 限制，改用短期 artifact 并验证来源/完整性，不把大段原文塞进 outputs。
4. 删除多个 handle-* Job 及其 needs.*.result == 'skipped' 领域判断。Job 运行状态仅用于编排，不代表业务状态。
5. analyze 仅授予 contents: read（若只读 Issue API，则另授 issues: read）；reconcile 授予 issues: write。Workflow 默认权限收紧；不再全局授予 actions: write。
6. 第一阶段移除快照 Cache restore/save，先建立无缓存正确性基线；确认确有性能收益后再单独恢复 Cache，使用快照身份 + schema version 的不可变 key。Cache 不参与任何业务判断。
7. 并发按 Issue 编号设置 workflow-level concurrency，采用 queue: max、不启用 cancel-in-progress；明确 100 pending 上限。每次执行仍必须重新读取实时状态，不能把 concurrency 当作事务锁或恰好一次保证。
8. 写操作采用 marker upsert 与差异标签更新；不删除非本 Workflow 管理的评论/标签。Issue API 多次写操作不是事务，Reconciler 必须可重入，并在部分成功后再次运行能够收敛。

### 12.4 文件级实施映射

| 文件/目录 | 变更职责 |
| --- | --- |
| .github/workflows/issue_content_check.yml | 重写事件过滤、Job 拓扑、concurrency、Job 权限；删除历史评论/多 handler/Cache 依赖 |
| scripts/python/entry/check_issue.py | 只做输入适配与结构化输出，不再读取 HISTORY 环境变量 |
| scripts/python/api/issue_checker.py | 移除 history_content/history_source/_merge_links；仅分析正文或当前评论 |
| scripts/python/api/base.py | 逐链接检查结果建模；明确失败、部分成功与不确定状态，不用单一 status 丢失细节 |
| scripts/python/core/extractor.py | Markdown 区块边界与来源追踪；覆盖引用块/代码块/普通文本/附件 |
| scripts/python/core/snapshot_parser.py | 分阶段错误结果、ZIP/JSON 结构校验、旧版兼容与 Activity null 安全 |
| scripts/python/core/checker.py | 网络请求错误分类与可重试信息 |
| scripts/python/formatter.py | 安全输出、Activity 单行 summary 展示；保留完整类名 |
| scripts/python/utils/models.py | Event/Link/Network/Snapshot/Analysis/DesiredState 数据契约 |
| 新增 scripts/python/core/state_reducer.py | 纯函数：CurrentIssueState + AnalysisResult → DesiredIssueState |
| 新增 scripts/python/api/reconciler.py（或等价 Workflow 脚本） | GitHub API 差异写入、marker upsert、最终状态验证 |
| scripts/python/tests/ | 新增事件矩阵、reducer、混合网络、快照解析、回归样本测试 |
| 新增 .github/workflows/python_ci.yml | PR/push 路径过滤；无条件运行 Ruff、unittest、Workflow YAML/actionlint 校验 |
| scripts/python/tests/run_tests.sh | 移除依赖 origin/main..HEAD 的静默跳过逻辑；CI 直接调用测试命令 |
| .claude/skills/gkd-issue-ci/SKILL.md、scripts/python/README.md | 更新架构、事件边界、测试命令和故障诊断说明 |

文件名是实施映射建议；若阶段 0/1 发现现有模块边界更合适，可在实施 PR 中调整，但不得改变已确认的行为契约。

### 12.5 必须新增的回归用例

| 领域 | 用例 | 预期 |
| --- | --- | --- |
| 事件 | closed Issue 的旧 edited payload 到达，但 API 当前状态仍 closed | 不执行转换、恢复、关闭等写操作 |
| 事件 | payload 显示 open，但实时 Issue 已 closed | 实时状态优先，拒绝旧输入 |
| 事件 | 非作者评论、作者评论无链接、作者评论有链接 | 非作者无副作用；无链接 no-op；有效当前评论仅按恢复规则处理 |
| 输入 | null body、null activityId、错误 JSON 类型、缺失字段 | 结构化 partial/invalid 结果，不抛未处理异常 |
| 提取 | 引用块、代码块、commit 引用内容中的链接 | 不把被引用/代码中的 URL 当成用户提供的有效快照（按阶段 0 固化规则） |
| 版本 | #268 legacy JSON 与当前 JSON | legacy 标记/展示稳定；兼容字段可解析，不擅自拒绝旧版 |
| 附件 | #405 只有 JPEG 的 ZIP、#465 有 JSON + 图片的 ZIP | 前者 invalid_attachment；后者必须明确报告下载/解析各阶段 |
| 网络 | good + 404、good + uncertain、仅 404、仅 uncertain | 保留逐链接状态；混合失败不能进入 recovery |
| 恢复 | 已有 warning label + 任意一条 good，但另一条 404/uncertain | 不清除失败警告、不 reopen |
| 幂等 | 同一 DesiredIssueState 连续执行两次 | 不新增重复评论，不反复改标签/状态 |
| 并发 | opened + edited + 多次 comment 快速到达 | 同一 Issue 串行；旧 fingerprint no-op；最终状态与最新事实源一致 |
| 权限 | analyze Job 与 reconcile Job 的 token permissions | 分析 Job 无写权限；只有 Reconciler 有 issues:write；无 actions:write |
| 输出安全 | 用户 body/comment 含 shell 元字符、换行、伪造 marker、超长内容 | 不执行 shell 注入；marker 匹配严格；输出大小受控 |
| 展示 | Activity 短名、完整类名、null、HTML 特殊字符 | 默认单行 summary；展开显示完整安全转义值；真实 GitHub 评论验证 HTML 渲染 |

### 12.6 分阶段交付与依赖

| 批次 | 内容 | 前置条件 | 交付门槛 |
| --- | --- | --- | --- |
| A. 行为契约与测试夹具 | 固化 P01–P12 证据等级、样本、标签/评论 marker 与恢复规则 | 用户批准 Plan | 测试矩阵覆盖所有已确认规则；未知根因标为未证实 |
| B. 纯分析层 | extractor/parser/network models、Activity null、P04 legacy、P12 diagnostics | A | 单元测试全通过；不产生 GitHub 副作用 |
| C. Reducer | DesiredIssueState、混合网络阻断恢复、事件状态规则 | B | 纯函数测试完整；所有状态分支可枚举 |
| D. Workflow/Reconciler | 两 Job 拓扑、实时 State Loader、fingerprint、marker upsert、最小权限、并发 | C | 测试仓库/测试 Issue 集成验证；重复运行幂等 |
| E. CI/文档/验收 | Python CI、actionlint、README/Skill、真实 GitHub Activity HTML 渲染 | B–D | 必需检查成功；回归矩阵全部通过；PR 审阅完成 |

### 12.7 回滚与失败处理

- 实施期间保留每批独立 commit；回滚优先 revert 最近一个批次，不在生产 Workflow 处于半迁移状态时同时启用新旧两套写入器。
- 上线切换采用单一写入路径：新 Reconciler 验收通过后再移除旧 handlers；不得让新旧 workflow 同时写同一 Issue。
- 若 Reconciler API 写入部分失败，保留诊断并让 Job 失败；重新运行时重新读取当前状态、重算差异，不以 || true 吞错。
- Cache 暂时关闭不影响业务正确性；回滚时也不需要恢复 Cache。
- 若 GitHub HTML 不支持 Activity summary 的预期交互，回退为独立 details 折叠块，不丢失完整 Activity 原值。

### 12.8 仍未证实/必须在实施中验证

- P12 原始附件首次下载或解析失败的精确阶段；当前代码只证明失败被吞并降级。
- #405/#465 原始附件在当前 GitHub 环境下是否仍可重复下载；历史样本需要在测试仓库重放。
- P03 引用块/代码块的最终排除规则；需与 Issue 模板真实写法及维护者预期核对。
- GitHub 评论中 details/summary 的跨客户端渲染；真实评论验收不能由 Markdown 单元测试代替。
- 单个 PR/Issue 的实际 Job Output 大小与评论最大长度；达到限制时必须使用短期 artifact 或安全文件传递。
- 新 Reconciler 的 API 调用量、运行时长和速率限制；以测试仓库集成运行数据校准估算。

### 12.9 实施批准门槛

本 Plan 完成书面交付不等于授权实现。用户审阅并明确批准后，才进入实现阶段；实现开始前必须先将本 Plan 全文写入 Claude Code 官方 Plan 机制/文件，再按 A→E 批次执行。当前 PR 继续保持 Draft，业务 Workflow/Python 文件保持不变。

### 12.10 官方行为依据

- GitHub Actions 字符串比较规则：https://docs.github.com/en/actions/reference/workflows-and-actions/expressions
- GitHub Actions concurrency 与 queue: max 上限/规则：https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency
- GitHub Issue webhook 状态与过期 payload 应重新读取当前 Issue：https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/issue-status-webhooks-and-workflows


## 13. 可逐项执行的实施 Checklist

> 本节是实施时实际逐项勾选的任务清单，不是概述。所有项目当前保持未勾选；只有完成对应代码、测试和证据记录后才能勾选。每项任务必须在实施 PR/commit 中能定位到变更或验证结果。阶段依赖为 0 → 1/2 → 3 → 4 → 5 → 6。

### 阶段 0 — 行为契约与测试样本冻结

- [x] 0.1 检查现有测试资产，记录可复用的 scripts/python/tests/test_extractor.py（unittest）；未发现同路径 parser 专项测试，未声称穷尽整个仓库。
- [x] 0.2 建立 tests/fixtures/issues/，登记 P01–P12 脱敏最小输入；不可取得的生产 payload/ZIP 标记 unavailable。
- [x] 0.3 建立 P01–P12 证据追踪表，记录 Issue/Run、代码证据、现象、根因状态和预期行为。
- [x] 0.4 固化 opened/edited/closed-edited/作者评论/非作者评论/重复事件矩阵。
- [x] 0.5 固化当前评论恢复边界；历史评论不参与输入，非作者评论 no-op，不转换评论区快照。
- [x] 0.6 固化正文边界：opened/edited 只分析当前正文；评论恢复后后续正文编辑仍独立校验正文。
- [x] 0.7 固化 Workflow 标签与评论 marker 所有权；!bot 为用户/维护者管理，自动化只读。
- [ ] 0.8 P03 完整 Markdown 场景：已有 #260 引用块生产文本；代码块、图片、多链接混合仍为合成输入，待维护者评审。
- [ ] 0.9 P04/P09/P12 原始 JSON/ZIP：#268 有 legacy Bot 输出观察；#405/#465 原始 ZIP 本次无法重新下载。
- [x] 0.10 固化 Activity 短名/完整类名/null 输入；HTML 特殊字符目前仅合成，真实渲染留待隔离验收。
- [x] 0.11 未复现根因均标记 observed/unverified；不将 #395 认定为并发竞态，不将 setup-uv 缓存日志认定为快照缓存失败。
- [x] 0.12 对不可取得的原始数据明确标记 unavailable，不伪造生产原件。

**阶段验收：** 当前阶段部分完成。行为边界和证据索引已交付；P03 完整 Markdown 样本与 P04/P09/P12 原始附件仍未取得，不满足 Phase 0 完整 Exit Criteria。

### 阶段 1 — 事件适配与输入边界

- [ ] 1.1 重构 `.github/workflows/issue_content_check.yml` 的 `on` 与 job 条件，明确允许的 event/action 组合。
- [ ] 1.2 新增/整理 EventContext 模型，统一解析 event name、action、Issue number、actor、Issue author、comment ID。
- [ ] 1.3 从 GitHub API 读取 CurrentIssueState（state/body/labels/author/updated_at），不把 webhook payload 当作副作用执行时的最终事实。
- [ ] 1.4 在 Reconciler 执行任何写操作前再次读取 Issue，若已关闭、Issue 内容已变化或 fingerprint 不匹配，则拒绝使用过期分析结果。
- [ ] 1.5 将 `issue_comment.created` 限定为 Issue 作者本人当前评论；非作者评论直接 no-op。
- [ ] 1.6 评论事件只传递当前 comment ID/body；移除历史评论正文、历史评论 ID 和旧 Bot 评论作为分析输入的接口。
- [ ] 1.7 删除 Workflow 中查找旧 Bot 评论、读取历史评论、查询旧评论 Node ID、GraphQL minimize/hide 旧评论的步骤。
- [ ] 1.8 删除 Python 中 `history_content`、`history_source`、`_merge_links()` 及其调用方；同步移除 `HISTORY_*` 环境变量。
- [ ] 1.9 删除未消费的 `pre-check/needs_analysis` 输出与固定为 false 的 `SKIP_ANALYSIS`，或以独立需求和测试证明必须保留后再接线。
- [ ] 1.10 对 null body、null comment、缺失 labels、缺失 author、错误 JSON 类型和 null activityId 做显式校验并返回结构化结果。
- [ ] 1.11 对 workflow 权限按 Job 拆分：分析步骤只读；只有执行 GitHub 写操作的 Job 获得 `issues: write`。
- [ ] 1.12 对用户可控输入不使用 shell 字符串拼接；所有 CLI 参数使用安全参数传递或结构化文件输入。

**阶段验收：** 事件矩阵测试通过；评论历史路径完全移除；过期 payload 不可能直接触发写操作；空值不会导致未处理异常。

### 阶段 2 — 链接提取、附件与快照解析

- [ ] 2.1 重构 `scripts/python/core/extractor.py`，让每个 LinkInfo 保留来源、原始 URL、规范化 URL、Markdown display text 和文本位置。
- [ ] 2.2 为 Markdown 引用块、代码块、普通段落、图片、GitHub attachment、commit 引用内容分别实现提取规则。
- [ ] 2.3 明确 P03 的引用链接排除策略；在样本测试通过前，不扩大或缩小链接识别范围。
- [ ] 2.4 在附件处理链中分开记录 URL 类型识别、HTTP 下载、响应状态、ZIP 打开、ZIP 成员筛选、JSON 解码、结构校验、SnapshotInfo 构建。
- [ ] 2.5 修改 `scripts/python/core/snapshot_parser.py`，将异常吞成 `None` 的路径改为带阶段与错误类别的结构化 ParseResult。
- [ ] 2.6 对 ZIP 设置成员数量、单文件大小、总解压大小和路径安全检查，拒绝路径穿越/异常压缩包；不把普通图片 ZIP 判成快照。
- [ ] 2.7 定义快照 JSON 候选选择规则；优先级、多个 JSON 冲突、无 JSON、损坏 JSON 均有确定结果。
- [ ] 2.8 保留 P04 legacy 兼容路径；用 #268 样本验证旧格式能被识别并显示 legacy 警告。
- [ ] 2.9 修复 Activity ID 为 null/缺失时的解析与格式化；不得丢失可用的 package/activity 原始值。
- [ ] 2.10 将 Activity 简写逻辑限制在 formatter；完整类名始终保留在模型中。
- [ ] 2.11 按用户确认的单行 summary 结构输出 Activity；HTML 特殊字符必须转义。
- [ ] 2.12 在 #405 样本上验证结果为 invalid_attachment，而不是普通 GKD 快照链接。
- [ ] 2.13 在 #465 样本上验证每个阶段诊断；若仍失败，输出具体失败阶段，不再静默回退为普通 GKD 链接。
- [ ] 2.14 对下载超时、403、404、5xx、无效 ZIP、缺 JSON、JSON 解码失败、字段缺失分别建立测试。

**阶段验收：** #268/#405/#465 样本回归通过；解析失败有明确错误类别；null Activity 不崩溃；完整 Activity 值保留。

### 阶段 3 — 网络结果、Reducer 与状态协调

- [ ] 3.1 重构 `scripts/python/api/base.py` 的网络结果模型，逐链接保存 ok/404/uncertain/skipped、HTTP 状态和错误类别。
- [ ] 3.2 在 `scripts/python/core/checker.py` 中统一网络错误分类与重试属性；不能将超时/403/5xx 混为 404。
- [ ] 3.3 修正 `IssueChecker.analyze()` 的 recovery 条件：存在 good link 不足以恢复；仍有阻断性 404/uncertain 时不得清除警告或 reopen。
- [ ] 3.4 新增 `scripts/python/core/state_reducer.py`，实现 CurrentIssueState + AnalysisResult → DesiredIssueState 的纯函数。
- [ ] 3.5 为 reducer 定义显式状态：no-op、warning、close、recovery、partial、failed；每个状态列出触发条件和禁止副作用。
- [ ] 3.6 将标签增删规则集中到 reducer 输出；只管理本 Workflow 明确拥有的标签。
- [ ] 3.7 为警告评论定义稳定 marker 与唯一键；同一 marker 只能 upsert 一条，不依赖 first comment 查询。
- [ ] 3.8 新增 Reconciler（建议 `scripts/python/api/reconciler.py`），集中执行标签差异、评论 upsert、Issue 状态变更。
- [ ] 3.9 为 Reconciler 写操作定义固定顺序与部分失败行为；任何 API 写失败必须保留诊断并使 Job 失败。
- [ ] 3.10 Reconciler 执行后重新读取 Issue/labels/comments，核对实际状态是否等于 DesiredIssueState。
- [ ] 3.11 对同一 DesiredIssueState 连续执行两次，验证第二次执行不重复创建评论、不重复修改标签、不重复切换 Issue 状态。
- [ ] 3.12 明确恢复时删除哪些 marker/标签；不得删除非本 Workflow 管理的评论或用户标签。

**阶段验收：** 混合 good+404、good+uncertain 不会错误恢复；reducer 纯函数测试通过；Reconciler 重复执行幂等且有最终状态验证。

### 阶段 4 — Workflow 拓扑、并发与缓存

- [ ] 4.1 将 Workflow 调整为 Analyze（只读分析）与 Reconcile（写入协调）两个明确 Job；如阶段实测证明单 Job 更安全/简单，可记录证据后调整，但权限边界不得扩大。
- [ ] 4.2 Analyze Job 输出带 schema version 的结构化 AnalysisResult；校验输出缺失、格式错误和超限。
- [ ] 4.3 若 Job Output 体积不足，使用短期 Artifact 传递；校验 Artifact 来源、run ID、Issue number 与 fingerprint。
- [ ] 4.4 Reconcile Job 在写入前重新读取当前 Issue，并核对实时 state 与 fingerprint。
- [ ] 4.5 按 Issue number 配置 concurrency group；使用 `queue: max` 时明确 100 pending 上限和队列满时的失败/重试处理。
- [ ] 4.6 不将 concurrency 当作事务锁；旧事件即使排队执行，也必须通过 fingerprint/state 检查。
- [ ] 4.7 默认移除快照 Cache restore/save，验证完全无缓存时业务正确。
- [ ] 4.8 若基准测试证明 Cache 有必要，再实现快照身份 + schema version 的不可变 cache key；不得使用过宽 restore prefix 读入其他快照。
- [ ] 4.9 将 `actions: write` 从 Workflow 顶层移除；只在确实保存 Cache 的独立 Job 授予必要权限（若该阶段仍保留 Cache）。
- [ ] 4.10 对分析 Job、协调 Job 的 `contents/issues/actions` permissions 做逐项审查并记录理由。
- [ ] 4.11 删除以 Job skipped/result 状态推导业务恢复状态的分支；业务状态全部由 DesiredIssueState 决定。

**阶段验收：** 并发事件最终状态收敛到最新 Issue；无缓存路径通过全套测试；分析 Job 无写权限；Job 输出安全且可验证。

### 阶段 5 — 自动化测试与 CI 门禁

- [ ] 5.1 为 P01–P12 建立测试追踪 ID，并确保每个已确认问题至少有一个自动化回归测试。
- [ ] 5.2 为 extractor 建立 Markdown/链接边界单元测试。
- [ ] 5.3 为 snapshot parser 建立 legacy/current/null/invalid ZIP/invalid JSON 测试。
- [ ] 5.4 为 network checker 建立 good/404/uncertain 混合状态测试。
- [ ] 5.5 为 reducer 建立状态转换表驱动测试，覆盖所有允许/禁止的副作用组合。
- [ ] 5.6 为 Reconciler 建立 API mock 测试，覆盖重复执行、部分写入失败、状态在分析后变化。
- [ ] 5.7 为 Workflow 建立 YAML/actionlint 检查，并验证事件过滤、concurrency、permissions 和 Job needs。
- [ ] 5.8 新增 `.github/workflows/python_ci.yml`，在相关 Python/YAML 文件变更时运行 Ruff、unittest、actionlint。
- [ ] 5.9 确保 Python CI 不依赖 `origin/main..HEAD` 才决定是否运行测试；PR checkout 缺少历史时也必须执行。
- [ ] 5.10 确保任一测试失败都会使必需 CI 检查失败；不得使用 `continue-on-error` 或吞错让失败变绿。
- [ ] 5.11 在测试仓库/测试 Issue 执行集成测试，验证评论 marker、标签和 Issue 状态真实行为。
- [ ] 5.12 用真实 GitHub Issue/PR 评论验证 Activity `<details><summary>` 渲染；若不兼容，执行既定回退方案。
- [ ] 5.13 保存每次关键测试的命令、结果、CI run URL 和失败修复记录。

**阶段验收：** Python、Workflow 和回归样本检查成为真实 CI 门禁；所有必需检查成功；真实 GitHub 渲染/副作用已验证。

### 阶段 6 — 文档、上线切换与交付

- [ ] 6.1 更新 `.claude/skills/gkd-issue-ci/SKILL.md`，删除历史评论合并和旧 Job 拓扑说明。
- [ ] 6.2 更新 `scripts/python/README.md`、`reference.md`、测试说明和 Workflow 注释。
- [ ] 6.3 更新 PR 描述中的阶段 checklist，逐项标记已完成任务并链接对应 commit/CI run。
- [ ] 6.4 检查新旧 Workflow 是否可能同时对同一 Issue 写入；确保切换窗口只有一条有效写入路径。
- [ ] 6.5 在测试仓库完成端到端验证后，再将新 Workflow 切换到目标分支。
- [ ] 6.6 按批次提交并保留可独立 revert 的 commit；记录每批次回滚命令/commit。
- [ ] 6.7 验证回滚后旧 Workflow 可恢复运行，且不会与新 Reconciler 双写。
- [ ] 6.8 汇总 P01–P12 处理状态：fixed / behavior-by-design / not-reproduced / deferred，并附证据链接。
- [ ] 6.9 完成代码审阅、CI 全绿和人工验收后，才将 PR 从 Draft 转为 Ready for review。
- [ ] 6.10 未经明确批准，不合并 PR、不修改上游仓库、不在生产 Issue 上做破坏性测试。

**阶段验收：** 文档/代码/Workflow 一致；每个 checklist 项可追踪到代码或验证证据；回滚路径验证；人工审阅通过。

### 全局完成定义（Definition of Done）

- [ ] DOD-1：P01–P12 每项均有最终处理状态和证据链接。
- [ ] DOD-2：评论历史合并/转换/隐藏代码路径已完全删除。
- [ ] DOD-3：所有副作用由单一、可重入 Reconciler 执行。
- [ ] DOD-4：分析使用实时 Issue 状态，过期 fingerprint 不得写入。
- [ ] DOD-5：混合网络失败不会触发错误 recovery。
- [ ] DOD-6：解析失败不会被伪装成普通 GKD 链接。
- [ ] DOD-7：Python unittest、Ruff、Workflow YAML/actionlint 已纳入真实 CI。
- [ ] DOD-8：权限最小化、并发策略、缓存降级和回滚均有验证证据。
- [ ] DOD-9：真实 GitHub 评论中的 Activity 展示和 Reconciler 副作用已验证。
- [ ] DOD-10：所有必要 CI 成功，PR 完成审阅；用户明确批准后方可合并。
