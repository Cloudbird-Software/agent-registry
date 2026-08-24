# ADR-0083: T-14 机器化第一面——spec PR suite 强制门 + 红队 required check 落地修正

- status: accepted（2026-08-24）
- deciders: 人（owner randypanding）+ AI
- 关联: ISSUE-263 spec v5（AC-11）；testing.yaml T-14；ADR-0082；ADR-0079；
  Cloudbird-Software/.github#275（W2-C3）

> **墓碑（tombstone）**：本文件是索引入口，正本存
> `archive/adr/ADR-0083-t14-suite-gate.md`（append-only，字节保真）。
> 内容以正本为准；本墓碑仅作导航与机器索引。

## 摘要

三处机器执法断链的修复决策：①gate.yml 常驻 T-14 第一面——specs/**
PR 必含 suite/（非空+真实断言）且 gate 真实执行之；②ruleset adversary
条目禁带 integration_id（0 为非法——曾致 apply 422、线上漂移潜伏）；
③drift-check §1 清单非数组 → FATAL exit 2（loud-failure 契约）；④
org-required-workflows 钉点指向含 adversary-gate.yml 的真实 SHA。
与红队审计层（S1'/S2' 摆拍/no-op 攻击面）互补成纵深。
