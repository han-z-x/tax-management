# M0 阶段方案与计划（工程骨架与技术验证）

> 依据 dev-landing.md V1.4 §13「M0 工程」与「M0 技术验证（S1–S10）」· 把 M0 展开为可执行、可验收的任务清单

| 项 | 内容 |
|---|---|
| 文档版本 | M0 Plan V0.3 |
| 编制日期 | 2026-12-31 |
| 依据文档 | `dev-landing.md` V1.5（§1.3、§1.4、§2、§4–§13、§15）；`DESIGN.md` V2.4（§2.5、§5.1、§6 范式 A、§7、§8） |
| 文档状态 | 已确认（2026-12-31，经 grilling 确认 28 项决策，记录见 §8；品牌名「马克」与英文名 MarkStar 于同日由用户确定，记为 D-M0-29）。V0.1 草案中标「拟」的全部细节已定；本文作为 M0 的执行清单，任务编号（E*、S*、R*）用于 PR 标题 |
| 权威顺序 | `plan.md > DESIGN.md > dev-landing.md > 本文 > 代码`。本文与 dev-landing 冲突时以 dev-landing 为准，并修正本文 |

**范围声明**：本文不估算工期（dev-landing §1.2），只回答五件事——M0 交付什么、按什么顺序建、每步怎样算完成、S1–S10 怎样验证、结论回写到哪里。产品语义一律经 dev-landing 回溯 `plan.md`，本文不复述。

---

## 0. 一页纸

| 问题 | 答案 |
|---|---|
| M0 是什么 | 工程骨架 + 技术验证：把仓库、CI、本地基础设施、六个后端模块、Web / 小程序 / 共享包的骨架立起来，并用最小原型验证十项高风险技术假设 |
| 交付后能做什么 | 干净克隆后 `./scripts/check.sh` 一次通过；本地一条命令起全套；登录 → 工作台占位可跑；CI 绿且不持主机凭据；S1–S10 全部有结论并回写 dev-landing |
| 不做什么 | 任何业务页面（登录页与工作台占位除外）、主数据、生产上线、真实外部服务、K8s、图形 Logo |
| 怎样分批 | 工程批次 E0–E6 + 验证 S1–S10 + 收口 R，依赖见 §3 |
| 完成的标志 | §1.2 的 M0 退出清单逐项勾选，且无「不通过」的 S 项遗留 |

---

## 1. 目标与边界

### 1.1 M0 要回答的问题

| # | 问题 | 由谁回答 |
|---|---|---|
| 1 | 锁定的版本矩阵在 Java 21 上能否协同，注解处理器是否冲突 | S1 |
| 2 | 多租户隔离（拦截器 + `SET LOCAL` + RLS + 连接池 + 两个数据库角色）是否真的失败关闭 | S2 |
| 3 | 模块边界能否被 CI 强制；事件发布注册表是否不丢、消费是否幂等 | S3 |
| 4 | JWT、令牌版本强制下线、租户切换、二级认证、数据范围是否成立 | S4 |
| 5 | 单据引擎能否做到「审核 → 库存 / 往来 / 事件」同事务 | S5 |
| 6 | 凭证规则引擎是否数据化、可回溯、可部分红冲 | S6 |
| 7 | 10 万行明细下三大报表能否 P95 < 3 s | S7 |
| 8 | JSONB 自定义字段在表单 / 列表 / 打印 / 导出是否一致且无性能退化 | S8 |
| 9 | 多实例下定时任务是否只跑一份、停机是否补齐 | S9 |
| 10 | uni-app 工具链在 Node 24 + pnpm 10 下能否构建、能否消费共享包 | S10 |

### 1.2 M0 退出清单（完成定义）

全部满足才算 M0 完成：

- [ ] `./scripts/check.sh` 在干净克隆上一次通过，本地与 GitHub Actions 结果一致
- [ ] S1–S10 每项都有「通过 / 替换后通过 / 不通过」结论，且已回写 dev-landing（§1.4、§2、§4、§8、§14）
- [ ] plan §13 P0 的七条验收各有对应的自动化测试，且在 CI 必跑集合内（映射见 §5.0）
- [ ] dev-landing §1.4 中标注 M0 的指标已有基线值：报表 P95（S7，基线环境 GitHub Actions `ubuntu-latest`）、可观测四类指标、体积预算四条、覆盖率门槛配置
- [ ] dev-landing §2 的版本锁定已写成具体版本（后端 minor / patch；`@dcloudio/*` 精确版本号）
- [ ] `README.md` 含仓库布局、§1.3 不可违反的约定、脚本命令、文档权威顺序、唯一支持的本地环境，并写明 `blueprint.md` 不属于本产品
- [ ] GitHub `main` 分支保护已开启（必需 PR + CI 全绿）；gitleaks 在 pre-commit 与 CI 双跑
- [ ] CI 不持有任何主机凭据；`scripts/deploy.sh` 的两条关键路径（迁移失败时在跑实例不受影响、健康检查失败回滚到上一 tag）已在 e2e 栈演练——含滚动替换 web ×2 的完整演练属 M1.1
- [ ] 文字标识已落地（品牌名已定为「马克」），供 `BrandMark` 与站点图标使用
- [ ] M0 退出时打 tag `v0.0.0`

### 1.3 明确不做（范围守卫）

| 不做 | 归属 |
|---|---|
| 主数据、单据列表 / 编辑、凭证、报表、结账等业务页面 | M1.1–M1.3 |
| 短信 / 微信登录真实接入 | P2（M0 只有接口与桩） |
| 生产 Compose、Secret Manager 注入、Prometheus 采集、`deploy.sh` 含滚动替换的完整演练 | M1.1 |
| 小程序页面与微信开发者工具联调、图形 Logo | M1.4 |
| Terraform / IaC、K8s、多主机 | P2 后（dev-landing §2.7、§11） |
| 真实外部调用（任何测试都不得依赖外部 API） | 永不 |

---

## 2. 交付物清单

| 编号 | 交付物 | 内容 | 验收方式 | 依据 |
|---|---|---|---|---|
| D1 | 仓库根约定 | `.gitignore`、`.gitattributes`、`.editorconfig`、`.nvmrc`、`pnpm-workspace.yaml`、`.npmrc`、`README.md` | 干净克隆后按 README 可完成全部命令 | dev-landing §4、§10、§13 |
| D2 | 本地基础设施 | `docker-compose.dev.yml`（PostgreSQL 17 / Valkey 8 / MinIO）、两个数据库角色、`.env.example`、`dev-infra.sh` | `./scripts/dev-infra.sh` 后三服务健康，应用以 `erp_app` 连接 | dev-landing §5.5、§10、§11 |
| D3 | 首批迁移 | `tenant`、`app_user`、`membership`、`shedlock`、`event_publication`、RLS 基础函数 | 应用启动完成迁移；S2 通过 | dev-landing §5.5、§8.1、§13 |
| D4 | 后端骨架 | 六个 Maven 模块、`ModuleStructureTest`、ArchUnit 两条规则、配置骨架、信封与错误码、`/healthz`、管理端口、JSON 日志、OpenAPI 分组 | `./mvnw verify` 通过；S1 通过 | dev-landing §5、§8、§9 |
| D5 | 认证与隔离骨架 | `TenantContext` 与拦截器链、`RlsDataSourceTransactionManager`、六个认证端点、密码策略、`TokenVersionFilter`、二级认证、数据范围拦截器 | S2、S4 通过 | dev-landing §8.1、§8.7、§8.8、§9 |
| D6 | 共享包 | `@erp/shared`（契约类型、格式化、文案、校验 schema，源码直引）、`@erp/eslint-plugin-erp`（三条规则双端） | 两端引用成功；规则测试通过 | dev-landing §2.4、§6；DESIGN §7.1、§8.3 |
| D7 | Web 骨架 | Vite + React 19 工程、浅 / 深令牌、shadcn/ui 基座、`AppShell`、API 客户端、登录页、工作台占位、测试与体积预算 | `pnpm build` 通过；E2E 登录链路通过 | dev-landing §6；DESIGN §2.5、§5.1、§7 |
| D8 | 小程序骨架 | uni-app 工程（HBuilderX 5 线）、`tokens.scss`、openapi-fetch + `uni.request` 适配、lint；不含页面 | S10 通过 | dev-landing §2.4、§6 |
| D9 | 脚本与 CI | `check.sh`、`ci.yml`、`docker-compose.e2e.yml`、`deploy.sh`、`bootstrap.sh`、Grafana 告警 provisioning | CI 绿；主干镜像推 ACR；E2E 在 CI 内通过 | dev-landing §10、§11、§12、§13 |
| D10 | 验证结论 | S1–S10 的测试代码、基线数据与回写 | §1.2 退出清单 | dev-landing §13 |

