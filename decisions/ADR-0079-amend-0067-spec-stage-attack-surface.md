# ADR-0079: ADR-0067 修订——spec 阶段攻击面 S1'–S5' + 每 PR 频率（墓碑）

- status: accepted（2026-08-23）
- lifecycle: active
- archive: https://github.com/Cloudbird-Software/archive/blob/main/adr/ADR-0079-amend-0067-spec-stage-attack-surface.md
- migrated: W1-C1（ADR-0053）后续新增条目；正文已迁 archive 仓，本文件保留编号可解析性。

ISSUE-263 将红队守门扩展到 spec/测试设计路径后，对 ADR-0067 的修订：攻击面由代码实现五类（S1–S5）重定义为文本工件五类（S1'–S5'）并新增 IR 保真度核对；审计频率由"spec PR + 波次收口"改为"spec/测试设计路径每 PR"；S6–S8 标记 `requires_explore` 仅报人不阻断；`insufficient`/`survived`/`no-attempts` 三值判定语义不变。
