---
status: accepted
---

# 多租户采用共享 schema + tenant_id + PostgreSQL 行级安全

面向小微企业的 SaaS 需要最低的租户成本；同时租户数据越界是唯一不可接受的事故。所有业务表共享 schema 并含 tenant_id，应用层由 MyBatis-Plus 多租户拦截器自动追加条件，数据库层由 PostgreSQL 行级安全（RLS）策略按事务级会话变量兜底，并用双租户交叉测试守护。这也是选择 PostgreSQL 而非 MySQL 的决定性原因。大租户独立库通过 dataset 路由字段预留。

## Considered Options

- 每租户独立数据库：隔离最强，但成本与运维复杂度与目标规模不匹配。
- 仅应用层过滤（MySQL 的唯一选择）：任何一处遗漏都是跨租户泄露。