---

## 3. 批次、依赖与执行顺序

### 3.1 依赖图

```mermaid
flowchart LR
  E0["E0 仓库与约定"] --> E1["E1 本地基础设施与首批迁移"]
  E1 --> E2["E2 后端骨架"]
  E2 --> S1["S1 版本矩阵"]
  S1 --> S2["S2 多租户隔离"] --> S4["S4 认证授权"]
  S1 --> S3["S3 模块边界与事件"]
  S3 --> S5["S5 单据引擎"] --> S6["S6 凭证引擎"] --> S7["S7 报表性能"]
  S3 --> S9["S9 定时任务"]
  E2 --> E3["E3 共享包与契约"] --> E4["E4 Web 骨架"] --> E5["E5 小程序骨架"] --> S10["S10 小程序工具链"]
  S4 --> E4
  E4 --> S8["S8 自定义字段"]
  E0 --> E6["E6 脚本、CI 与部署骨架"]
  S7 --> R["R 收口与回写"]
  S8 --> R
  S9 --> R
  S10 --> R
  E6 --> R
```

### 3.2 推荐执行波次

每波内部可并行，波次之间有硬依赖。同一波内以「先打通最小闭环、再补齐」为原则。

| 波次 | 内容 | 出口条件 |
|---|---|---|
| W1 | E0 → E1 → E2 → S1 | 应用在本地启动并完成迁移；`./mvnw verify` 绿；版本矩阵写死 |
| W2 | S2、S4（后端）∥ E3 → E4；E5 → S10 | 双租户隔离与四条认证验收成立；Web 登录 → 工作台占位可跑；小程序可构建 |
| W3 | S3 → S5 → S6 → S7；S9；S8 | 十项验证全部有结论；plan P0 七条验收有测试 |
| W4 | E6 补齐 → R | CI 全量门禁绿；结论回写；退出清单勾完 |

说明：

- **E0 与 E6.1 / E6.3 必须最先落**（最小 `check.sh` + `ci.yml`），否则后续没有门禁。E0–E2 以一个初始提交直接落 `main`，随即开启分支保护；此后一律 PR（dev-landing §15）。
- **E6 是增量批次**：`check.sh` 的每个阶段随对应工程批次一起加入，而不是最后一次性补。
- **S 项不通过不得带入下一波**：在某项 S 上替换方案后，重跑该项及其下游 S（如 S2 替换影响 S5）。
- **E5 的回退路径已预先定好**（dev-landing §2.4）：workspace 加 `shamefully-hoist` 仍不行则小程序成独立 pnpm 根；源码直引不行则退回 `tsup`；Vite override 不行则书面豁免。S10 执行时按此回退，不需要停下来等决策。

### 3.3 PR 划分建议

PR 标题带任务编号（如 `E2.4 租户上下文`）；提交信息保持 dev-landing §15 的 Conventional Commits，不带编号。

| PR | 包含任务 | 通过条件 |
|---|---|---|
| PR-1 | E0.1、E0.3、E6.1（最小）、E6.3（最小） | CI 能跑 `check.sh` 的格式与编译阶段 |
| PR-2 | E1 全部、E2.1–E2.4、E6.1 补阶段 | 应用启动、迁移成功、`ModuleStructureTest` 绿 |
| PR-3 | E2.5–E2.9、S1、S2、S4 | 认证与隔离测试绿 |
| PR-4 | E3 全部、E4 全部、E6.2 | Web 构建、测试、体积预算绿；E2E 登录链路绿 |
| PR-5 | E5 全部、S10 | S10 通过 |
| PR-6 | S3、S5、S6 | 模块边界、单据、凭证原型测试绿；JaCoCo 门槛自此生效 |
| PR-7 | S7、S8、S9 | 性能基线记录；其余测试绿 |
| PR-8 | E6.4、E6.5、R | CI 全量绿；回写完成 |

---

## 4. 工程批次任务卡

每张任务卡含：目标、产出、要点、验收。「要点」只写 dev-landing 规则之外的落地细节，规则本身以引用为准。

### E0 仓库与约定

| 编号 | 任务 | 产出 | 要点 | 验收 |
|---|---|---|---|---|
| E0.1 | 仓库根文件 | `.gitignore`、`.gitattributes`、`.editorconfig`、`.nvmrc`（24）、`pnpm-workspace.yaml`（`web`、`miniapp`、`packages/*`）、`.npmrc`（`shamefully-hoist=true`） | `.gitattributes` 对 `*.sh`、`mvnw`、`*.yml` 强制 LF，对 `*.cmd`、`*.bat` 用 CRLF；唯一支持的本地环境是 Windows + Git Bash + Docker Desktop（WSL2 后端），macOS / Linux 不承诺但脚本保持 bash（dev-landing §10） | `git status` 无换行符警告；`core.autocrlf` 任意取值下 `check.sh` 可执行 |
| E0.2 | `README.md` | 仓库约定唯一入口 | 内容按 dev-landing §13：布局、§1.3 不可违反的约定、脚本命令、文档权威顺序、唯一支持的本地环境、`blueprint.md` 不属于本产品；写明仓库名 `tax-management` 保持不变、与产品名「马克 / MarkStar」的对应关系（用户决策）；不引入 `AGENTS.md`、`docs/agents/` | 新成员只读 README 能完成本地启动 |
| E0.3 | 密钥扫描钩子 | `.gitleaks.toml`、`.githooks/pre-commit`、`scripts/install-hooks.sh` | 钩子经 `git config core.hooksPath .githooks` 启用，不入仓库的 `.git/` | 提交含假密钥的文件被拒绝 |
| E0.4 | GitHub 仓库配置 | 分支保护、`renovate.json`、`.github/pull_request_template.md`、CI secrets（仅 ACR） | 分支保护：必需 PR + CI 全绿，审批数 0，团队 ≥ 2 人时设 ≥ 1（dev-landing §15）；Renovate 每周自动 PR（§2.6）；PR 模板含 DESIGN §8.5 六项自检 | 直接 push `main` 被拒；Renovate PR 的 CI 跑 `check.sh` |
| E0.5 | 文字标识与站点图标 | `BrandMark` 文字标识「马克」（英文 MarkStar）、站点图标初版 | 品牌名已定为「马克」、英文名 MarkStar（plan 文档头「产品名称」）；M0 只做文字标识，图形 Logo 在 M1.4 上线前确定（DESIGN §5.1）；消费 `--brand-mark-start/end`；图标含深色适配 | 浅 / 深两色下均可辨认 |

