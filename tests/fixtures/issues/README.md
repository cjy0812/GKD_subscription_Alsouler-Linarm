# Issue Content Check Fixtures

本目录是 Phase 0 的证据索引与脱敏最小输入集。它不声称所有生产原始 payload/附件均已取得。

## 文件

- manifest.json：P01–P12 的来源、事件类型、证据等级、最小输入、预期行为、脱敏说明。
- 生产附件 ZIP/原始 webhook payload 未被本次会话重新取得的，明确标记 unavailable；合成输入只用于定义测试形状，不冒充生产原件。

## Evidence policy

- confirmed：当前仓库代码或原始公开记录可直接证明。
- observed：Issue 时间线、Bot 输出或运行记录观察到现象，但不自动证明根因。
- unverified：样本不可得或证据不足，禁止写成已证实结论。

## Reuse

当前仓库已发现可复用测试：scripts/python/tests/test_extractor.py（unittest）。本阶段只记录现状，不改写业务实现或测试行为。
