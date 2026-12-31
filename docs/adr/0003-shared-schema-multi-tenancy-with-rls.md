---
status: accepted
---

# 多租户采用共享 schema + tenant_id + PostgreSQL 行级安全

面向小微企业的 SaaS 需要最低的租户成本；同时租户数据越界是唯一不可接受的事故。所有业务表共享 schema 并含 tenant_id，应用层由 MyBatis-Plus 多租户拦截器自动追加条件，数据库层由 PostgreSQL 行级安全（RLS）策略按事务级会话变量兜底，并用双租户交叉测试守护。这也是选择 PostgreSQL 而非 MySQL 的决定性原因。大租户独立库通过 dataset 路由字段预留。

## Considered Options

- 每租户独立数据库：隔离最强，但成本与运维复杂度与目标规模不匹配。
- 仅应用层过滤（MySQL 的唯一选择）：任何一处遗漏都是跨租户泄露。

## Consequences

- PostgreSQL 的 RLS 策略对表的所有者不生效。因此迁移（建表）与运行必须使用不同的数据库角色：`erp_migrate` 拥有表，`erp_app` 以 `NOBYPASSRLS` 运行。若图省事让应用用表主账号连接，数据库层兜底会形同虚设，而应用层不会报任何错。
- 所有数据访问都必须在事务内进行——策略依赖事务级变量，无事务访问会被拒绝。这是有意的失败关闭，代价是"忘了开事务"表现为查不到数据而非报错。