### E1 本地基础设施与首批迁移

| 编号 | 任务 | 产出 | 要点 | 验收 |
|---|---|---|---|---|
| E1.1 | 开发 Compose | `deploy/compose/docker-compose.dev.yml` | 只起 PostgreSQL 17、Valkey 8、MinIO（dev-landing §10）；镜像 tag 固定到具体版本（§11）；每个服务带健康检查与命名卷 | `./scripts/dev-infra.sh` 后 `pg_isready` / `redis-cli ping` / MinIO 健康端点均通过 |
| E1.2 | 环境变量 | `.env.example`、`scripts/dev-infra.sh` | `.env.example` 列全 dev-landing §5.4 的全部占位（含 `DB_MIGRATE_USER / DB_MIGRATE_PASSWORD`）并给示例值；本地 JWT 密钥对与 `APP_FIELD_KEY` 由脚本生成 | `cp .env.example .env` 后应用可启动；`EnvExampleTest`（E2.7）通过 |
| E1.3 | 首批迁移 | `V…__tenant_app_user_membership.sql`、`V…__shedlock.sql`、`V…__event_publication.sql`、`V…__rls_base.sql` | 全部业务表含 `tenant_id varchar(26) not null` 且索引首列为 `tenant_id`（§5.5）；`shedlock`、`event_publication` 用官方 DDL（S1 时以官方文档为准）；RLS 基础函数 `app_current_tenant()` 读 `current_setting('app.tenant_id', true)`，设置为空时策略返回 false（失败关闭）；`audit_log` 年分区 DDL 不在本批（M1.1） | 迁移在空库与已有库上均可重复执行；S2 的策略测试基于本批函数 |
| E1.4 | 数据库角色 | dev compose 初始化脚本 | `erp_migrate`（表主，Flyway 用）与 `erp_app`（运行，`NOBYPASSRLS`，只有 DML 与序列权限）；dev compose 与 CI 的 Testcontainers 都要建这两个角色（dev-landing §5.5） | 以 `erp_app` 连接时越权读取被 RLS 拒绝；以 `erp_migrate` 执行迁移成功 |

### E2 后端骨架

| 编号 | 任务 | 产出 | 要点 | 验收 |
|---|---|---|---|---|
| E2.1 | Maven 骨架 | `backend/pom.xml`、`mvnw`、六个模块的 `pom.xml` 与 `package-info.java`、`ModuleStructureTest`、ArchUnit 规则 | groupId `com.manage.erp`、根包 `com.manage.erp`（§5.2）；`@ApplicationModule(allowedDependencies)` 按 §5.1 DAG；ArchUnit 两条规则：Mapper 自定义 SQL 必带 `@DataScope` / `@TenantBypass`，`@RestController` 只在 `internal.web`（§5.1）；`annotationProcessorPaths` 先 Lombok 后 MapStruct（S1） | 故意加入一条反向依赖，`ModuleStructureTest` 变红 |
| E2.2 | 应用与配置 | `ErpApplication`、`application*.yml`、管理端口、`/healthz`、traceId 过滤器、JSON 日志、Micrometer 指标 | 配置骨架照抄 dev-landing §5.4（含 `server.forward-headers-strategy`、`management.server.port`、`APP_ROLE` 三态）；`/healthz` 在业务端口只返回存活；`X-Request-ID` 回写；指标名按 §8.10，M0 结束时 §1.4「可观测」行的四类指标（单据审核、凭证生成、报表耗时、RLS 拒绝）均已随对应 S 项接入 | `GET /healthz` 200；`:8081/actuator/prometheus` 可抓；日志为 JSON 且含 `traceId` |
| E2.3 | 信封与错误 | `ApiEnvelope`、`GlobalExceptionHandler` | 状态码与错误码一一对应 dev-landing §9：400 / 401 / 403 / 404 / 409 / 422 / 429 / 500；校验错误结构 `errors[{field,message,rule}]`；金额与数量序列化为十进制字符串（§9） | 每种错误码各一条 MockMvc 测试 |
| E2.4 | 租户上下文 | `TenantContext`、`TenantContextFilter`、`TenantLineHandler`、`@TenantBypass`、`RlsDataSourceTransactionManager` | 拦截器 `ignore-tables` 按 §5.4；`RlsDataSourceTransactionManager` 覆写 `doBegin`，在事务绑定的连接上执行 `SET LOCAL app.tenant_id`，只读事务与 `REQUIRES_NEW` 同样经过它（dev-landing §8.1）；`TaskDecorator` 与事件监听复制上下文 | S2 通过 |
| E2.5 | 认证与会话 | 六个认证端点、`TokenVersionFilter`、`SafeAuth`、密码策略、Argon2 | 端点与返回体按 dev-landing §9「认证端点」；令牌生命周期、cookie 属性、Web Locks 宽限、密码策略与账号锁定按 §8.7；`switch-tenant` 校验成员资格；Security 配置集中在 `app/config`（§14 R1 的隔离面） | S4 通过 |
| E2.6 | 数据范围 | `DataPermissionHandler`、`@DataScope`、`hide_cost` 字段剥离 | 范围取自 `SecurityContext`；销售员角色强制 `hide_cost`（§8.8） | S4 的数据范围验收通过 |
| E2.7 | 契约导出 | OpenAPI 分组配置、`OpenApiExportTest`、`EnvExampleTest` | `OpenApiExportTest` 以集成测试启动上下文，把 `admin` / `open` 两个分组写到 `docs/api/openapi-{group}.json`（§2.6、§6、§9）；`EnvExampleTest` 比对 `.env.example` 与 `application*.yml` 的 `${…}` 占位（§10） | 修改端点后不更新 `docs/api/*.json` 使 CI 变红 |
| E2.8 | 测试基座 | Testcontainers 配置、固定双租户夹具 `TenantA` / `TenantB`、`local` 种子 | 三容器均用 Testcontainers（§2.6）；夹具按 §12；容器内同样建两个数据库角色；`local` profile 写入演示租户与管理员（§10）；外部服务一律 WireMock | 任何集成测试不依赖本机已装服务 |
| E2.9 | 后端镜像 | `backend/Dockerfile` | 多阶段与 JVM 参数按 dev-landing §11「镜像」；同一镜像按 `APP_ROLE` 启动三种角色 | `docker build` 通过；Trivy 高危 0 |

### E3 共享包与契约

