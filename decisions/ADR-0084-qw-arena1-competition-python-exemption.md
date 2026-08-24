# ADR-0084: QW_Arena1 建仓申报与语言规范豁免——千问 AI Arena「一键出海」参赛仓（Python）

- status: accepted（2026-08-24）
- deciders: 人（owner randypanding）+ AI
- 关联: IR Cloudbird-Software/.github#345（比赛原始要求全量冻结）；
  governance/REPOS.yaml（GM-4 申报入图）；governance/policy/languages.yaml
  （豁免对象）；GOVERNANCE flows.new_repo；ADR-0020/ADR-0023/ADR-0024/ADR-0025

> **墓碑（tombstone）**：本文件是索引入口，正本存
> `archive/adr/ADR-0084-qw-arena1-competition-python-exemption.md`（append-only，字节保真）。
> 内容以正本为准；本墓碑仅作导航与机器索引。

## 摘要

千问 AI Arena「一键出海」参赛仓 QW_Arena1 的建仓登记与 Python 选型决策：
建仓 L2/public/template-service 基线派生 + new-repo-init 四步（含空仓
bootstrap 豁免——ADR-0024 直推豁免先例的空仓变体）；语言选型 Python（赛方
入口契约/生态/预研资产三理由）；languages.yaml 对本仓整体豁免（外部契约
优先/比赛沙箱部署/有限生命周期三条件同时成立，ADR-0023 后第二个语言豁免
仓）；豁免仅语言规范面，治理基线（gate/org-gate/adversary/hygiene/
CODEOWNERS/REPOS.yaml 申报）不豁免；2026-08-31 提交截止，赛后按退役条款
处置。
