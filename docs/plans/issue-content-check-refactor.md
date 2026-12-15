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
| P01 | 已关闭 Issue 编辑标题仍触发快照解析 | [#262](https://github.com/Lin-arm/GKD_subscription/issues/262) 第 1 项已勾选；当前 workflow 仅在 Job 条件中按事件和 payload state 过滤 | 明确事件活动类型与状态过滤；在执行副作用前再次读取当前 Issue 状态，避免陈旧 payload 决策 | 现象有记录；是否已彻底修复需回归验证 |
| P02 | 空安全事件崩溃，例如 activity id 为 null | [#274 Actions 记录](https://github.com/Lin-arm/GKD_subscription/actions/runs/30454964267)；#262 第 2 项；Lin-arm 确认 activityId 在应用启动、系统应用和高负载等情况下可能为 null | 将 null 视为可能出现的元数据缺失状态；在格式化前做空值保护，提供明确提示，不得让整个分析 Job 崩溃 | **崩溃路径已由当前代码确认**：`_parse_snapshot()` 用 `data.get("activityId", "")`，JSON 显式 null 会保留为 `None`；`short_activity_name()` 随后执行 `"." in activity_id` 会触发 `TypeError`。生产日志是否正好走到该栈仍待核对 |
| P03 | issues-commit body 中引用的快照链接被误解析 | [#260 评论](https://github.com/Lin-arm/GKD_subscription/issues/260#issuecomment-5060273502)；#262 第 3 项。维护者明确表示：引用内容中的快照链接不应作为本次 Issue 输入 | 链接提取增加 Markdown 上下文/边界规则，排除引用块、代码块和说明文本中的非目标链接；用反例测试固定边界 | 误提取现象与预期边界有记录；具体解析规则仍需通过样本测试确定 |
| P04 | 旧版快照判定问题 | [#268 评论](https://github.com/Lin-arm/GKD_subscription/issues/268#issuecomment-5080449315)；#262 第 4 项 | 将“链接类型识别”和“快照版本/内容识别”拆开；明确旧版判定依据并建立版本样本测试 | 具体错误类型和判定规则待核验 |
| P05 | 快照缓存功能不可靠 | #262 第 5 项；当前 workflow 使用固定 key `snapshots-${issue.number}`，并设置 `restore-keys: snapshots-`；save-cache Job 另有 `continue-on-error: true`。注意：[#465 运行日志](https://github.com/Lin-arm/GKD_subscription/actions/runs/42582510538)中的 `cache write denied` 来自 setup-uv 的**依赖缓存**，不是快照缓存；该次 `snapshots-465` 未命中，快照缓存保存 Job 因没有 `snapshots.json` 而跳过 | 缓存仅作可丢弃性能层；若保留，使用快照身份和 schema version 生成不可变 key；缓存失败不得影响业务结果 | 固定 Issue key 与 GitHub Cache 不可变语义构成结构性更新风险；#465 日志不构成“快照缓存写入权限失败”的证据。参考 [GitHub 缓存文档](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching#cache-hits-and-misses) |
| P06 | Issue 创建后短时间内再次编辑，触发重复 CI 和重复 Bot 评论 | [#262 第 6 项](https://github.com/Lin-arm/GKD_subscription/issues/262)；[#273 时间线](https://github.com/Lin-arm/GKD_subscription/issues/273)：Issue 在 15:15:53 与 15:16:18 各触发一次 `issues` Workflow（运行 [#30372498246](https://github.com/Lin-arm/GKD_subscription/actions/runs/30372498246)、[#30372532838](https://github.com/Lin-arm/GKD_subscription/actions/runs/30372532838)）；随后在 15:16:21、15:16:36 产生两条内容相同的 Bot 评论 | 增加按 Issue 编号的并发协调；执行副作用前重新读取最新状态并做幂等差异更新；明确 pending run 的队列策略 | **重复运行与重复评论已由时间线/运行记录确认**；当前 workflow 没有 concurrency 配置。GitHub 默认允许并发运行；并发组默认只保留一个 pending，后来的 pending 会替换之前的 pending，不能把它当 FIFO 队列 |
| P07 | 多次评论补充快照后，Bot 汇总丢失先前评论中的快照 | [#353](https://github.com/Lin-arm/GKD_subscription/issues/353) 时间线：较早的 Bot 汇总包含 `ActivitySearch`，后续汇总加入 `PlayDetailActvity` 却遗漏 `ActivitySearch`。当前 `find-comment@v4` 未设置 `direction`，其默认值为 `first`、`nth=0`，会返回第一条匹配评论；Workflow 随后把该评论作为历史来源。隐藏旧评论的 GraphQL 查询也使用 `comments(first: 100)` 后 `head -1` | 按已确定边界删除历史评论合并、评论区转换和旧 Bot 评论查找/隐藏；正文事件只分析正文，评论事件只处理当前评论恢复 | **历史来源选取过旧评论的结构性原因已确认**；具体输出丢失由 #353 时间线佐证。参考 [find-comment v4 action.yml](https://github.com/peter-evans/find-comment/blob/v4/action.yml) |
| P08 | 评论补充快照后，后续正文编辑再次触发缺失快照 | [#395](https://github.com/Lin-arm/GKD_subscription/issues/395) 对应运行依次为：issues [#37961646450](https://github.com/Lin-arm/GKD_subscription/actions/runs/37961646450)（16:47）、issue_comment [#37966225036](https://github.com/Lin-arm/GKD_subscription/actions/runs/37966225036)（17:26）、issues [#37967823979](https://github.com/Lin-arm/GKD_subscription/actions/runs/37967823979)（17:39）。评论运行恢复并重新打开 Issue；之后正文编辑运行仍只看到不含快照的正文，因而再次添加缺失标签并关闭 | 按已确认边界，评论事件只恢复当前评论所补充的快照；后续正文编辑只检查正文。将此作为明确的行为边界和回归测试，不把该样本误判为并发竞态 | **这组运行时间不重叠**，不能证明并发覆盖；它证明的是评论输入与正文输入的来源不同，以及正文不含快照时再次编辑会重新判缺失 |
| P09 | 用户上传的文件并非快照，却被当作可转换链接 | [#405](https://github.com/Lin-arm/GKD_subscription/issues/405) 附件 ZIP 实际只包含 `Screenshot_2026-10-19-13-54-15-663_li.songe.gkd.jpg`，没有 JSON 快照文件；Bot 仍把它作为普通 GKD 链接展示 | 将“附件 URL 存在”“附件可下载”“附件是有效快照”分开判断；ZIP 内必须存在并通过结构校验的快照 JSON，否则返回附件无效提示 | **无效附件样本已实际检查**；当前提取器按 GitHub attachment URL 分类，解析失败后仍可能进入通用链接展示分支 |
| P10 | Activity 名称截断过多 | #262 评论补充 [#422](https://github.com/Lin-arm/GKD_subscription/issues/422)，记录 `com.fanli.android.basicarc.ui.activity.SplashActivity` 被截断为 `SplashActivity`；当前 `short_activity_name()` 会取最后一个点号后的片段 | **默认显示简写**（如 `SplashActivity`），同时在该 Activity 名称旁提供默认折叠的 HTML `<details><summary>`，展开后显示完整类名。Tooltip（`title` 属性）仅作为可选增强，不作为唯一信息载体 | 展示决策已由用户确认；GitHub 官方文档确认 `<details>` 可用于 Issue/PR 评论等 Markdown 内容并默认折叠；Tooltip 在不同客户端的悬停体验不作为兼容性保证 |
| P11 | 评论补充快照后，编辑正文又重新触发“缺失快照” | #262 评论补充 [#445](https://github.com/Lin-arm/GKD_subscription/issues/445)。当前 `_merge_links()` 在评论事件中合并旧 Bot 评论与当前评论；正文编辑时只提取正文。2026-12-05 用户提出删除评论区链接识别/转换，维护者同意，理由是新旧评论快照混杂、难以辨认链接归属 | 按已确认产品边界：评论只负责当前评论恢复；正文编辑只分析正文，不读取历史评论。明确告知用户正文编辑后不继承评论里的快照 | 现象与当前实现行为已确认；删除历史评论支持是用户与维护者明确同意的范围收缩 |
| P12 | 有效快照未加载出具体信息 | [#465](https://github.com/Lin-arm/GKD_subscription/issues/465) 附件 ZIP 实际包含 `1794210767033.json` 和 `.webp`；JSON 含 `id`、`appId`、`activityId`、`appInfo`、`gkdAppInfo`、`device`、`nodes`。对应 [Actions 运行 #42582510538](https://github.com/Lin-arm/GKD_subscription/actions/runs/42582510538) 成功结束，但 Bot 只显示通用 GKD 链接 | 区分下载、ZIP 解包、JSON 识别、结构校验、元数据格式化各阶段；下载/解析失败必须保留错误类别，不能静默降级成“已加载” | 附件内容具备当前解析器所需的 JSON 文件名与主要字段；失败更可能发生在 CI 下载 GET 或解析调用链，但**根因尚未证实**，需增加阶段日志并用原始附件复测 |

### 3.1 生产样本与 Actions 运行证据复核

本节将原始 Issue 现象与真实 Workflow 运行记录分开，防止把时间相关性直接当成根因：

1. **#273 重复运行：** 两次 `issues` 运行分别在 15:15:53、15:16:18 启动，之后出现两条相同 Bot 评论。Issue 时间线记录了中间的标题重命名事件；这与 `issues.opened` 后紧接 `issues.edited` 的触发序列一致。当前 Workflow 没有 `concurrency` 配置，因此两次运行可并行执行。GitHub 文档说明默认允许并发；配置 concurrency 后默认也只保留一个 pending，后续 pending 会替换先前 pending。若需要保留排队事件，应显式评估 `queue: max`，但仍必须依赖每次执行时读取最新 Issue 状态来收敛，不能把它当作事务锁。参考 [GitHub concurrency 文档](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency)。

2. **#353 历史评论选取：** `peter-evans/find-comment@v4` 的默认 `direction` 是 `first`，默认 `nth` 是 `0`；当前 Workflow 没有覆盖这两个参数。它不是“自动取最新 Bot 评论”。因此后续评论事件可能拿到早期 Bot 汇总作为历史输入。另一个 GraphQL 查询也只取 `comments(first: 100)` 后用 `head -1` 选择第一条匹配评论。此历史评论路径已按产品决定整体删除，不需要再修补为复杂的历史合并器。

3. **#395 不应作为并发证据：** 三次对应运行按时间先后完成，没有观察到运行重叠。评论事件恢复 Issue 后，后续正文编辑仍按正文自身内容判断；如果正文不含快照，再次添加缺失标签并关闭是当前边界下的预期行为。该样本应测试“评论恢复”和“正文重新校验”的语义，而不是据此声称发生了并发覆盖。

4. **#405 与 #465 是不同类型的解析失败：** #405 附件只是 JPEG 截图 ZIP，不是快照；#465 附件则包含结构完整的 JSON 快照。两者都只输出通用 GKD 链接，说明当前用户可见结果没有区分“无效附件”和“有效附件下载/解析失败”。

5. **缓存日志必须分清对象：** #465 运行中的 `snapshots-465` 是快照缓存 miss，保存 Job 因没有缓存文件而跳过；日志中 `cache write denied` 出现在 setup-uv 的 Post 步骤，属于 Python 依赖缓存。不得把它记录为快照缓存写权限失败。固定快照缓存 key 的不可变更新风险仍然存在，但需要独立验证。

6. **#262 的评论功能收缩已有明确共识：** 2026-12-05 用户提出删除后续评论链接识别/转换，维护者回复同意。实施时应直接删除旧历史评论状态路径，而不是尝试修补旧 Bot 评论的排序、去重和隐藏逻辑。

### 3.2 Activity 名称展示约定（P10）

用户已确认采用“简写优先、完整值可展开”的展示方式：

- 主视图只显示类名末尾部分，例如 `SplashActivity`，避免长包名挤占 Bot 评论。
- 完整 Activity 类名必须保留在分析数据中，不得在解析阶段丢弃包名。
- 在简写旁输出默认折叠的 GitHub Markdown HTML：

```html
<details>
<summary>查看完整 Activity</summary>

`com.fanli.android.basicarc.ui.activity.SplashActivity`

</details>
```

- GitHub 官方文档明确支持 `<details>` / `<summary>` 折叠内容，默认不带 `open` 属性即折叠；评论读者可主动展开。参考 [GitHub：Organizing information with collapsed sections](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-collapsed-sections)。
- `title` 属性可作为额外 Tooltip 提示尝试，但不能替代折叠内容：触屏设备没有稳定的悬停交互，且不同 GitHub 客户端的 Tooltip 呈现不应作为核心可用性保证。
- 测试需验证：短类名、完整限定类名、Activity 缺失/null、折叠默认状态、展开后完整字符串未截断/转义损坏。
### 3.2 当前代码可直接确认的结构性风险

以下不是根因推断，而是当前上游代码/配置中可直接观察到的事实：

1. `issue_content_check.yml` 的 `issue_comment.created` 路径会查找旧 Bot 转换评论、读取历史链接，并在转换 Job 中查询 GraphQL Node ID、隐藏旧评论。这与本计划确定的评论功能边界不符。
2. Workflow 定义了 `pre-check` 并输出 `needs_analysis`，但后续分析步骤使用的 `SKIP_ANALYSIS` 被固定表达式设置为 false；当前文件中未见将 `pre-check.outputs.needs_analysis` 接入分析条件的引用。应删除死逻辑或完成真实接线，不能保留误导性预检查。
3. 当前缓存使用固定 Issue 级 key，且保存 Job `continue-on-error: true`。GitHub Actions Cache 的既有 key 内容不可修改，固定 Issue key 无法可靠保存后续更新；但 #465 日志中的 `cache write denied` 属于 setup-uv 依赖缓存，不是快照缓存。
4. `IssueChecker.analyze()` 同时接收正文、当前评论、历史评论内容和历史来源，并通过 `_merge_links()` 混合输入；`find-comment@v4` 当前又使用默认 `direction=first`、`nth=0`，因此旧 Bot 评论可能成为过期的隐式状态来源。
5. 当前 `NetworkCheckResult` 汇总了成功、404 与 uncertain 链接，但上层 `IssueChecker._get_network_status()` 在存在任意成功链接时优先返回 `ok`，可能掩盖同批次其他失败链接。是否已导致具体生产误判，需用混合结果测试验证。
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
