# Phase 5 — 自动化测试与 CI 门禁

> 状态：Plan only；测试设计应从阶段 0 起贯穿实施。
> 前置：阶段 0 fixtures；阶段 1–4 对应接口和代码。
> 后续依赖：阶段 6。

## 1. Objective

把回归验证从开发者手工操作变成仓库可重复执行的 CI 门禁。任何测试失败、静态检查失败或 Workflow 结构错误都必须使对应检查失败。

## 2. Scope

计划涉及：
- 现有 Python tests 目录；
- `.github/workflows/python_ci.yml`（新增）；
- 现有 `.github/workflows/issue_content_check.yml`；
- Ruff/unittest/actionlint 配置；
- P01–P12 fixtures 与测试追踪表。

不以 CI 绿灯代替真实 GitHub 集成验证；不对生产 Issue 做破坏性测试。

## 3. Tasks

- [ ] 5.1 盘点现有测试、依赖安装方式、Ruff 配置、Python 版本和 Workflow 检查工具。
- [ ] 5.2 为 P01–P12 建立测试追踪 ID；每个已确认问题至少关联一个自动化回归测试，未复现问题注明测试限制。
- [ ] 5.3 为 EventContext/CurrentIssueState 建立事件矩阵和空值测试。
- [ ] 5.4 为 extractor 建立 Markdown 普通段落、引用块、代码块、图片、附件、commit 引用和多链接测试。
- [ ] 5.5 为 snapshot parser 建立 current/legacy/null/invalid ZIP/no JSON/multiple JSON/invalid JSON/schema invalid 测试。
- [ ] 5.6 为 Network Checker 建立 ok/404/uncertain/skipped 及混合结果测试。
- [ ] 5.7 为 State Reducer 建立表驱动状态转换测试，覆盖所有允许/禁止副作用。
- [ ] 5.8 为 Reconciler 建立 API mock 测试：幂等重复执行、部分写入失败、分析后 Issue 变化、非本 Workflow 标签保护。
- [ ] 5.9 为 Workflow 建立 YAML/actionlint 检查，验证事件过滤、Job needs、concurrency、permissions 和 outputs。
- [ ] 5.10 新增 `.github/workflows/python_ci.yml`，在相关 Python/YAML 文件变化时运行 Ruff、unittest、actionlint。
- [ ] 5.11 CI 不得依赖 origin/main..HEAD 等可能因浅克隆/缺少历史而失败的差异判断来决定是否运行核心测试。
- [ ] 5.12 任一测试失败必须使 Job 失败；禁止用 continue-on-error、忽略退出码或吞异常伪装成功。
- [ ] 5.13 固定 CI Python 版本和依赖安装方式，保证本地与 CI 测试入口一致。
- [ ] 5.14 在隔离测试仓库/测试 Issue 验证真实评论 marker、标签差异和 Issue 状态变更。
- [ ] 5.15 用真实 GitHub Issue/PR 评论验证 Activity details/summary 的渲染；不兼容时执行既定回退。
- [ ] 5.16 记录测试命令、环境、结果、CI Run URL、失败原因和修复 Commit。
- [ ] 5.17 确认新 CI 检查已配置为 PR 必需检查前，先核对仓库 branch protection/ruleset 实际支持情况；不能仅新增 workflow 就声称它是 required check。

## 4. Technical Design

### 4.1 测试分层

- Unit：纯函数、模型、解析器、reducer。
- Component/API mock：Reconciler 与 GitHub API 交互。
- Workflow static：YAML/actionlint/权限/依赖关系。
- Integration：隔离测试仓库中的真实 GitHub 副作用和评论渲染。

### 4.2 CI 行为

PR checkout 不具备完整历史时仍必须运行核心测试。测试结果要可追溯到 commit SHA。对网络依赖测试使用 mock，避免不稳定外网成为单元测试前提。

## 5. Verification

- [ ] Ruff 通过。
- [ ] unittest 全量通过。
- [ ] actionlint 通过。
- [ ] Workflow YAML 与权限检查通过。
- [ ] 测试失败能稳定使 CI 失败。
- [ ] P01–P12 追踪表与测试 ID 对应。
- [ ] Reconciler 集成测试不触碰生产 Issue。
- [ ] Activity HTML 渲染有真实 GitHub 证据。
- [ ] Required check 状态经仓库设置实际核实。
- [ ] CI run URL、SHA 和测试摘要归档。

## 6. Risks and Mitigations

- 测试环境与生产配置不同：记录差异，测试仓库不应被当作完全等价生产环境。
- 外网测试波动：单元测试使用 mock，真实网络验证单独分类。
- CI 新增但未设为 required：明确区分“workflow 存在”和“branch protection 强制要求”。
- 测试覆盖率数字掩盖行为缺口：以 P01–P12 行为追踪和关键状态矩阵为主，不单独追求覆盖率百分比。

## 7. Exit Criteria

Python/Workflow 静态与自动化测试成为稳定 CI；关键回归和幂等测试通过；隔离环境真实副作用与 Activity 渲染验证完成。

## 8. Handoff

向阶段 6 提供全绿 CI 记录、集成验证证据、未解决缺陷列表和测试仓库清理状态。