| 编号 | 任务 | 产出 | 要点 | 验收 |
|---|---|---|---|---|
| E3.1 | `@erp/shared` 包骨架 | `packages/shared/package.json`、`tsconfig`、`eslint.config.js` | 叶子包：`no-restricted-imports` 禁止 React / Vue 与 `web/`、`miniapp/`（DESIGN §7.1）；源码直引——`exports` 指向 `src/index.ts`，由两端 Vite 编译，不构建 `dist/`（dev-landing §2.4） | 在包内 `import React` 使 lint 变红 |
| E3.2 | 共享实现 | `lib/format.ts`、`lib/datetime.ts`、`config/messages.ts`、`validation/` | `formatMoney` / `formatQty` / `formatPercent` / `formatPeriod` 经 `decimal.js`，不经 `Number()`；`datetime.ts` 固定 `Asia/Shanghai`；文案键名 `模块.页面.动作`（DESIGN §7.6） | 单元测试覆盖金额负数、千分位、跨日时间 |
| E3.3 | 契约类型生成 | `scripts/gen-api-types.sh`、`packages/shared/src/api/schema.d.ts` | 读 `docs/api/*.json`，`openapi-typescript` 生成；生成物禁改（DESIGN §7.1） | 删除生成物后一条命令重建；改动端点未重新生成使 CI 变红 |
| E3.4 | 自定义 ESLint 规则 | `packages/eslint-plugin-erp` 三条规则双端实现 + `RuleTester` 测试 | 规则名、级别、报错文案按 DESIGN §8.3——`no-raw-color-class` 自 M0 起即 `error`；`.vue` 侧经 `vue-eslint-parser` 读取模板与脚本；`badge.tsx` 为调色板白名单文件 | 每条规则至少有「应报错 / 应通过」各一组用例 |

### E4 Web 骨架

| 编号 | 任务 | 产出 | 要点 | 验收 |
|---|---|---|---|---|
| E4.1 | 工程初始化 | `web/` 的 Vite 7 + React 19 + TS `strict` + Tailwind v4、别名 `@/`、ESLint 9 flat、Prettier | Vite 锁定具体 minor（dev-landing §2.3）；只用具名导出、不用 barrel、相对路径不上跳超过一级（DESIGN §7.1） | `pnpm lint`、`typecheck`、`build` 通过 |
| E4.2 | 设计令牌落地 | `src/styles/tokens.css`、`index.css`、主题三态、`useUiStore` | `:root` / `.dark` / `@theme inline` 三段按 DESIGN §2.5；默认跟随系统，选择经 `persist` 落 localStorage（DESIGN §7.6）；业务代码只用工具类 | 浅 / 深切换无硬编码色；主题持久化测试通过 |
| E4.3 | shadcn/ui 基座 | `components.json`、`shared/components/ui/*`、`shared/lib/utils`（`cn()`） | 别名固定 `@/shared/components/ui`、`@/shared/lib/utils`、`src/styles/index.css`（DESIGN §8.1）；首批组件：DESIGN §8.1 的十项基座一次装齐（`button`、`badge`、`card`、`table`、`input`、`tabs`、`sidebar`、`dialog`、`select`、`chart`），另加壳层与登录所需的 `label`、`dropdown-menu`、`tooltip`、`separator`、`skeleton`、`sheet`、`sonner`；每个组件完成 §8.1 五项微调 | 再次 `shadcn add` 不覆盖已定制基座 |
| E4.4 | 壳层与路由 | `app/router.tsx`、`providers.tsx`、`app/shell/*`、`RouteErrorBoundary`、403 / 404 页 | `AppShell` = `AppSidebar`（13rem）+ `AppHeader`（h-11）+ `SidebarInset`（DESIGN §5.1）；路由 `handle` 六字段与守卫按 §7.5；菜单由路由表过滤生成；页面 `lazy()` | 无权限路由渲染 403；面包屑与 `document.title` 随路由变化 |
| E4.5 | API 客户端与会话 | `shared/api/client.ts`、`useSessionStore`、`usePermission` | openapi-fetch 客户端统一附加 `Authorization`、`If-Match`、解包信封；401 刷新后重试一次，多标签页经 Web Locks 串行化（DESIGN §7.3、dev-landing §8.7）；`/auth/me` 是菜单与守卫的唯一来源 | 模拟 401 → 刷新 → 重试；两个标签页同时过期只刷新一次 |
| E4.6 | 登录与占位页 | `features/auth`、`features/dashboard` | 登录页按范式 A（DESIGN §6）与示例图；表单经 react-hook-form + zod（§7.4）；工作台为占位：`EmptyState` 加一张懒加载的趋势图，用来验证 `--chart-1..5` 与深色切换、并让 Recharts 体积预算可度量（真实内容 M1.3 替换） | 登录成功进入工作台占位；未登录访问受保护路由回 `/login?returnTo=` |
| E4.7 | 测试与预算 | Vitest + RTL、`size-limit`、`playwright.config.ts` | 必测范围按 DESIGN §8.4；四条预算：入口 ≤ 200 KB、单路由 ≤ 100 KB、总计 ≤ 600 KB、Recharts vendor ≤ 150 KB（dev-landing §1.4）；Recharts 必须单独成 chunk | 任一预算超限使 `check.sh` 变红；构建产物中存在独立的 Recharts chunk |
| E4.8 | Web 镜像 | `web/Dockerfile`、`nginx.conf` | `node:24-alpine` 构建 → `nginx:1.27-alpine` 运行（§11）；Nginx 覆写 XFF、`/api/v1/**` 反代、`/healthz` 开放、`/actuator` 不暴露（§3） | 容器内发请求并伪造 `X-Forwarded-For`，应用解析到的客户端 IP 仍是 Nginx 写入的真实地址（伪造头被覆写） |

### E5 小程序骨架

| 编号 | 任务 | 产出 | 要点 | 验收 |
|---|---|---|---|---|
| E5.1 | 工程初始化 | `miniapp/`（`uni-preset-vue` CLI，Vue 3 + Vite + TS）、`pages.json` | `@dcloudio/*` 锁 HBuilderX 5 线 `3.0.0-5030920261208003`，精确固定、不追 npm `latest`（dev-landing §2.4）；`darkmode: true` 仅跟随系统；不依赖 HBuilderX；仓库内唯一的 Vue 代码；根 `.npmrc` 的 `shamefully-hoist=true` 带来的幽灵依赖由 ESLint `no-extraneous-dependencies` 守护 | `pnpm install` 无 peer 冲突；S10 通过 |
| E5.2 | 令牌与 lint | `src/styles/tokens.scss`、ESLint（`eslint-plugin-vue` + 自定义规则）、stylelint | `tokens.scss` 复制 DESIGN §2.1「近似 Hex」列，不复制 OKLCH（§2.5）；`color-no-hex` 承担裸色值拦截 | 写入裸色值使 lint 变红 |
| E5.3 | API 客户端 | `shared/api/client.ts`（openapi-fetch + `uni.request` 适配，约 40 行） | 信封、错误映射、`Idempotency-Key`、`X-Safe-Token` 与 Web 同一份实现（§2.4）；引用 `@erp/shared`（源码直引）；`package.json` 的 `pnpm.overrides` 把 Vite 提到 5.4 最新（§2.4） | 适配器单元测试通过（mock `uni.request`）；M0 不含页面，也不在微信开发者工具联调（M1.4） |

### E6 脚本、CI 与部署骨架

