# ADR-0082: 红队守门制度收口——默认 verifier 范式、CNB 通道与 fallback、五轮 dogfood

- status: accepted（2026-08-23）
- deciders: 人（owner randypanding）+ AI
- 关联: ISSUE-263 spec v5；ADR-0072/0067/0062/0061/0079/0068/0048/0040；
  Cloudbird-Software/.github#288（W5-C3）

> **墓碑（tombstone）**：本文件是索引入口，正本存
> `archive/adr/ADR-0082-redteam-gate.md`（append-only，字节保真）。
> 内容以正本为准；本墓碑仅作导航与机器索引。

## 摘要

把分散在 ISSUE-263 spec AC、ADR-0067/0072/0061/0062/0068、五轮 dogfood（R1–R5）
中的关键决策凝成一份可执行、可审计、可逆的红队守门闭环：

1. **默认 verifier 范式**（AC-1/AC-7/INV-01）：开源 LLM-as-a-Verifier 四件套
   （绝对细粒度 reward、criteria 一卡一文件、K 次重复评估、阈值 gate）；
2. **endpoint 三探测**（AC-10/IFACE-02）：每次 run 前探测 logprobs/top_logprobs/
   prefill，不满足即 fail-closed；
3. **token 账与 metering 交叉核对**（AC-11）：偏差超阈值 void_and_escalate；
4. **红队守门范围与 veto 语义**（BEH-01/AC-14）：insufficient 阻断、survived 放行、
   白卷仅留痕不锁卡；
5. **g060 测试分片锁定**（AC-18/ADR-0061 扩展）：CODEOWNER=verifier-app+owner；
6. **CNB dispatch 通道与 fallback 链**（W3-C4）：CNB→自有 API→no-attempts，凭据纪律
   （零 GitHub 凭据），连续 3 次 fallback/额度尽→开 type:infra issue；
7. **可逆性设计**（DECISION-03）；五轮 dogfood 后收口。

## 决策

详见正本 `archive/adr/ADR-0082-redteam-gate.md`。

## 后果

- 真源分工：本仓 decisions/ 存墓碑，archive/adr/ 存正本。
- .github/AGENTS.md 入口协议块引用本 ADR 与 g060 制度。
- 执行层：CI-Workflows `pipeline/adver{llm_verifier.py,cnb_bridge.py}`、
  .github `scripts/g060-{lock.sh,escalation.py}` 为本 ADR 的机内实现。
