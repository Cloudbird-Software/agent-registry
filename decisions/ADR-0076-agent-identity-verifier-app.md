# ADR-0076: AG-1 修订——开发身份唯一与验证者身份独立（墓碑）

- status: accepted（2026-08-23）
- lifecycle: active
- archive: https://github.com/Cloudbird-Software/archive/blob/main/adr/ADR-0076-agent-identity-verifier-app.md
- migrated: W1-C1（ADR-0053）后续新增条目；正文已迁 archive 仓，本文件保留编号可解析性。

AG-1 由“agent 写仓库唯一身份 = App(cloudbrid-agent)”修订为“开发身份唯一（cloudbrid-agent）+
验证者身份独立（新设验证者 APP，仅测试/验证路径写权）”。验证者 APP 在 ADR-0076 合并前不得实施。