| 编号 | 任务 | 产出 | 要点 | 验收 |
|---|---|---|---|---|
| E6.1 | 验证入口 | `scripts/lib.sh`、`check.sh`、`dev-server.sh`、`dev-web.sh` | 分阶段见 §6；`set -euo pipefail`、共享 `lib.sh`（§15）；本地默认跑阶段 1–10，`--full` 跑全部；`CHECK_SCOPE=pr` 跑核心子集、`main` 跑全量（§10、§12） | 本地与 CI 跑的是同一个脚本 |
| E6.2 | E2E 栈 | `docker-compose.e2e.yml`、`scripts/e2e.sh`、Playwright 用例 | 栈含 PostgreSQL / Valkey / MinIO / app / nginx，每次全新数据库（§12）；M0 用例：登录与 cookie 刷新、深色切换冒烟；PR 与主干的 CI 都跑（§12） | 在 CI 内不依赖任何阿里云资源通过 |
| E6.3 | CI 工作流 | `.github/workflows/ci.yml` | 只调用 `check.sh`；PR 构建并 Trivy 扫描两个镜像但不推送，主干推送 ACR（tag = git SHA）；secrets 只有 ACR 凭据，不含 SSH 私钥或云 API 凭据（§11 发布通道） | 工作流文件中不出现任何主机凭据；主干构建后 ACR 出现新 tag |
| E6.4 | 发布与重建脚本 | `scripts/deploy.sh`、`scripts/bootstrap.sh`、`docs/ops/rebuild.md` 初稿 | `deploy.sh` 五步按 §11「发布流程」；`bootstrap.sh` 按 §11「单主机与重建」；M0 只在 e2e 栈演练两条路径——迁移失败时在跑实例不受影响、健康检查失败回滚到上一 tag；含滚动替换 web ×2 的完整演练在 M1.1，生产首次执行在 M1.4 | 本机演练：两条路径均按预期 |
| E6.5 | 告警 provisioning | `deploy/grafana/*.yml` | 告警项按 §8.10（错误率、任务失败、事件积压、RLS 拒绝突增、报表 P95、资源水位）；联系点只有 SMTP 邮件 | provisioning 文件中没有钉钉或其他渠道 |

---

## 5. 技术验证 S1–S10 详细方案

每个 S 项的结论只有三种：**通过** / **替换后通过**（写明替换了什么）/ **不通过**（不得带入 M1）。测试代码按 dev-landing §12 的分层落入对应模块并进入 CI 必跑集合。S1–S9 对应 dev-landing §13 的同名项；S10 是本次新增（dev-landing §2.7「S 表只有后端版本矩阵」一行）。

### 5.0 S 项与 plan §13 P0 验收的映射

| plan §13 P0 验收 | S 项 | 自动化测试（测试类名） |
|---|---|---|
| 两个租户交叉访问越界数据为 0 条，且有自动化测试守护 | S2 | `TenantIsolationIT` |
| 强制下线后旧令牌立即失效 | S4 | `TokenVersionIT` |
| 无二级认证令牌的敏感请求被拒绝 | S4 | `SafeAuthIT` |
| 两个数据范围不同的角色查询同一列表得到不同结果 | S4 | `DataScopeIT` |
| 两实例并行时同一调度只执行一份，停机错过的定稿恢复后被自动补齐 | S9 | `ShedLockMultiInstanceIT` |
| 10 种单据各生成一张正确凭证且分录可回溯到单据 | S5 + S6 | `BillEngineIT`、`VoucherRuleIT` |
| 10 万行明细下三大报表 < 3 秒 | S7 | k6 `report-load.js` |

S1、S3、S8、S10 守护的是工程风险，不对应 plan 的 P0 验收行。

### S1 版本矩阵

| 项 | 内容 |
|---|---|
| 验证的假设 | Boot 3.5.x + Security 6.5 + Modulith 1.4 + MyBatis-Plus 3.5 + Redisson 3 + ShedLock 6 + Flyway 11 + FastExcel 1 + MapStruct 1.6 + Lombok 在 Java 21 上协同 |
| 最小实现 | 一个冒烟测试：Testcontainers 起三容器 → Flyway 迁移 → MyBatis-Plus 读写 → ShedLock 获取锁 → Modulith 发布并消费一个事件 → FastExcel 写一个 Excel → 一个同时使用 Lombok 与 MapStruct 的映射器 |
| 通过标准 | `check.sh` 全绿；应用启动并完成迁移；注解处理器顺序无冲突（`annotationProcessorPaths` 先 Lombok 后 MapStruct，加 `lombok-mapstruct-binding`） |
| 不通过时 | FastExcel → EasyExcel 4.0.x（dev-landing §2.2 已留退路）；其余库按 minor 调整，调不动则记录为不通过并升级到用户决策 |
| 回写 | dev-landing §2 版本锁定写成具体 minor / patch |

### S2 多租户隔离

| 项 | 内容 |
|---|---|
| 验证的假设 | `TenantLineInnerInterceptor` + 事务内 `SET LOCAL app.tenant_id` + RLS 策略 + Hikari 连接复用 + 两个数据库角色共同成立，且任何绕过都失败关闭 |
| 最小实现 | 一张带 `tenant_id` 的探针表；E1.3 的策略函数；E1.4 的两个角色；E2.4 的 `RlsDataSourceTransactionManager` |
| 测试与步骤 | ① `TenantA` 读写后 `TenantB` 读同 ID 得 0 行、写同 ID 不产生可见行；② 用 `JdbcTemplate` 绕过 MyBatis 拦截器直接查询，被 RLS 过滤；③ 不开事务直接查询，被拒绝（`app.tenant_id` 为空 → 策略 false）；④ 连接复用：A 用完连接归还，B 借到同一物理连接不泄漏 A 的可见性；⑤ 定时任务未设置上下文时看不到任何数据；⑥ 分区表上的 RLS 策略行为（为 M1.1 的 `audit_log` 预检）；⑦ 以 `erp_app` 连接时策略生效，证明表主不是运行账号 |
| 通过标准 | 双租户交叉越界 0 条；②③⑤ 均被拒绝；⑦ 成立；plan P0 验收 1 成立 |
| 不通过时 | 事务钩子改为 AOP 环绕 `@Transactional`；仍不通过则评估放弃 RLS 改为纯拦截器（需用户决策，影响 §14 R3） |
| 回写 | dev-landing §8.1（钩子实现方式、数据库角色结论）、§14 R3；§12 末段「ArchUnit 强制为新 Mapper 生成交叉测试占位」是否可行的结论 |

### S3 模块边界与事件发布注册表

| 项 | 内容 |
|---|---|
| 验证的假设 | Modulith `verify()` 能守护 DAG；`event_publication` 持久化的事件在数据库重启后不丢；消费者幂等 |
| 最小实现 | 一对探针事件 `ProbeCreated` 与消费者（唯一约束 `event_id` 保证幂等） |
| 测试与步骤 | ① 边界：用一组故意违规的样例模块验证 `verify()` 会红（反向依赖、访问 `internal`、循环依赖各一例）；② 事件：事务内发布 → 消费前模拟数据库重启 → 恢复后未完成事件被重新投递，待处理事件丢失 0（Testcontainers 的 `stop()` 会销毁容器，需用命名卷 + `docker restart` 或 `pause` / `unpause` 模拟，保留数据）；③ 同一事件投递两次，消费者只产生一条记录 |
| 通过标准 | 三类违规均使测试失败；数据库重启后丢失 0；重复投递不产生重复记录 |
| 不通过时 | 持久化改自建 outbox 表（dev-landing §2.7 已有备选） |
| 回写 | dev-landing §8.2、§14 R5 |

### S4 认证授权

