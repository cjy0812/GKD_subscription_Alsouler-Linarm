# Phase 2 — 链接提取、附件与快照解析

> 状态：Plan only；未实施。
> 前置：阶段 0 样本冻结；阶段 1 的输入来源边界可并行完成。
> 后续依赖：阶段 3、5。

## 1. Objective

让链接提取和快照解析保留来源信息、失败阶段与错误类别。避免将下载/解压/JSON 解析失败伪装成普通 GKD 链接，并保证 legacy 快照兼容和 Activity 原始值不丢失。

## 2. Scope

主要文件：
- `scripts/python/core/extractor.py`
- `scripts/python/core/snapshot_parser.py`
- `scripts/python/formatter.py`
- `scripts/python/utils/models.py`
- 对应测试与 fixtures。

不改变未经证据支持的快照业务接受规则；不在本阶段重写网络状态 Reducer。

## 3. Tasks

- [ ] 2.1 盘点现有 URL 提取入口、Markdown 解析依赖、LinkInfo/SnapshotInfo 模型和所有调用方。
- [ ] 2.2 设计 LinkInfo，使其保留 raw URL、normalized URL、来源类型、Markdown display text 和文本位置；兼容现有调用方或一次性迁移。
- [ ] 2.3 分别定义普通段落、Markdown 引用块、代码块、图片、GitHub attachment、commit 引用内容的提取策略。
- [ ] 2.4 使用 P03 样本确认引用内容链接排除边界；未确认的 Markdown 情况标记为待定，不擅自扩展规则。
- [ ] 2.5 将附件处理拆分为 URL 分类、HTTP 下载、状态码检查、ZIP 打开、成员筛选、JSON 候选选择、JSON 解码、结构校验、SnapshotInfo 构建。
- [ ] 2.6 新增 ParseResult/等价结构，包含成功值或明确错误阶段、错误类别、可安全展示的诊断；禁止用 None 同时表达所有失败原因。
- [ ] 2.7 定义 ZIP 限制：成员数量、单文件大小、总解压大小、压缩比/异常体积和路径穿越检查；阈值依据现有样本和运行环境确定并记录。
- [ ] 2.8 定义 JSON 候选选择规则：snapshot.json 优先级、时间戳命名 JSON、多个候选冲突、无 JSON、损坏 JSON。
- [ ] 2.9 保留 P04 legacy 兼容；缺少 appInfo 等字段时按已确认行为标记 legacy，不直接判定为无效。
- [ ] 2.10 修复 activityId 显式 null、字段缺失和非字符串类型的处理；保留可用 package/activity 原始值。
- [ ] 2.11 将短 Activity 名称计算限制在 formatter；数据模型始终保存完整限定类名。
- [ ] 2.12 实现单行 Activity summary 展示；完整类名在 details 中展开；对 HTML 特殊字符进行转义。
- [ ] 2.13 使用 #405 样本验证只有图片、没有 JSON 的 ZIP 返回 invalid_attachment，不得回退成普通 GKD 快照链接。
- [ ] 2.14 使用 #465 原始 ZIP 验证下载到 formatter 的全链路阶段诊断；具体失败点未证实前不预设根因。
- [ ] 2.15 对 timeout、403、404、5xx、无效 ZIP、ZIP 无 JSON、JSON 解码失败、结构字段缺失分别建立测试。

## 4. Technical Design

### 4.1 ParseResult

建议区分：
- success；
- invalid_attachment（附件本身不是可识别快照）；
- download_failed；
- http_error；
- invalid_archive；
- no_snapshot_json；
- invalid_json；
- schema_invalid；
- internal_error。

具体枚举需结合当前异常模型，避免重复定义相同语义。对外诊断不得输出 token、签名 URL 或完整敏感响应体。

### 4.2 JSON 候选规则

选择规则必须确定且可测试。若 ZIP 内存在多个有效 JSON，不得依赖目录遍历顺序；必须定义优先级或返回 ambiguous_snapshot。

### 4.3 Activity

模型保存完整值；formatter 只负责展示简写和折叠全文。null/空值应显示明确的缺失状态，不导致格式化崩溃。

## 5. Verification

- [ ] extractor 对所有来源类型有正反例测试。
- [ ] P03 引用链接不会被错误当作当前输入。
- [ ] #268 legacy JSON 可解析并显示 legacy 标记。
- [ ] #405 ZIP 返回 invalid_attachment。
- [ ] #465 全链路输出明确诊断阶段。
- [ ] null/missing/non-string activityId 不产生 TypeError。
- [ ] 完整 Activity 类名在模型中保留。
- [ ] HTML 特殊字符转义后 GitHub Markdown 不发生注入/结构破坏。
- [ ] ZIP 路径穿越和超限样本被拒绝。
- [ ] 网络/解析异常不会静默转换成普通 GKD 链接。

## 6. Risks and Mitigations

- Markdown 解析规则可能误伤合法链接：先按 P03 样本定义范围，新增边界测试，不做无依据的全局过滤。
- ZIP 阈值可能拒绝历史有效附件：以真实样本统计并记录阈值理由。
- 多 JSON ZIP 选择存在歧义：无法可靠选择时显式失败，不随机取第一个。
- GitHub 对 details 的渲染存在客户端差异：阶段 5 做真实评论验证并准备回退样式。

## 7. Exit Criteria

Extractor 和 Parser 的输出模型稳定；P03/P04/P09/P12 回归样本通过；失败可诊断；Activity 完整值保留。

## 8. Handoff

向阶段 3 提供明确的链接来源、快照解析结果和错误类别。
向阶段 5 提供 extractor/parser 测试矩阵。
