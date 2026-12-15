# Phase 6 — 文档、上线切换与回滚

> 状态：Plan only；未实施。
> 前置：阶段 1–5 完成并通过验收。
> 最终约束：未经用户明确批准，不合并 PR、不修改上游、不对生产 Issue 做破坏性测试。

## 1. Objective

确保代码、Workflow、Skill 和操作文档一致；在隔离环境完成端到端验证；以可独立回滚的提交批次切换，避免新旧 Workflow 双写或不可恢复的生产状态变化。

## 2. Scope

计划涉及：
- `.claude/skills/gkd-issue-ci/SKILL.md`
- `scripts/python/README.md`
- `scripts/python/reference.md`
- 测试说明与 Workflow 注释；
- PR #162 及其实施提交；
- 测试仓库的集成验证。

不包含未经批准的 PR 合并、上游仓库变更或生产破坏性测试。

## 3. Tasks

- [ ] 6.1 对照最终实现更新 Skill，删除历史评论合并、旧评论查找/隐藏和旧 Job 拓扑说明。
- [ ] 6.2 更新 Python README/reference，说明 EventContext、AnalysisResult、DesiredIssueState、Reducer、Reconciler 和错误诊断。
- [ ] 6.3 更新测试文档，记录本地测试命令、CI 检查、fixtures 维护方式和新增回归用例流程。
- [ ] 6.4 更新 Workflow 注释，解释事件边界、权限、concurrency、fingerprint 和 Cache 决策。
- [ ] 6.5 将 PR 阶段 checklist 与实际提交/测试证据关联；只有代码、测试和证据完成后才勾选。
- [ ] 6.6 盘点新旧 Workflow 的触发范围和写操作，确认切换窗口不会对同一 Issue 双写。
- [ ] 6.7 在隔离测试仓库执行端到端场景：opened、edited、作者评论恢复、非作者评论 no-op、重复事件、过期 fingerprint、部分 API 失败。
- [ ] 6.8 记录测试仓库与目标仓库配置差异，避免把测试仓库成功直接等同生产已验证。
- [ ] 6.9 将实现拆成可独立 revert 的提交批次；每个批次记录 commit SHA、影响范围和回滚命令。
- [ ] 6.10 制定切换步骤：启用新路径、确认旧路径停止写入、检查首批运行、发现异常时立即按记录回滚。
- [ ] 6.11 在隔离环境验证回滚：旧 Workflow 可恢复，新 Reconciler 不再同时写入。
- [ ] 6.12 汇总 P01–P12 最终状态：fixed / behavior-by-design / not-reproduced / deferred，并附证据。
- [ ] 6.13 汇总所有 DoD、CI Run、集成验证、已知限制和剩余风险。
- [ ] 6.14 完成代码审阅、CI 全绿和人工验收后，才申请将 PR 从 Draft 转为 Ready for Review。
- [ ] 6.15 未经用户明确批准，不合并 PR、不修改上游仓库、不在生产 Issue 上做破坏性测试。

## 4. Rollout Design

### 4.1 切换前检查

- 目标分支和 PR head SHA 正确；
- 必需 CI 全绿；
- 新旧 Workflow 触发范围已核对；
- 测试仓库 E2E 通过；
- 回滚 commit 已准备；
- 用户明确批准切换范围。

### 4.2 切换期间观察

至少观察：
- Workflow 触发数量；
- Analyze/Reconcile 成功率；
- fingerprint mismatch/no-op 数量；
- GitHub API 失败类别；
- 评论重复创建情况；
- 标签与 Issue 状态最终一致性。

不记录敏感 token 或不必要的用户内容。

### 4.3 回滚

触发条件应包括：重复评论、错误关闭/恢复、非本 Workflow 内容被删除、过期结果写入、CI/运行时持续失败。

回滚必须停止新旧双写，再恢复旧版本；不得只 revert Python 而保留不兼容 Workflow，或反之。

## 5. Verification

- [ ] 文档与代码接口一致。
- [ ] Skill 不再指导使用历史评论路径。
- [ ] 隔离测试仓库 E2E 全部通过。
- [ ] 新旧 Workflow 不存在双写窗口。
- [ ] 每个实现批次都有独立回滚点。
- [ ] 回滚演练成功。
- [ ] P01–P12 每项都有最终分类和证据。
- [ ] DOD-1 至 DOD-10 全部有验证记录。
- [ ] PR 保持 Draft，直到审阅与用户批准。
- [ ] 未执行未经批准的合并或生产破坏性测试。

## 6. Risks and Mitigations

- 新旧 Workflow 双写：切换前逐项比对触发器和写操作；切换步骤必须包含停用旧路径。
- 回滚不完整：按组件依赖顺序回滚，验证代码与 Workflow 版本匹配。
- 测试仓库与目标仓库权限不同：记录差异，必要时在目标仓库只做无破坏性只读检查。
- checklist 被提前勾选：每个勾选必须附 commit/CI/运行证据。

## 7. Exit Criteria

全部 DoD 有证据；回滚验证通过；文档一致；用户完成人工验收。此阶段完成不自动代表 PR 获准合并。

## 8. Final Handoff

交付：
- 最终实现 commit 列表；
- CI Run 与测试证据；
- P01–P12 处理结论；
- 已知限制和未解决风险；
- 回滚说明；
- 等待用户对 PR 状态和合并作最终决定。