| 项 | 内容 |
|---|---|
| 验证的假设 | JWT RS256 资源服务器、`TokenVersionFilter` 强制下线、租户切换换发、二级认证、数据范围拦截器、Argon2 参数在目标机器上可用 |
| 最小实现 | E2.5、E2.6 的产物；一个探针敏感端点（替代反结账） |
| 测试与步骤 | ① 登录 → 访问资源 200；② 递增 `token_version` 后旧 access 立即 401；③ 不带 `X-Safe-Token` 调探针敏感端点被拒；④ 两个数据范围不同的角色查同一列表，结果集不同；⑤ `switch-tenant` 换发的新令牌 `tid` 为目标租户，非成员被拒；⑥ refresh 轮换：旧 refresh 失效，30 s 宽限只生效一次；cookie 属性（`HttpOnly` / `Secure` / `SameSite=Strict` / `Path=/api/v1/auth`，`local` / `e2e` 不加 `Secure`）；⑦ Argon2 按 OWASP 当前推荐参数，以 CI runner（与 ECS 同为 x86 Linux）实测单次耗时后锁定，M1.4 在真实 ECS 上复核 |
| 通过标准 | plan P0 验收 2、3、4 成立；⑤⑥ 通过；⑦ 有记录值并锁定 |
| 不通过时 | Argon2 参数按机器调整；Web Locks 在不支持的浏览器降级为串行重试 |
| 回写 | dev-landing §8.7（Argon2 参数）、§14 |

### S5 单据引擎

| 项 | 内容 |
|---|---|
| 验证的假设 | 元数据驱动的单据引擎能把「审核 → 库存事务 / 应收 / 事件」放进同一事务，并支撑编号、归期、勾稽、赠品行与折扣 |
| 最小实现 | `supplychain` 原型：单据类型元数据 + 销售订单 / 销售出库两种单据；`BillLink` 行级勾稽。原型保留并演进为 M1.2 的实现，从第一行起符合 dev-landing §5.3 的包结构约定 |
| 测试与步骤 | ① 销售订单 → 转换 → 销售出库 → 审核，同一事务内写库存事务、应收、`event_publication`；② 在审核中途注入失败，断言三类记录均未写入；③ 默认禁止负库存 → 422 `ERR-BUSINESS_RULE`；④ 两个并发审核取得不同编号（前缀 + 日期 + 流水，按年重置）；⑤ 业务日期归期；⑥ 赠品行（价格为 0）与整单 / 行折扣的价税分离用 `BigDecimal` |
| 通过标准 | ① 通过；② 整体回滚；③ 默认被拒；④ 无重号；⑥ 与手工计算一致 |
| 不通过时 | 记录为不通过，不得带入 M1.2；引擎结构回用户决策 |
| 回写 | 无（dev-landing §13） |

### S6 凭证规则引擎

| 项 | 内容 |
|---|---|
| 验证的假设 | 规则数据化（JSONB）即可覆盖 10 种单据；滚动合并、日终定稿、部分红冲、`BY_DIMENSION` 取数成立 |
| 最小实现 | `accounting` 原型：规则定义表 + 求值器（纯函数）+ 滚动凭证 + `voucher_entry_source` 可回溯。原型保留并演进为 M1.3 的实现 |
| 测试与步骤 | ① 10 种单据（采购入库、采购发票、采购付款、销售出库、销售发票、销售收款、其他出入库、调拨、费用报销、固定资产折旧，经 dev-landing 回溯 plan §6.4）各生成一张凭证，分录经 `voucher_entry_source` 回溯到单据行；② 同日同业务类型同往来单位合并进同一滚动凭证（合并键 + advisory lock）；③ 定稿后再来单据进入新凭证；④ 反审核只红冲该单据对应部分；⑤ `BY_DIMENSION` 按辅助核算维度取科目 |
| 通过标准 | ① 10 张凭证金额正确且可回溯；②③④⑤ 通过 |
| 不通过时 | 记录为不通过；规则 DSL 回用户决策 |
| 回写 | 无（dev-landing §13） |

### S7 余额固化与报表性能

| 项 | 内容 |
|---|---|
| 验证的假设 | 已结账期间走 `account_balance` 固化 + 未结账期间实时聚合，10 万行明细下三大报表 P95 < 3 s；下钻链路可用 |
| 最小实现 | 数据生成器（单租户 10 万行 `voucher_entry`）、余额固化、三张报表取数、Redis 60 s 缓存与失效、下钻 报表 → 凭证 → 单据。数据生成器与探针表只作测试夹具 |
| 测试与步骤 | ① 生成数据并固化余额；② k6 压测三张报表端点，取 P95；③ 任一凭证变更后缓存失效、报表随之变化；④ 下钻链路逐级可点 |
| 通过标准 | P95 < 3 s，**基线环境为 GitHub Actions `ubuntu-latest`**（k6 只在主干构建跑），本地数字仅作参考（dev-landing §1.4）；③④ 通过 |
| 不通过时 | 加表达式索引 / 预聚合；仍不达则记录并回用户决策 |
| 回写 | dev-landing §1.4 性能基线（含环境口径） |

### S8 自定义字段

| 项 | 内容 |
|---|---|
| 验证的假设 | JSONB + 元数据在表单 / 列表 / 打印 / 导出四处渲染一致，且热查询字段单独成列后无性能退化 |
| 最小实现 | `custom_field_meta` + 探针表的 `custom_fields jsonb`；Web 动态表单与动态列；Thymeleaf 打印片段；FastExcel 导出列 |
| 测试与步骤 | ① 同一组自定义字段值在四处输出一致；② 按 JSONB 内字段过滤：无索引 vs 表达式索引 vs 独立列，记录 P95；③ 元数据变更（加字段、改类型）后旧数据仍可读 |
| 通过标准 | ① 一致；② 热字段成列后与基线相比 P95 增幅 ≤ 10% 算「无退化」；③ 通过 |
| 不通过时 | 过滤只允许走独立列，JSONB 仅存储 |
| 回写 | 无 |

### S9 定时任务

| 项 | 内容 |
|---|---|
| 验证的假设 | `@Scheduled` + ShedLock 在两个 worker 实例下同一调度只执行一份；补齐式扫描能追上停机漏跑；`job_run` 留痕与手动触发可用 |
| 最小实现 | 一个每秒触发的探针任务（向计数表写一行）；`job_run` 表；手动触发端点 |
| 测试与步骤 | ① 同一数据库起两个 worker 角色的应用上下文，运行固定时长后计数 ≈ 触发次数（不翻倍）；② 停掉两实例，插入若干到期时间在过去的待办行，重启后每行只被处理一次；③ 手动触发写 `job_run` 且记录触发人 |
| 通过标准 | plan P0 验收 5 成立；③ 留痕 |
| 不通过时 | 升级到 Quartz JDBC 集群（plan §6.11 升级路径） |
| 回写 | dev-landing §7、§14 |

### S10 小程序工具链

