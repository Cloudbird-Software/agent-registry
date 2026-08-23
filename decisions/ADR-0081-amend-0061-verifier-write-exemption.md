# ADR-0081: ADR-0061 修订——验证者 APP 合法写豁免通道（墓碑）

- status: accepted（2026-08-23）
- lifecycle: active
- archive: https://github.com/Cloudbird-Software/archive/blob/main/adr/ADR-0081-amend-0061-verifier-write-exemption.md
- migrated: W1-C1（ADR-0053）后续新增条目；正文已迁 archive 仓，本文件保留编号可解析性。

ADR-0061 确立的 g060 锁定机制原仅允许“人类 owner + Spec-Change trailer”作为锁定测试集的合法变更通道。本修订为 ISSUE-263 引入的独立验证者 APP（ADR-0076）增加第二条合法写豁免通道：验证者 APP 以“测试作者身份”修改 `specs/*/suite/**`、holdout 仓、卡级测试文件及 `quality/locks/<card>.json` 重算结果，须绑定卡、留审计日志、走红队审计；开发 APP 与非测试路径变更仍触发 fail-escalate（exit 2）。
