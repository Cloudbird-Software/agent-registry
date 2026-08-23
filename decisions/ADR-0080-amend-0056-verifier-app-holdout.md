# ADR-0080: ADR-0056 DECISION-02 修订——验证者 APP 挂载 holdout + 仅测试/验证路径写权（墓碑）

- status: accepted
- lifecycle: active
- archive: https://github.com/Cloudbird-Software/archive/blob/main/adr/ADR-0080-amend-0056-verifier-app-holdout.md
- migrated: W1-C2（ADR-0053），正文已迁 archive 仓；本文件保留编号可解析性（adr-required 按文件名校验）。

holdout 隔离不变量修订：cloudbrid-agent 严禁挂载 holdout；验证者 APP 可挂载并仅用于测试/验证路径写权。drift-check §18 与 REPOS.yaml holdout 角色注记同步更新。