| 项 | 内容 |
|---|---|
| 验证的假设 | uni-app CLI（HBuilderX 5 线，精确版本 `3.0.0-5030920261208003`）在 Node 24 + pnpm 10 + 根 `.npmrc` `shamefully-hoist=true` 下能构建 `mp-weixin`；`@erp/shared` 源码直引可被小程序的 Vite 5 编译；`pnpm.overrides` 把 Vite 提到 5.4 最新后构建仍通过 |
| 背景 | 事实核查（npm registry 元数据、uni-app 官方仓库 issue）：`@dcloudio/*` 没有 `4.x` 版本号，旧称「4.x」是 HBuilderX 4 线（最后发布 2025-12）；5 线 `engines.node >= 22.12.0`，Node 24 在范围内但官方未明确测试；`peerDependencies` 精确锁 Vite 5.2.8；uni-app 在 pnpm 严格模式下有未决 issue（#4467 workspace 白屏、#3783 monorepo 输出目录异常），维护者建议 `shamefully-hoist=true` |
| 测试与步骤 | ① `pnpm install` 无 peer 冲突；② `build:mp-weixin` 通过，产物目录结构正确（`dist/dev/mp-weixin` 下 `app.json` 等齐备，无 #3783 描述的错位）；③ 一个引用 `@erp/shared` 的页面片段能编译；④ `darkmode: true` 生效（产物 `app.json` 含 `darkmode`）；⑤ 三条自定义规则与 stylelint 在 `.vue` 上可运行 |
| 通过标准 | ①–⑤ 全部通过 |
| 不通过时 | 按预定的回退路径（dev-landing §2.4）：workspace 加 `shamefully-hoist` 仍不行 → 小程序成独立 pnpm 根，经 `link:` 引用 `@erp/shared`；源码直引不行 → 退回 `tsup` 构建；Vite override 不行 → 对这条只影响开发服务器的 devDependency 做书面豁免并记入 dev-landing §14 R14 |
| 回写 | dev-landing §2.4（最终版本线与 Vite 处理方式）、§4（若退出 workspace）、§14 R14 |

---

## 6. `check.sh` 分阶段与门禁

`check.sh` 是本地与 CI 的唯一验证入口（dev-landing §10、§15）。阶段按失败成本从低到高排列，任一阶段失败即停止。**范围**（dev-landing §10）：本地默认跑阶段 1–10，`./scripts/check.sh --full` 跑全部；CI 在 PR 与主干都跑 1–12，PR 构建并扫描镜像但不推送，主干推送 ACR。

| # | 阶段 | 内容 | 门禁 | 范围 | 加入批次 |
|---|---|---|---|---|---|
| 1 | 环境 | JDK 21、Node 24（`.nvmrc`）、pnpm 10、Docker 可用 | 缺一即失败并给出安装提示 | 全部 | E6.1 |
| 2 | 密钥 | gitleaks 扫描全仓 | 命中即失败 | 全部 | E0.3 |
| 3 | 配置一致 | `EnvExampleTest` | `.env.example` 与 `application*.yml` 占位一致 | 全部 | E2.7 |
| 4 | 后端格式与编译 | `./mvnw spotless:check`、编译 | `spotless:check` 不通过即失败 | 全部 | E6.1 |
| 5 | 后端架构 | `ModuleStructureTest` + ArchUnit | 必跑 | 全部 | E2.1 |
| 6 | 后端测试 | 单元 + 集成；PR 跑核心子集（S1–S4、S9 对应的集成测试），主干跑全量；JaCoCo | 领域包 ≥ 70%、整体 ≥ 60%；M0 配置好，自 PR-6（S5 / S6 原型落地）起生效 | 全部（子集随范围） | E2.8 |
| 7 | 契约 | `OpenApiExportTest` 导出 diff `docs/api/*.json`；重新生成 `schema.d.ts` 后 `git diff --exit-code` | 有漂移即失败 | 全部 | E3.3 |
| 8 | 前端静态 | `pnpm -r lint`（含三条自定义规则，`no-raw-color-class` 为 `error`）、`typecheck`、小程序 stylelint | 必跑 | 全部 | E4.1 / E5.2 |
| 9 | 前端测试与构建 | Vitest、Web `build` + `size-limit`、小程序 `build:mp-weixin`（S10 的常驻守护） | 四条预算；小程序构建通过 | 全部 | E4.7 / E5.1 |
| 10 | 供应链 | osv-scanner（Maven + pnpm，含小程序的 Vite override 结果）；许可证清单 | 高危 0（书面豁免项除外）；禁入许可证 AGPL / SSPL / BUSL / GPL（dev-landing §14 L1–L4） | 全部 | E6.3 |
| 11 | 镜像 | 构建两个镜像、Trivy 扫描；主干推送 ACR | 高危 0 | CI（PR 与主干）；本地 `--full` | E2.9 / E4.8 |
| 12 | E2E | 起 `docker-compose.e2e.yml`、Playwright、清理卷 | 用例全部通过 | CI（PR 与主干）；本地 `--full` | E6.2 |

说明：阶段 6 的核心子集之外，S5–S8 的测试数据量大，只在主干全量跑；S10 对应的小程序构建属于阶段 9，PR 与主干都跑。

---

## 7. M0 期间的文档同步

| 时机 | 动作 |
|---|---|
| 每个 S 项得出结论 | 立即回写 dev-landing 对应章节（§1.4 / §2 / §4 / §8 / §14），不等 M0 结束；本文对应 S 卡片同步标注结论 |
| 替换某项方案 | 先在 dev-landing §2.7 增加一行备选与取舍，再改代码（dev-landing §15「架构变更」） |
| 发现 dev-landing 与实现冲突 | 以 dev-landing 为准改实现；若 dev-landing 本身需改，先提出、确认后改，不静默修改 |
| 改变产品语义 | 先改 `plan.md`（plan-first，dev-landing §15） |
| 任务编号变化 | 只改本文 §3.3 与对应任务卡；PR 标题随之 |
| M0 结束 | 本文 §1.2 清单归档；README 的脚本命令与 `check.sh` 阶段保持一致；打 tag `v0.0.0` |

---

## 8. 已确认决策记录（2026-12-31，经 grilling 确认 28 项）

V0.1 草案中所有标「拟」的细节均已确认。下表是决策记录：编号沿用草案的 D-M0-*，「来源」为 grilling 题号，「同步到」列出除本文外已回写的位置。

| 编号 | 决策点 | 结论 | 来源 | 同步到 |
|---|---|---|---|---|
| D-M0-1 | 用户表名 | `app_user`，Java 实体仍为 `User` | Q9 | dev-landing §2.7、§8.7、附录 A |
| D-M0-2 | RLS 对表主不生效 | 两个数据库角色 `erp_migrate` / `erp_app`；不用 `FORCE ROW LEVEL SECURITY` | Q10 | dev-landing §2.7、§5.4、§5.5、§8.1；ADR-0003 Consequences |
| D-M0-3 | 事务开始钩子 | `DataSourceTransactionManager` 子类覆写 `doBegin` | Q11 | dev-landing §2.7、§5.2、§8.1 |
| D-M0-4 | `@erp/shared` 打包方式 | 源码直引，不构建 `dist/`；小程序侧编译不过则退回 `tsup` | Q12 | dev-landing §2.4、§2.7 |
| D-M0-5 | OpenAPI 导出方式 | 集成测试 `OpenApiExportTest` 导出到 `docs/api/` | Q13 | dev-landing §2.7、§6 |
| D-M0-6 | S7 性能基线口径 | GitHub Actions `ubuntu-latest` 为基线环境，k6 只在主干跑 | Q14 | dev-landing §1.4、§2.7、§12 |
| D-M0-7 | P0 原型代码去留 | S5 / S6 原型保留并演进；S7 / S8 探针表与生成器只作夹具 | Q15 | dev-landing §2.7 |
| D-M0-8 | 单人阶段的分支保护 | 必需 PR + CI 全绿，审批数 0；团队 ≥ 2 人时设 ≥ 1 | Q16 | dev-landing §2.7、§15 |
| D-M0-9 | M0 退出 tag | `v0.0.0` | Q17 | dev-landing §2.7、§15 |
| D-M0-10 | 首批 shadcn/ui 组件 | 十项基座 + 七项壳层 / 登录组件；工作台占位页放一张懒加载趋势图 | Q18 | 本文 E4.3、E4.6 |
| D-M0-11 | 品牌名与 Logo | M0 内定品牌名 + 文字标识；图形 Logo 在 M1.4 上线前定 | Q19 | dev-landing §2.7、§13；DESIGN §5.1 |
| D-M0-29 | 品牌名与英文名 | **马克** / **MarkStar**；图形 Logo 待定（在 M1.4 上线前） | 用户于 grilling 结束后直接给出 | plan 文档头「产品名称」；DESIGN §5.1；GLOSSARY 引言；本文 E0.5、§1.2 |
| D-M0-30 | GitHub 仓库名 | 保持 `tax-management`，不随产品名改名 | 用户决策（2026-12-31） | 本文 E0.2：README 写明仓库名与产品名的对应关系 |
| D-M0-12 | dev-landing §4 目录树补项 | 登记 `m0-plan.md` 与五个新增文件 | Q1 | dev-landing §4 |
| D-M0-13 | 本地支持环境 | 唯一支持 Windows + Git Bash + Docker Desktop（WSL2 后端） | Q2 | dev-landing §10；本文 E0.1、E0.2 |
| D-M0-14 | 退出清单 | §1.2 的十项作为完成定义 | Q3 | 本文 §1.2 |
| D-M0-15 | 批次与波次 | E0–E6 / S1–S10 / R 按依赖图分四波；S 项不通过不得带入下一波；E6 增量加入 | Q4 | 本文 §3 |
| D-M0-16 | 初始提交 | E0–E2 以一个初始提交直接落 `main`，随即开启分支保护 | Q5 | dev-landing §15；本文 §3.2 |
| D-M0-17 | 编号用法 | PR 标题带任务编号；提交信息保持 Conventional Commits 不带编号 | Q6 | dev-landing §15；本文 §3.3 |
| D-M0-18 | `check.sh` 范围 | 本地默认 1–10、`--full` 全部；CI 的 PR 与主干都跑 1–12，PR 不推送镜像 | Q7 | dev-landing §2.7、§10、§12；本文 §6 |
| D-M0-19 | PR 核心子集与覆盖率门槛 | PR 跑 S1–S4、S9、S10 对应测试；JaCoCo 门槛自 PR-6 起生效 | Q8 | dev-landing §12；本文 §6 |
| D-M0-20 | `deploy.sh` 演练范围 | M0 只演练迁移失败与回滚两条路径；完整演练在 M1.1 | Q20 | dev-landing §2.7、§13；本文 E6.4、§1.2 |
| D-M0-21 | 小程序 M0 范围 | 到「可构建 + lint + 适配器单测」为止；页面与联调在 M1.4 | Q21 | dev-landing §13；本文 E5.3 |
| D-M0-22 | `no-raw-color-class` 级别 | M0 起即 `error` | Q22 | dev-landing §2.7；DESIGN §8.3 |
| D-M0-23 | S 项阈值 | S8：P95 增幅 ≤ 10%；S4：Argon2 以 CI runner 实测锁定，M1.4 在 ECS 复核 | Q23 | dev-landing §8.7；本文 S4、S8 |
| D-M0-24 | GLOSSARY 补术语 | 三大报表、数据范围、权限点（权限点格式为 `模块:资源:动作`，与既有示例一致） | Q24 | GLOSSARY；「法定报表」→「三大报表」已全仓统一（plan §12、DESIGN §5.8、§9、页面规格） |
| D-M0-25 | uni-app 版本线 | 改锁 HBuilderX 5 线 `3.0.0-5030920261208003`，精确固定 | Q25 | dev-landing §2.4、§2.7；本文 E5.1、S10 |
| D-M0-26 | Vite 分叉与漏洞门禁 | 接受 Vite 5 / 7 分叉；先 `pnpm.overrides` 提到 5.4 最新，不行则书面豁免 | Q26 | dev-landing §2.4、§14 R14；本文 E5.3、S10 |
| D-M0-27 | pnpm workspace 与 uni-app | 先 workspace + 根 `.npmrc` `shamefully-hoist=true`；S10 不过再成独立 pnpm 根 | Q27 | dev-landing §2.4、§2.7、§4；本文 E0.1、E5.1、S10 |
| D-M0-28 | 新增 S10 | S 表加「小程序工具链」 | Q28 | dev-landing §2.7、§13；本文 §3、§5 |

ADR：本轮没有新建 ADR——各决策要么可逆、要么不够意外；唯一的例外情形（RLS 对表主不生效）已作为 Consequences 补进既有的多租户 ADR。

---

## 9. M0 特有的风险

| 风险 | 影响 | 应对 |
|---|---|---|
| Spring Boot 3.5 开源支持已结束（dev-landing §14 R1）：依赖本身出现高危漏洞时「高危 0」门禁会直接失败 | CI 红、无法合并 | S1 起就跑 osv-scanner；个别依赖用 `dependencyManagement` 覆盖版本；覆盖不了的提前触发 Boot 4.x 升级评估 |
| 小程序工具链（dev-landing §14 R14）：uni-app 精确锁 Vite 5.2.8，且在 pnpm workspace 下有未决问题 | 小程序无法构建，或漏洞门禁长期红 | S10 专项验证；回退路径已预定（独立 pnpm 根 / `tsup` / 书面豁免） |
| Windows 开发机：脚本换行符、`mvnw` 与 `mvnw.cmd`、Docker Desktop 资源 | 本地与 CI 行为不一致 | 只支持一种本地环境；`.gitattributes` 强制换行符；所有命令只经 `scripts/`；`check.sh` 第一阶段校验环境 |
| 单个 PR 同时引入骨架与原型，体积过大 | 评审失效 | 按 §3.3 拆 PR；每个 PR 必须保持 `check.sh` 绿 |
| S 项之间相互依赖（S2 → S5 → S6 → S7），上游替换会连锁返工 | 返工 | 上游 S 项结论回写后再开下游；下游开工前先读回写 |
| Testcontainers 在 CI 上耗时 | 反馈慢 | PR 跑核心子集；复用容器只在本地开启 |
| RLS 策略写错时表现为「全部看不到」而非报错 | 排查困难 | S2 的七项测试进必跑集合；`erp_rls_denied_total` 指标与告警在 E6.5 落地 |

---

## 10. 与 M1.1 的交接

M0 结束时交给 M1.1 的东西：

- **可扩展的骨架**：六个模块、依赖规则、拦截器链、信封、认证六个端点、OpenAPI 导出、测试基座。
- **已验证的机制**：租户隔离、事件注册表、单据与凭证引擎原型、余额固化取数、自定义字段、定时任务、小程序工具链——M1.1–M1.3 在其上补业务，不再做技术选型。
- **门禁**：`check.sh` 十二阶段、分支保护、Renovate、gitleaks。
- **部署骨架**：`docker-compose.e2e.yml`、两个镜像、`deploy.sh` / `bootstrap.sh`（两条关键路径已演练）；M1.1 在此上加生产 Compose、Secret 注入、Prometheus 采集与 `deploy.sh` 的完整演练。
- **未决项**：S 项中标「不通过」的事项；图形 Logo（M1.4 前）。
