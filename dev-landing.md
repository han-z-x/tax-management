# 小微企业 ERP 技术落地方案（dev-landing）

> 依据 plan.md V0.19（P0–P1 已确认）· 把产品计划翻译成可执行、可部署、可验证的工程计划

| 项 | 内容 |
|---|---|
| 文档版本 | Dev Landing V1.5 |
| 编制日期 | 2026-12-31 |
| 依据文档 | `plan.md` V0.19（决策 D1–D17、P1 细节决策 Q1–Q35） |
| 复用来源 | 无。全新工程，不复用任何既有 shell 或脚手架 |
| 文档状态 | 已确认（2026-12-31，经 grilling 12 项决策，见 §2.7）；V1.1 随 plan V0.14 将 `web/` 前端由 Vue 3 改为 React（用户决策），小程序仍为 uni-app，图表库定为 Recharts，深色模式进 P1；V1.2 经二轮 grilling 确认 27 项决策（前端栈与共享代码、cookie 刷新、小程序客户端、打印、非功能目标、术语对齐，见 §2.7 标「二轮 grilling」各行）；V1.3 经三轮 grilling 确认 18 项决策（单台 ECS 与发布通道、安全基线、数据保留与软删除、批量端点，见 §2.7 标「三轮 grilling」各行；可用性的度量方式挂起，见 §1.4）；V1.4 随 `m0-plan.md` 的 grilling 确认 M0 的 22 项执行决策（数据库双角色、`app_user` 表名、小程序工具链版本线与 pnpm 策略、S10、`check.sh` 范围、单人分支保护等，见 §2.7 标「M0 plan grilling」各行）；V1.5 只同步依据版本（plan V0.19 定品牌名「马克」与英文名 MarkStar），本文内容不变；M0 的 S1–S10 结论回写本文对应章节 |

**范围声明**：产品语义一律以 `plan.md` 为准，本文只以 `plan §x.y` 引用，不复述、不改写。本文只回答五件事——用什么建、代码放哪、边界怎么守、按什么顺序建、怎样算完成。

**文档权威顺序**：`plan.md > DESIGN.md > dev-landing.md > code`。仓库根目录的 `blueprint.md` 属于另一个产品（企业税务管理平台），不在本产品的权威链内，不得用它推导或修正本文与代码。

---

## 1. 落地目标与边界

### 1.1 落地目标

交付 plan §13 中 **P0（技术验证 + 工程骨架）** 与 **P1（业财一体骨架）** 对应的可上线版本：租户注册 → 建账套与期初 → 采购 / 销售 → 出入库与往来 → 滚动凭证 → 月末结账 → 三大报表与经营报表，端到端贯通且多租户隔离。M2–M4 在本文只做技术预留，不展开。

### 1.2 首期范围

| 做 | 不做（首期） |
|---|---|
| 平台底座：租户、用户、成员、角色权限、数据范围、审批流、消息、附件、审计、套餐开关与用量限额、自定义字段、固定打印模板（plan §6.1、§6.7、§6.8）；登录——P1 仅账号密码，短信与微信登录只保留适配器接口与桩（plan §11）；深色模式——Web 浅 / 深 / 跟随系统三态，小程序跟随系统（plan V0.15） | 出纳、资产、薪酬、费控、开票、纳税（P2，plan §13）；短信验证码登录与微信登录的真实接入（P2） |
| 主数据（plan §6.2）；单据引擎（plan §6.3）；供应链核心——采购 / 销售 / 库存（plan §7.1 的 P1 列）；应收应付与信用（plan §7.2 的 P1 列） | 成本深化、多公司合并、客户经营、分析与看板、自定义中心、开放平台（P3） |
| 账务：科目与辅助核算、滚动凭证与日终定稿、凭证复核、科目余额表、期末与跨年结转、结账检查、账簿、三大报表（plan §6.4、§6.6、§7.3 的 P1 列） | 生产、订货商城、零售 / POS、电商、多语言（P4） |
| 凭证引擎（plan §6.4）；成本——移动加权、月末一次加权（plan §6.5）；经营报表与工作台（P1 极简版）（plan Q34） | 小程序业务页面：首期只搭工程骨架，审批与报销页面 P2 起 |
| 期初建账（试算平衡）与 Excel 导入（plan Q16、Q35）；定时任务（plan §6.11） | 外币与期末调汇（plan Q6）；库位、序列号、按量阶梯价（plan Q13、Q21） |
| CI/CD、首期 Compose 部署、备份与恢复演练、等保二级基线（plan §10–§11、D15） | Kubernetes（首期 Compose，P2 后迁）；微服务拆分；AI 识别；自动申报；原生 App |

按用户要求，本文不估算工期；§13 只给依赖顺序与验收标准。

### 1.3 技术边界

| 边界 | 规则 |
|---|---|
| 架构形态 | **模块化单体**（plan D4）：一个 Spring Boot 镜像，两种进程角色（web / worker）。禁止按模块拆成服务 |
| 模块依赖 | 只允许 §5.1 DAG 中的方向；反向通信只走领域事件或 `platform` 的 SPI；禁止跨模块引用 `internal` 子包，禁止跨模块读写对方的表 |
| 外部能力 | 只经 `ExternalAdapter`（plan §6.9）接入；业务代码不得直接依赖第三方 SDK；外部不可用时核心记账链路必须仍可用 |
| 存储分工 | PostgreSQL 是唯一业务真相；Redis 只存会话、限流、锁、队列与可重建的缓存，不存唯一副本；对象存储存附件 / 导出 / 档案原件，数据库只存 URI 与哈希；应用不写本地磁盘——不接收任何 multipart 上传，文件一律预签名直传（三轮 grilling，§8.9） |
| 数据删除 | 不使用逻辑删除（三轮 grilling）：删除一律物理删除并由 `audit_log` 留痕；主数据被引用后只能停用，不能删除；单据与凭证的撤销走作废 / 红冲（§5.5） |
| 敏感字段 | 银行账号、身份证号 AES-256-GCM 加密入库并另存 HMAC 检索列；成本价不加密，可见性由数据范围拦截器控制（§8.8、§8.12） |
| 发布通道 | CI 只构建、推镜像与发布说明，不持有主机凭据；部署由人从运维网络执行 `scripts/deploy.sh`（SSH），安全组只对运维出口 IP 放行 22（三轮 grilling，§11） |
| 数据访问 | 只用 MyBatis-Plus Mapper；禁止与 JPA 混用；禁止 `${}` 字符串拼接 SQL |
| 认证 | 只用 Spring Security（plan D14、§6.7）；自研部分限于令牌版本过滤器、二级认证、数据范围拦截器 |
| 前端 | 只用 React 19 + shadcn/ui 一套组件体系，以 `DESIGN.md` 为设计真相，禁止引入第二套 UI 库；小程序用 uni-app（plan D10）。Web 与小程序只通过 `packages/shared` 共享纯 TypeScript（OpenAPI 类型、格式化、文案、校验 schema），该包不得含 React / Vue 代码 |
| 打印 | 打印 HTML 由服务端（`platform/print`，Thymeleaf）渲染，前端只负责带 bearer 取回并注入 `<iframe srcDoc>`；不在前端写打印模板，不走 URL 免鉴权 |
| 调度 | 首期只用 `@Scheduled` + ShedLock（plan D17、§6.11）；升级路径固定为 Quartz JDBC 集群 → XXL-Job，只换"触发"层 |
| 云中立 | 只依赖 PostgreSQL、Redis、S3 兼容三种标准协议（plan D15）；不使用云厂商专有 SDK 直连业务代码 |

### 1.4 非功能目标

| 指标 | 目标 | 验收阶段 |
|---|---|---|
| 租户隔离 | 双租户交叉测试越界记录 0 条；CI 每次构建必跑 | M0 S2 起持续 |
| 报表性能 | 单租户 10 万行明细，三大报表 P95 < 3 s；基线环境为 GitHub Actions `ubuntu-latest`（k6 只在主干构建跑），本地数字仅作参考（M0 plan grilling） | M0 S7；M1 验收 |
| 写路径 | 单据审核（不含外部调用）P95 < 300 ms | M1 验收 |
| 凭证不丢 | 事件发布注册表持久化；数据库重启后待处理事件丢失 0 | M0 S3 |
| 定时任务 | 多实例下同一调度只执行一份；停机漏跑在恢复后自动补齐 | M0 S9 |
| 可用性 | 99.0%（按月，约 7 h；首期单台 ECS，三轮 grilling）；P2 迁多主机时升回 99.5%；**度量方式待定**（用户决策，Q2 挂起） | M1 上线后 |
| 备份恢复 | RPO ≤ 5 min、RTO ≤ 1 h；每季度演练 | M1 上线前首次演练 |
| 安全 | 高危依赖漏洞 0；镜像扫描高危 0；等保二级基线 | 每次构建；M1 上线前测评 |
| 可观测 | 结构化日志 traceId 覆盖 100%；单据审核、凭证生成、报表耗时、RLS 拒绝四类指标可查 | M0 |
| 代码质量 | 领域包行覆盖 ≥ 70%，整体 ≥ 60% | M0 定门槛，CI 门禁 |
| Web 首屏 | 登录后工作台 LCP < 2.5 s（Lighthouse 本地，三次取中位数；P1 不做真实用户监控） | M1.3 验收 |
| Web 体积 | 入口 chunk ≤ 200 KB gzip、单路由 ≤ 100 KB、总计 ≤ 600 KB（Recharts 单独 vendor chunk ≤ 150 KB）；页面路由必须 `lazy()` | `size-limit` 进 `check.sh`，M0 起门禁 |
| 浏览器支持 | Chrome / Edge 最近两个大版本、Safari ≥ 15、Firefox ESR；最小 1280 × 720；不含 IE；手机浏览器不是支持目标（手机端走小程序） | M1.4 验收 |

---

## 2. 技术选型

### 2.1 总览

```mermaid
flowchart LR
  subgraph Clients["使用方"]
    WEB["Web 浏览器<br/>React + shadcn/ui"]
    MP["微信小程序<br/>uni-app"]
  end
  subgraph Edge["接入层（阿里云，暂定）"]
    SLB["负载均衡 / TLS"]
    NGINX["Nginx 1.27<br/>静态资源 + /api 反代"]
  end
  subgraph App["应用：同一镜像，两种角色"]
    API["web 实例 ×2<br/>Spring Boot 3.5"]
    WK["worker 实例 ×1<br/>@Scheduled + ShedLock<br/>Spring Batch / Redisson"]
  end
  subgraph Data["数据层"]
    PG[("PostgreSQL 17<br/>RDS")]
    RD[("Redis 兼容<br/>会话 · 锁 · 队列")]
    OSS[("对象存储 OSS<br/>S3 兼容 API")]
  end
  WEB --> SLB
  MP --> SLB
  SLB --> NGINX
  NGINX --> API
  API --> PG
  API --> RD
  API --> OSS
  WK --> PG
  WK --> RD
  WK --> OSS
```

### 2.2 后端

| 层 / 库 | 版本锁定 | 说明 |
|---|---|---|
| JDK | Temurin 21（LTS） | plan D12；虚拟线程不开启（IO 临界区用 `ReentrantLock`，plan 无需） |
| Spring Boot | **3.5.x** | 用户决策（§2.7）。3.x 的最后一个 minor，开源支持已于 2026 年中结束——见 §14 风险 R1 与升级路线 |
| Spring Security | 6.5.x（随 Boot 管理） | `oauth2-resource-server` + `crypto`；plan D14、§6.7 |
| Spring Modulith | 1.4.x | 模块边界校验 + 事件发布注册表（`events-jdbc`） |
| MyBatis-Plus | 3.5.x（`mybatis-plus-spring-boot3-starter`） | `TenantLineInnerInterceptor` + `DataPermissionInterceptor`；plan §6.1、§6.7 |
| PostgreSQL JDBC / HikariCP | 随 Boot 管理 | 连接池 `maximum-pool-size` 与 RLS 的 `SET LOCAL` 事务绑定（§8.1） |
| Flyway | 随 Boot 管理（11.x） | 唯一 schema 变更通道（§5.5） |
| Spring Batch | 随 Boot 管理（5.x） | 导入导出、期末结账等大批量（plan §6.11） |
| ShedLock | 6.x（`shedlock-spring` + `shedlock-provider-jdbc-template`） | 多实例去重，锁表建在业务 PostgreSQL（plan D17） |
| Redisson | 3.x（Boot 3 starter） | 延迟队列、重试、分布式锁、限流 |
| MapStruct | 1.6.x | 编译期映射；与 Lombok 同时使用时须在 `maven-compiler-plugin` 中先声明 Lombok 再声明 MapStruct（`annotationProcessorPaths` 顺序） |
| springdoc-openapi | 2.8.x | OpenAPI 3 分组 `admin` / `open`；契约类型生成的源头（§6） |
| Excel | FastExcel 1.x（EasyExcel 的继任分支）；S1 不可用则退回 EasyExcel 4.0.x | 流式读写，导入导出用 |
| 日志 | logstash-logback-encoder 8.x + Boot 管理的 Logback | JSON 结构化日志 + MDC（§8.10） |
| 指标 | Micrometer（Boot 管理）+ Prometheus registry | `/actuator/prometheus` 在管理端口 8081，仅内网（§3） |
| 密码哈希 | `Argon2PasswordEncoder` + BouncyCastle 1.80 | plan §11 |
| JSON | Jackson（Boot 管理），`jackson-datatype-jsr310` | 金额、数量一律 `BigDecimal`，禁用浮点 |
| 打印模板 | Thymeleaf（Boot 管理） | 服务端渲染打印 HTML：全部业务单据类型、凭证、三大报表、往来对账单；P2 设计器在同一侧（§6、§9） |

### 2.3 前端（`web/`）

| 库 | 版本锁定 | 说明 |
|---|---|---|
| React | 19.x | plan D12（V0.14 由 Vue 3 改为 React，用户决策） |
| Vite | 7.x | M0 锁定具体 minor |
| TypeScript | 5.x | `strict: true` |
| Zustand | 5.x | 只放客户端状态：会话、当前租户、UI 偏好 |
| React Router | 7.x（library 模式） | 路由按 feature 聚合（§6）；路由 `handle` 携带壳层元数据（`headerMode`、面包屑） |
| TanStack Query | 5.x | 服务端状态的唯一来源；缓存键含租户 |
| TanStack Table | 8.x | 单据列表、报表、账簿的通用表格 |
| Recharts（经 shadcn/ui `chart` 组件） | 3.x | 仅工作台与经营报表；序列颜色经 CSS 变量映射 `--chart-1`–`--chart-5`（`DESIGN.md §2.4、§5.8`）；三大报表不做图；小程序若需图表另行选型 |
| shadcn/ui + Tailwind CSS | 最新稳定线（Tailwind 4） | Radix UI + lucide-react；组件以源码形式进入仓库；设计令牌见 `DESIGN.md`；`components.json` 别名固定为 `@/shared/components/ui`、`@/shared/lib/utils`，样式入口 `src/styles/index.css` |
| 表单 | react-hook-form 7.x + zod 4.x + `@hookform/resolvers` 5.x | zod schema 手写并以 `satisfies` 对齐 OpenAPI 请求类型，不从 OpenAPI 生成（§2.7） |
| 日期 | dayjs 1.11.x（`utc` + `timezone` 插件） | 固定 `Asia/Shanghai`；shadcn 日历经 `dateLib` 接入 |
| 契约类型 | openapi-typescript 7.x + openapi-fetch 0.17.x | 生成到 `packages/shared/src/api/schema.d.ts`，Web 与小程序共用一份；不手写 DTO（§6） |
| 体积预算 | size-limit | 入口 / 单路由 / 总计 / Recharts vendor 四条预算，`check.sh` 门禁（§1.4） |
| 工具链 | pnpm 10、ESLint 9（flat config）、eslint-plugin-react-hooks、typescript-eslint、Prettier 3 | 含三条自定义规则（§6） |
| 测试 | Vitest 3.x + React Testing Library；Playwright 1.5x | §12 |

### 2.4 小程序（`miniapp/`）

| 库 | 版本锁定 | 说明 |
|---|---|---|
| uni-app（Vue 3 + Vite + TS） | `@dcloudio/*` **HBuilderX 5 线**（npm 版本形如 `3.0.0-5…`，M0 锁 `3.0.0-5030920261208003` 并精确固定，随 Renovate 升级；`uni-preset-vue` CLI） | 不依赖 HBuilderX；产物上传微信平台；仓库内唯一的 Vue 代码，P1 仅两个最小页面。注意：`@dcloudio/*` 没有 `4.x` 版本号，旧称「4.x」指 HBuilderX 4 线（最后发布 2025-12，已停更，M0 plan grilling 改锁 5 线）；npm `latest` 标签停在 2021 年的 alpha，安装必须精确指定版本；5 线 `engines.node >= 22.12.0`，Node 24 在范围内但官方未明确测试——由 S10 守护 |
| uni-app 的 Vite | 被其 `peerDependencies` **精确锁在 5.2.8** | 与 Web 的 Vite 7 不同 major，两者是独立应用、不共享构建配置（M0 plan grilling）。5.2.8 之后的 Vite 5 安全公告集中在 5.4.x 修复：M0 先用小程序 `package.json` 的 `pnpm.overrides` 提到 5.4 最新并由 S10 试跑；override 后构建不过，则对这条 devDependency 漏洞做书面豁免（只影响开发服务器，不进产物）并记入 §14 |
| 契约与共享 | 引用 `@erp/shared`（同一份 `schema.d.ts`、格式化、文案、校验 schema）；`@erp/shared` 以**源码直引**方式消费（`exports` 指向 `src/index.ts`，由两端 Vite 编译，不构建 `dist/`；小程序侧编译不过则退回 `tsup` 构建——M0 plan grilling） | 登录态、租户切换与 `web/` 同一套 JWT 规则 |
| API 客户端 | openapi-fetch + 自定义 `fetch` 适配 `uni.request`（约 40 行） | 小程序无 `fetch`；信封、错误映射、`Idempotency-Key`、`X-Safe-Token` 与 Web 同一份实现 |
| pnpm | 留在 pnpm workspace，根 `.npmrc` 加 `shamefully-hoist=true`（uni-app 维护者对 pnpm 用户的建议） | uni-app 在 pnpm 严格模式下有未决问题（workspace 白屏、monorepo 输出目录异常）；幽灵依赖由 ESLint `no-extraneous-dependencies` 守护。S10 不过则小程序退出 workspace 成独立 pnpm 根，经 `link:` 引用 `@erp/shared`（M0 plan grilling） |
| Lint | `eslint-plugin-vue`（仅 `miniapp/`）+ `@erp/eslint-plugin-erp`；stylelint `color-no-hex`（允许变量） | 三条自定义规则双端实现；裸色值由 stylelint 拦截（§6） |

### 2.5 基础设施（阿里云暂定，云中立）

| 组件 | 选型 | 说明 |
|---|---|---|
| 数据库 | 阿里云 RDS PostgreSQL 17 | 托管备份 + PITR；RLS 全功能（plan D5、D13） |
| 缓存 | 阿里云 Redis 兼容实例（7.x 协议） | 自建 / 测试环境用 **Valkey 8**（BSD-3），避免 Redis ≥ 7.4 的非 OSI 许可（§14） |
| 对象存储 | 阿里云 OSS（S3 兼容端点）；开发 / 测试用 MinIO | 只用 S3 兼容 API；MinIO 仅限开发（AGPL，§14） |
| 计算 | **单台 ECS** + Docker Compose（首期，用户决策）；P2 后 ACK | plan §5.1；Nginx、web ×2、worker、Prometheus / Grafana 同机（§3）；宿主机单点见 §14 R13 |
| 接入 | SLB + Nginx 1.27（容器，与应用同机） | TLS 终止、静态资源、`/api` 反代；覆写 XFF（§3） |
| 容器 | Docker Engine 24+；镜像仓库 ACR | 镜像 tag 一律用 git SHA，禁止 `latest` |
| CI | GitHub Actions（远端即 GitHub） | 只调用 `./scripts/check.sh`、构建并推镜像；与本地一致；**不持有主机凭据，不做部署**（§11） |
| 日志 | 阿里云 SLS（日志服务） | 应用只写 stdout；采集在基础设施层，不进代码（§8.10） |
| 指标 | Prometheus + Grafana（首期与应用同机自建） | 抓取管理端口 8081；P2 后可换托管；告警规则进 Grafana，通知仅邮件（§8.10） |

### 2.6 工程工具

| 用途 | 工具 |
|---|---|
| 构建 | Maven 3.9（`mvnw` wrapper，禁止依赖本机 Maven 版本） |
| 格式化 | Spotless（Java，google-java-format 1.2x 风格）；Prettier（前端） |
| 架构守护 | Spring Modulith `ApplicationModules.verify()` + ArchUnit 1.3.x |
| 测试 | JUnit 5（Boot 管理）、AssertJ 3.27、Testcontainers 1.21（PostgreSQL / Redis / MinIO）、WireMock 3.13（外部适配器） |
| 覆盖率 | JaCoCo 0.8.x，`check` 阶段卡门槛 |
| 契约 | springdoc 导出 OpenAPI JSON 入库 `docs/api/`，CI 校验与生成类型一致 |
| 供应链 | osv-scanner（依赖漏洞 + 许可证清单）；Trivy（镜像扫描）；gitleaks（密钥扫描，pre-commit） |
| 依赖更新 | Renovate（每周，自动 PR，`check.sh` 通过才可合并） |

### 2.7 关键取舍

| 备选 | 结论 | 原因 |
|---|---|---|
| Spring Boot 4.x | **Spring Boot 3.5.x**（用户决策，曾拟改 4.x 后撤回） | 团队熟悉、生态最成熟。代价：3.5 为 3.x 末版，开源支持 2026 年中结束——**不购商业支持**，靠每次构建的依赖漏洞扫描；M2 前评估升级 4.x（Spring Security 7、Modulith 2、MyBatis-Plus Boot 4 starter），见 §14 R1 |
| Sa-Token | Spring Security（plan D14） | 官方维护、Argon2 与 OAuth2 完整；强制下线等四项自建 |
| MySQL | PostgreSQL（plan D13） | RLS 是多租户隔离的数据库层兜底 |
| JPA / Spring Data JPA | MyBatis-Plus | 报表 SQL 需完全可控；多租户与数据范围拦截器现成 |
| XXL-Job / Quartz | `@Scheduled` + ShedLock（plan D17、§6.11） | P1 全是固定 cron；无额外服务；升级路径只换触发层 |
| H2 内存库跑测试 | Testcontainers 启真实 PostgreSQL | 单引擎，RLS / JSONB / 分区行为与生产一致；避免双引擎 SQL 兼容负担 |
| 手写 DTO + axios | OpenAPI 生成类型 + openapi-fetch | 杜绝前后端 DTO 漂移 |
| 首期 K8s | Compose 首期，后迁 K8s（用户决策） | 最快上线；镜像与配置在两套编排间零差异 |
| Vue 3 | React 19（用户决策，plan V0.14；V1.0 曾定 Vue 3） | shadcn/ui 与 TanStack Query / Table 均为 React 原生，无适配层；小程序仍为 uni-app（plan D10） |
| ECharts | Recharts（经 shadcn/ui `chart`，用户决策） | P1 图表只有趋势 / 对比 / 排行 / 账龄四类且数据量小；与 shadcn/ui 主题同源，SVG 走 CSS 变量，深色模式无需重绘；ECharts 的大数据与复杂图型用不上，主题还需 JS 读取重算。小程序若需图表再单独引入 ECharts 系（uCharts / `lime-echart`），不与 Web 共用 |
| antd / MUI X Tree、react-arborist、React Aria Tree | 自建 `TreePanel`（ARIA treeview，用户决策） | P1 五棵树（分类 / 客户分组 / 部门 / 科目 / 权限点）均在数百节点内，只需展开 / 单选 / 搜索 / 右键菜单与权限树的 checkbox 级联，不需要拖拽与虚拟化；antd / MUI 违反「一套组件体系」（§1.3），第三方树库的核心卖点用不上却各带一套 API；升级路径 React Aria `Tree`，对外接口不变（`DESIGN.md §8.2`） |
| 原生 App | uni-app 小程序（plan D10） | 微信生态免安装 |
| EasyExcel（已停更） | FastExcel | 原作者维护的继任分支，API 兼容 |
| P1 接入短信与微信登录 | P1 仅账号密码登录；短信与微信登录只保留适配器接口与桩（plan §11，用户决策） | P1 不依赖任何外部服务即可上线；短信与微信登录随适配器在 P2 实装 |
| M1.4 验证小程序微信登录链路 | 小程序最小实现：账号密码登录 + 工作台（P1 极简版）；微信登录只留接口，不真实接入、不验证链路（用户决策） | 与上一行一致，P1 不依赖外部服务；微信登录链路随适配器在 P2 实装并验证 |
| 数据库与日志时间用 UTC，仅展示层转北京时区 | 全系统固定 `Asia/Shanghai`——含数据库会话时区、JVM 默认时区、日志时间戳（用户决策） | 单一时区市场，运维与排查无需换算；北京无夏令时，恒为 +08:00 无歧义；多时区需求留待 P4 国际化 |
| `bigint` 自增主键 | ULID `varchar(26)`（grilling Q2 确认） | 应用侧生成、无中心分配、迁移与合并友好；代价是索引比 8 字节整数宽，在目标数据量下可接受 |
| 金额以 JSON number 传输 | 十进制字符串传输（grilling Q2 确认） | JS 浮点会让金额失真；字符串是唯一无歧义的传输方式 |
| 自建 outbox 表 + 轮询 | Spring Modulith 事件发布注册表（grilling Q2 确认） | 与模块边界校验同一框架，持久化 + 至少一次投递 + 完成跟踪现成 |
| 首期即按年分区 | 首期不分区，设阈值触发（grilling Q3 确认）；例外：`audit_log` 首期即按年分区（三轮 grilling） | 目标数据量不分区完全撑得住；分区带来主键与外键约束、维护负担。`audit_log` 例外是因为保留期只能靠 `DROP PARTITION` 实现（§5.5） |
| 长效 access token（30 天） | access 30 min + refresh 30 天轮换（grilling Q5 确认） | 缩小泄露窗口；小程序与 Web 免频繁登录 |
| 仅用 Redisson 队列承载异步任务 | PostgreSQL `job` 表为真相，Redisson 只做唤醒（grilling Q6 确认） | Redis 故障不丢任务；界面状态有据可查 |
| 应用启动时自动迁移 | 生产禁用启动迁移，部署流程独立执行（grilling Q7 确认） | 消除多实例启动时的迁移竞争；迁移失败不影响在跑实例 |
| E2E 跑真实 staging / 每夜 | CI 内 Compose 栈，每次主干构建（grilling Q8 确认） | 不依赖云环境、反馈快；staging 留给人工验收与压测 |
| Loki 自建日志 | 阿里云 SLS + Prometheus / Grafana（grilling Q9 确认） | SLS 开箱即用并与等保审计对接；代码只写 stdout，不破坏云中立 |
| TanStack Router | React Router 7（library 模式）（二轮 grilling） | shadcn/ui 官方 Vite 指南同款；列表筛选写入 URL 两者皆可，TanStack Router 生态更小 |
| localStorage 承载任意客户端状态 | Zustand 5 只放会话、租户、UI 偏好（二轮 grilling） | 服务端状态归 TanStack Query、列表条件归 URL（`DESIGN.md §7.3`）；Zustand 不存服务端数据 |
| zod 3 / 从 OpenAPI 生成 zod | zod 4 + 手写 schema，`satisfies` 对齐（二轮 grilling） | v3 已进入维护期；生成的 schema 过严且不可读，表单 schema 必含 UI 层规则（条件必填等） |
| date-fns 4 + `@date-fns/tz` | dayjs（二轮 grilling） | Web 与小程序共用一套，固定时区靠 timezone 插件；shadcn 日历可换 `dateLib` |
| `If-Match` 失败返回 412 | **409** `ERR-CONFLICT`（二轮 grilling） | 以 §9 契约为准；`DESIGN.md` 与页面规格同步改为 409 |
| Web refresh token 存 localStorage | httpOnly + Secure + SameSite=Strict cookie，`Path=/api/v1/auth`（二轮 grilling） | XSS 读不到长期令牌；多标签页用 Web Locks 串行化刷新，后端对刚轮换的旧 token 给 30 s 宽限；小程序无 cookie，仍存本地存储（§8.7） |
| Node 22 LTS | Node 24 LTS（二轮 grilling） | 22 将于 2027-04 结束维护，落在 P1 交付期内；开发、CI、镜像三处同步 |
| 小程序手写 `uni.request` 封装 | openapi-fetch + `uni.request` 适配（二轮 grilling） | 两端错误映射与认证头逻辑只维护一份 |
| 两个 pnpm 工程各自复制 | pnpm workspace + `packages/shared`（二轮 grilling） | `schema.d.ts` 与金额格式化双份必然漂移，金额格式漂移在财务系统里是事故；`packages/shared` 不含框架代码 |
| 前端 React 打印模板 | 服务端 Thymeleaf 渲染 HTML → `<iframe srcDoc>`（二轮 grilling） | 模板与数据同侧，P2 设计器可平移；URL 不免鉴权。P1 范围：全部单据类型、凭证、三大报表、往来对账单；账簿以导出 Excel 代替 |
| 前端真实用户监控（web-vitals 上报） | P1 不做 RUM（二轮 grilling） | LCP 在 M1 用 Lighthouse 本地验收；CI 只卡体积预算与 `lazy()` 结构检查 |
| 手机浏览器适配 | 不作支持目标（二轮 grilling） | 手机端走小程序；壳层窄屏抽屉只保证不崩，不进验收 |
| web 跨三台 ECS | **单台 ECS**承载 Nginx、web ×2、worker 与 Prometheus / Grafana（用户决策，三轮 grilling） | 首期成本优先；两个 web 容器保证滚动发布不中断；代价是宿主机单点（§14 R13），可用性目标随之为 99.0% |
| 可用性 99.5% | P1 **99.0%**（约 7 h/月），P2 迁多主机时升回 99.5%（三轮 grilling） | 单主机无法承诺 99.5%；度量方式挂起（Q2，用户决策），§1.4 不设自动度量 |
| Terraform / IaC | 云盘快照 + 自定义镜像 + `scripts/bootstrap.sh` 一键重建（三轮 grilling） | RDS / Redis / OSS 为托管服务，有状态部分不在主机上；首期只有一台主机，IaC 的维护成本高于收益 |
| GitHub Actions 直连主机部署 / 云助手 | 人从运维网络执行 `scripts/deploy.sh`（SSH）；CI 不持有主机凭据（三轮 grilling，方案 A） | GitHub 托管 runner 出口 IP 不固定，22 不开放到全网；不把云厂商 API 带进发布链；发布本就需要人在环内 |
| 官方 `flyway/flyway` 镜像跑迁移 | 复用应用镜像，以 `APP_ROLE=migrate` 启动一次性容器（三轮 grilling） | Flyway 版本与应用锁定的版本永远一致；少一个镜像、少一套凭据 |
| 功能级 feature flag 平台 | 不做；灰度 = 按租户分批激活（`tenant.status`，人工控制）（三轮 grilling） | 功能可见性已由套餐开关 + 权限点决定；P1 没有需要独立开关的功能 |
| 信任任意 `X-Forwarded-For` | Nginx 覆写 XFF；Tomcat `remoteip.trusted-proxies` 只信任 Nginx 内网地址；actuator 独立端口仅内网（三轮 grilling） | 登录限速按 `(account, ip)` 计数，可伪造的 XFF 会让攻击者绕过限速 |
| 应用接收 multipart 上传 | 一律预签名直传，删除 multipart 配置（三轮 grilling） | 应用不写本地磁盘；签发时锁定扩展名、大小与 Content-Type；下载强制 `attachment` 防站内执行（§8.9） |
| 仅 login / refresh / logout | 补 `switch-tenant`、`safe-token`、`me`（三轮 grilling） | `/auth/me` 是菜单、权限守卫与套餐开关的唯一来源，不再由各页面自行推断（§8.7、§9） |
| 前端循环调单条接口做批量 | 批量端点：ID 列表 + `If-Match` 映射 → 逐条结果（部分成功）（三轮 grilling） | 每条独立事务、整体一次二级认证；部分成功对用户可见，不会出现"转了一圈不知道哪条失败"（§9） |
| 敏感字段只靠权限控制 | 银行账号、身份证号 AES-256-GCM 加密 + HMAC-SHA-256 检索列；成本价不加密（三轮 grilling） | plan §11 要求敏感字段加密后入库；成本价要参与运算且已由数据范围拦截器剥离（§8.8、§8.12） |
| 无密码策略 | ≥ 8 位含字母 + 数字、不强制周期更换、重置后首登改密、Argon2 按 OWASP 参数、失败 10 次锁 15 分钟（三轮 grilling） | 对齐 NIST 800-63B 与等保二级；强制周期更换诱发弱密码模式，收益为负（§8.7） |
| `audit_log` 首期不分区 | `audit_log` 首期即按年分区，保留 3 年（三轮 grilling） | 保留期只能靠 `DROP PARTITION` 实现，对只追加的留痕表 `DELETE` 既慢又违背语义；其余三张大表仍按阈值触发（§5.5） |
| 全局逻辑删除 | 取消逻辑删除：物理删除 + `audit_log` 留痕；主数据被引用只能停用（三轮 grilling） | 逻辑删除与唯一约束冲突、每条 SQL 都要带条件、RLS 之上再加一层复杂度；财务系统里"删了又出现"是事故（§5.5） |
| 租户注销即删除全部数据 | 30 天冷静期（只读 + 导出）→ 个人信息脱敏、账务数据冷归档 30 年 → 90 天内清理（三轮 grilling） | 法定会计档案义务（30 年）优先于删除请求；个人信息在冷静期后即脱敏（§8.13） |
| `main` 仅 CI 保护 | 必需 PR + CI 全绿 + ≥ 1 审批；单人开发时允许自合并，禁止直接 push（三轮 grilling） | 保留 PR 记录作为变更审计链；直接 push 会绕过 `check.sh`（§15） |
| 钉钉 + 邮件告警 | 仅邮件（SMTP），由 Grafana 发送（用户决策，三轮 grilling Q15） | 首期运维只有一人；邮件通道零额外依赖，不经应用（§8.10） |
| 用户表名 `user` | `app_user`，Java 实体仍为 `User`（M0 plan grilling） | `user` 是 PostgreSQL 保留字，不加引号每条 SQL 都会出错 |
| 单一数据库账号 | 两个角色：`erp_migrate`（表主，Flyway 用）+ `erp_app`（运行，`NOBYPASSRLS`）（M0 plan grilling） | RLS 策略对表主不生效，同账号会让数据库层兜底形同虚设；备选 `FORCE ROW LEVEL SECURITY` 容易在一条 `ALTER TABLE` 里被忘掉（§5.5） |
| AOP 环绕 `@Transactional` 设 RLS 变量 | `DataSourceTransactionManager` 子类覆写 `doBegin`（M0 plan grilling） | Spring 没有事务开始回调；`doBegin` 是唯一能保证"事务一开始就设好变量"的位置，只读事务与 `REQUIRES_NEW` 同样经过它（§8.1） |
| `@erp/shared` 构建 `dist/` | 源码直引，由两端 Vite 编译（M0 plan grilling） | 无构建步骤、无过期产物；小程序侧编译不过则退回 `tsup`（§2.4） |
| 运行中的应用导出 OpenAPI | 集成测试 `OpenApiExportTest` 导出到 `docs/api/`（M0 plan grilling） | CI 不需要跑着的应用，契约漂移检查可独立执行（§6） |
| S7 基线以本地为准 | 以 GitHub Actions `ubuntu-latest` 为基线环境（M0 plan grilling） | 本地是 Windows + WSL2，延迟被虚拟化放大且因机而异；基线要能在 M1 验收与每个里程碑末复现（§1.4） |
| P0 原型验证后丢弃重写 | S5 / S6 原型保留并演进为 M1.2 / M1.3 的实现，从第一行起符合 §5.3 约定；S7 / S8 的探针表只作测试夹具（M0 plan grilling） | 避免二次重写；代价是原型阶段就要按正式约定写代码 |
| 单人开发时自审 PR | 必需 PR + CI 全绿，审批数 0；团队 ≥ 2 人时设 ≥ 1（M0 plan grilling） | GitHub 不允许作者审批自己的 PR，「自审」不可执行（§15） |
| M0 不打 tag | M0 退出打 `v0.0.0`（M0 plan grilling） | `v<milestone>.<patch>` 规则下 M0 对应 0.x（§15） |
| 小程序留在 HBuilderX 4 线 | 改锁 5 线最新并精确固定版本号（M0 plan grilling） | 4 线一年多没有新发布；5 线 `engines.node >= 22.12.0` 覆盖 Node 24（§2.4） |
| 小程序与 Web 同用 Vite 7 | 接受 Vite 5.2.8 分叉；`pnpm.overrides` 提到 5.4 最新，不行则书面豁免（M0 plan grilling） | uni-app 的 `peerDependencies` 精确锁定 5.2.8，无法与 Web 同版（§2.4、§14 R14） |
| 小程序直接退出 pnpm workspace | 先 workspace + 根 `.npmrc` `shamefully-hoist=true`，S10 不过再成独立 pnpm 根（M0 plan grilling） | 回退路径现在就定好，验证项不必停下来等决策（§2.4） |
| S 表只有后端版本矩阵 | 新增 S10「小程序工具链」（M0 plan grilling） | 后端有 S1 守着，前端工具链却没有任何验证项，而小程序是风险最高的一段（§13） |
| 本地跑全量 `check.sh` | 本地默认跑阶段 1–10；镜像 + Trivy 与 E2E 只在 CI 跑（PR 与主干都跑 E2E，PR 不推送镜像）（M0 plan grilling） | 一个人开发，main 坏了没人兜底；M0 只有两个 E2E 用例，成本可接受（§10、§12） |
| `no-raw-color-class` 初期 `warn` | M0 起即 `error`（M0 plan grilling） | 本项目是绿地、无存量可迁，`warn` 不会被 CI 拦住（`DESIGN.md §8.3`） |
| 图形 Logo 在 M0 确定 | M0 内只定品牌名 + 文字标识，图形 Logo 在 M1.4 上线前确定（M0 plan grilling） | Logo 不阻塞任何 S 项，但 `BrandMark` 需要一个名字（`DESIGN.md §5.1`） |

---

## 3. 运行时拓扑

```mermaid
flowchart TB
  subgraph Public["公网"]
    U1["浏览器 / 小程序"]
    OPS["运维网络（出口 IP 白名单）"]
  end
  subgraph VPC["VPC（阿里云，暂定）"]
    SLB["SLB :443 / :80"]
    subgraph ECS["ECS（单台，首期）"]
      NG["Nginx（容器）<br/>TLS 终止 · 静态资源 · 反代"]
      A1["app-web-1 :8080"]
      A2["app-web-2 :8080"]
      W1["app-worker（无入口端口）"]
      MON["Prometheus + Grafana<br/>抓取 :8081 · 面板仅内网"]
    end
    subgraph DataSubnet["数据子网（托管）"]
      PG[("RDS PostgreSQL :5432<br/>仅 ECS 安全组可达")]
      RD[("Redis :6379<br/>仅 ECS 安全组可达")]
    end
    OSS[("OSS<br/>S3 兼容端点")]
  end
  U1 -->|HTTPS| SLB --> NG
  OPS -. "SSH 22 · 仅白名单出口 · 禁密码登录" .-> ECS
  NG --> A1
  NG --> A2
  A1 --> PG
  A1 --> RD
  A2 --> PG
  A2 --> RD
  W1 --> PG
  W1 --> RD
  A1 --> OSS
  W1 --> OSS
  MON -. "抓取 /actuator/prometheus" .-> A1
  MON -. "抓取 /actuator/prometheus" .-> A2
  U1 -. "预签名 URL 直传 / 下载（15 min）" .-> OSS
```

| 项 | 规则 |
|---|---|
| 主机 | **首期单台 ECS**（用户决策，三轮 grilling）：Nginx、web ×2、worker、Prometheus / Grafana 全部为该主机上的 Compose 服务；数据库、Redis、OSS 用托管服务，有状态数据不在主机上。两个 web 容器是为了滚动发布不中断，不是为了高可用（§14 R13） |
| 端口暴露 | 公网只开 SLB 的 80 / 443；应用 8080、管理端口 8081、数据库 5432、Redis 6379 一律不对公网；worker 无入口端口；**SSH 22 仅对运维出口 IP 放行（安全组），禁密码登录、只用密钥**（三轮 grilling） |
| 反向代理 | Nginx 承载 `web/` 静态资源；`/api/v1/**`、`/open/v1/**` 反代到 web 实例；Nginx **覆写** `X-Forwarded-For` / `X-Forwarded-Proto`（不透传客户端自带的 XFF），应用只信任 Nginx 所在内网网段（§5.4）；`/healthz` 对 SLB 健康检查开放，只返回存活；`/actuator/**` 不经 Nginx 暴露，只在管理端口 8081 供本机 Prometheus 抓取 |
| 双端点 | 对象存储走预签名 URL：浏览器 / 小程序凭预签名 URL **直传** OSS，不经过应用；下载同理，15 分钟过期；应用只签发与登记哈希（§8.9） |
| 小程序 | 微信要求 HTTPS 与已备案域名，统一走 SLB 域名；P1 以账号密码登录，微信登录（`code2session`）随适配器在 P2 接入 |
| 配置与密钥 | 全部经环境变量注入（§5.4）；生产由云 Secret Manager 渲染为 `.env`，不入仓库 |
| 可观测 | 每实例在管理端口暴露 `/actuator/prometheus` 与 `/actuator/health`；日志以 JSON 写到标准输出，由日志服务采集；Prometheus / Grafana 与应用同机，Grafana 面板只绑定内网，经 SSH 隧道访问 |

---

## 4. 仓库目录结构

单仓（monorepo），后端 Maven 多模块 + 前端 pnpm workspace（`web`、`miniapp`、`packages/*`）：

```
/
├── README.md                  # 仓库说明：布局、开发命令、文档权威顺序（M0 创建）
├── DESIGN.md                  # 设计令牌、组件准入、壳层布局、页面范式（已建立）
├── plan.md                    # 产品与技术计划（已有）
├── dev-landing.md             # 本文
├── m0-plan.md                 # M0 执行计划：§13「M0 工程」与 S1–S10 的任务级展开（权威在本文之下）
├── pnpm-workspace.yaml        # 前端 workspace：web、miniapp、packages/*（M0 创建）
├── .npmrc                     # shamefully-hoist=true（uni-app 在 pnpm 严格模式下的要求，§2.4；M0 创建）
├── .gitleaks.toml             # 密钥扫描规则（M0 创建）
├── .githooks/                 # pre-commit：gitleaks；经 scripts/install-hooks.sh 启用（M0 创建）
├── renovate.json              # 依赖更新：每周自动 PR，check.sh 通过才可合并（§2.6；M0 创建）
├── backend/                   # Spring Boot 模块化单体（Maven 多模块）
│   ├── pom.xml                # erp-parent
│   ├── app/  platform/  masterdata/  supplychain/  arap/  accounting/
│   └── Dockerfile
├── web/                       # React 管理端（@erp/web）
│   └── Dockerfile  nginx.conf
├── miniapp/                   # uni-app 小程序（@erp/miniapp；不上传镜像，产物上传微信）
├── packages/                  # workspace 包：shared（@erp/shared：OpenAPI 类型、格式化、文案、校验 schema，纯 TS）
│   └── eslint-plugin-erp/     # 三条自定义 ESLint 规则的双端实现
├── deploy/
│   ├── compose/               # docker-compose.dev.yml（本地 PG/Redis/MinIO）、docker-compose.e2e.yml（CI 内完整栈）、docker-compose.prod.yml（单台 ECS：nginx、web ×2、worker、prometheus、grafana）、.env.example
│   ├── grafana/               # 告警规则与 SMTP 联系点的 provisioning 文件（进仓库）
│   └── k8s/                   # P2 后迁 K8s 时的 manifests（预留目录，首期为空）
├── docs/
│   ├── api/                   # OpenAPI JSON（admin / open 分组），CI 校验与代码一致
│   ├── ui-ux/                 # 页面级设计规格与示例图（按 DESIGN.md 产出）
│   └── ops/                   # 备份恢复、重建、升级、回滚、告警 runbook
├── scripts/
│   ├── lib.sh  check.sh  dev-infra.sh  dev-server.sh  dev-web.sh  gen-api-types.sh  e2e.sh  install-hooks.sh
│   └── deploy.sh  bootstrap.sh   # 发布（人从运维网络执行）与单机重建；CI 不调用这两个脚本
└── .github/
    ├── workflows/ci.yml              # 只调用 ./scripts/check.sh；主干构建并推送镜像，不持主机凭据
    └── pull_request_template.md      # 含 DESIGN.md §8.5 的六项前端自检（M0 创建）
```

---

## 5. 后端工程结构

### 5.1 模块划分与依赖规则

```mermaid
flowchart TB
  APP["app<br/>启动与装配<br/>（唯一可依赖全部模块）"]
  PLATFORM["platform<br/>OPEN"]
  MASTER["masterdata"]
  SUPPLY["supplychain"]
  ARAP["arap"]
  ACCT["accounting"]
  APP --> PLATFORM
  APP --> MASTER
  APP --> SUPPLY
  APP --> ARAP
  APP --> ACCT
  MASTER --> PLATFORM
  SUPPLY --> PLATFORM
  SUPPLY --> MASTER
  ARAP --> PLATFORM
  ARAP --> MASTER
  ARAP --> SUPPLY
  ACCT --> PLATFORM
  ACCT --> MASTER
  ACCT --> SUPPLY
  ACCT --> ARAP
  SUPPLY -. "BillApproved / BillUnapproved / PeriodBlocked 事件" .-> ACCT
  ARAP -. "ReceiptApproved / PaymentApproved 事件" .-> ACCT
  ACCT -. "PeriodClosed / PeriodReopened 事件" .-> SUPPLY
```

| 模块 | 职责 | 对应 plan |
|---|---|---|
| `platform`（OPEN） | 租户上下文与 RLS、Spring Security 装配之外的公共 SPI（令牌版本过滤器、二级认证）、数据范围拦截器、审计、消息、附件、审批流、打印模板、套餐开关与用量限额、自定义字段元数据、`job_run`、事件基础设施 | §6.1、§6.7、§6.8、§6.11 |
| `masterdata` | 组织 / 账套 / 科目 / 辅助核算项、部门 / 职员、客户 / 供应商、商品 / 批次策略 / 单位、仓库、税率表、结算方式、价格策略（统一价 / 等级价 / 特价）、信用策略 | §6.2 |
| `supplychain` | 单据引擎与单据转换、采购、销售、库存事务与预留、赠品行与折扣、批次、成本（移动加权 / 月末一次加权）、暂估 | §6.3、§6.5、§7.1 |
| `arap` | 应收应付（出入库即挂账）、收付款、预收预付、核销、账龄、信用校验 | §7.2、Q1 |
| `accounting` | 凭证规则引擎、滚动凭证与日终定稿、凭证复核 / 红冲、科目余额表固化、期末结转 / 跨年结转、结账编排与结账检查、账簿、三大报表、经营报表取数 | §6.4、§6.6、§7.3、Q2 |
| `app` | 启动类、`SecurityFilterChain`、MyBatis-Plus 拦截器链、Jackson / OpenAPI 配置、`@Scheduled` 入口（薄封装，调用各模块根包 Service） | — |

**依赖方向**：只允许图中实线方向。`platform` 不依赖任何业务模块；`masterdata` 只依赖 `platform`；业务模块之间按 DAG；`app` 是唯一可以依赖全部模块的地方。

**反向通信**：只允许两种方式——① 领域事件（Spring Modulith 事件发布注册表，持久化到 `event_publication` 表，至少一次投递，消费者按事件 id + 业务键幂等）；② `platform` 中声明的 SPI 接口由下游模块实现、上游模块调用。禁止任何循环依赖。

**公共 vs 内部**：每个模块的**根包**是公共 API——Service 接口、DTO `record`、事件 `record`；`internal.*` 子包（领域、仓储、服务实现、控制器）对其他模块完全不可见。Spring Modulith 默认只导出模块根包（及标注 `@NamedInterface` 的包），与此一致。

**CI 强制**：每个模块的 `package-info.java` 标注 `@ApplicationModule(allowedDependencies = {...})`；`app` 中 `ModuleStructureTest` 调用 `ApplicationModules.of(ErpApplication.class).verify()`，任何违规依赖、跨模块访问 `internal`、循环依赖都会使 `./scripts/check.sh` 失败。ArchUnit 补充两条 Modulith 覆盖不到的规则：Mapper 的自定义 SQL 必须带 `@DataScope` 或 `@TenantBypass(reason=...)` 注解；`@RestController` 只能出现在 `internal.web`。

### 5.2 包结构

```
backend/
├── pom.xml                                   # erp-parent：dependencyManagement、插件管理、统一版本
├── platform/                                 # OPEN 模块
│   └── src/main/java/com/manage/erp/platform/
│       ├── package-info.java                 # @ApplicationModule（OPEN，无 allowedDependencies 限制）
│       ├── tenancy/      TenantContext · TenantLineHandler · RlsDataSourceTransactionManager
│       ├── security/     TokenVersionFilter · SafeAuth（二级认证）· 路径匹配常量
│       ├── datascope/    DataPermissionHandler · @DataScope · @TenantBypass
│       ├── audit/  message/  attachment/  approval/  print/  quota/  customfield/  job/  events/
│       ├── crypto/        FieldCipher · FieldHash · @Encrypted TypeHandler（§8.12）
│       └── internal/                        # 实现细节，业务模块不可引用
├── masterdata/
│   └── src/main/java/com/manage/erp/masterdata/
│       ├── package-info.java                 # allowedDependencies = {"platform"}
│       ├── AccountSetService.java  ItemService.java  CustomerService.java  ...   # 根包 = 公共 API
│       ├── dto/                              # 公共 record（@NamedInterface）
│       ├── events/                           # AccountSetEnabled 等（@NamedInterface）
│       └── internal/
│           ├── domain/     # 实体、领域服务、值对象（纯 Java，无 Spring Web / MyBatis 注解）
│           ├── repo/       # MyBatis-Plus Mapper、Repository 实现
│           ├── service/    # Service 实现；@Transactional 只写在这里
│           └── web/        # @RestController，薄层，只做参数校验与委托
├── supplychain/                              # 子域：purchase / sales / inventory / pricing / costing，结构同上
├── arap/                                     # 结构同上
├── accounting/                               # 子域：voucher / rule / period / ledger / report，结构同上
└── app/
    ├── pom.xml                               # 依赖全部模块；打包为可执行 jar
    └── src/
        ├── main/java/com/manage/erp/app/
        │   ├── ErpApplication.java
        │   ├── config/                       # SecurityFilterChain · MybatisPlusInterceptor · Jackson · OpenAPI 分组
        │   └── job/                          # @Scheduled 入口（仅 APP_ROLE=worker 时生效），薄封装
        ├── main/resources/
        │   ├── application.yml  application-web.yml  application-worker.yml
        │   └── db/migration/                 # Flyway，全仓库唯一迁移目录
        └── test/java/com/manage/erp/app/
            └── ModuleStructureTest.java      # ApplicationModules.verify()
```

> groupId `com.manage.erp`，根包 `com.manage.erp`（用户决策）；全部模块与包名一次性对齐，建仓后不再更改。

### 5.3 模块内部约定

| 子包 / 关注点 | 规则 |
|---|---|
| `internal.domain` | 纯 Java：实体、领域服务、值对象。禁止 Spring Web、MyBatis、Jackson 注解；金额与数量一律 `BigDecimal` |
| `internal.repo` | MyBatis-Plus `BaseMapper<X>` + `Repository` 实现；复杂 SQL 用 XML 或 `@Select`，禁止 `${}` |
| `internal.service` | 唯一允许 `@Transactional` 的层；一个用例一个方法；先改聚合根，再发布事件 |
| `internal.web` | 只做参数校验、调用根包 Service、组装响应；禁止业务规则；返回统一信封 |
| 根包 | 只放 Service 接口、`record` DTO、事件 `record`、常量；禁止实现类 |
| 事件 | 一律 `record`，字段含 `tenantId`、`eventId`（ULID）、`occurredAt`；消费者必须幂等 |
| 金额 | 统一经 `Money` 工具：`scale` 取自账套本位币精度，`RoundingMode.HALF_UP`；禁止 `double` / `float` 参与金额运算 |
| 时间 | 数据库与领域用 `Instant` / `LocalDate`；业务日期用 `LocalDate`；JVM 默认时区固定 `Asia/Shanghai`；禁止 `java.util.Date` |
| 注入 | 构造器注入 + `final` 字段；禁止字段注入 |
| 日志 | SLF4J；禁止 `System.out`；禁止打印整对象；金额与个人信息不打日志 |
| MDC | 每个请求与任务携带 `traceId`、`tenantId`、`userId`、`billId`（有则带）；异步与定时任务用 `TaskDecorator` 复制 |
| 异常 | 业务规则违反抛 `BusinessRuleException(code)` → 422；找不到 → 404；并发冲突 → 409；禁止用异常做流程控制 |
| 命名 | 接口 `XxxService`、实现 `XxxServiceImpl`（只在 `internal`）、DTO `XxxDto`、事件 `XxxEvent`、Mapper `XxxMapper` |

### 5.4 配置结构

`application.yml` 骨架（所有密钥与可调限额均为环境变量占位）：

```yaml
server:
  forward-headers-strategy: native            # 由 Tomcat 解析反向代理头，只信任下面的代理（三轮 grilling）
  tomcat.remoteip.trusted-proxies: ${TRUSTED_PROXIES:172.20.0.0/16}   # 只填 Nginx 容器所在网段，绝不写 0.0.0.0/0

spring:
  application.name: erp
  profiles.default: web
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:erp}
    username: ${DB_USER}                  # web / worker 恒为运行账号 erp_app；APP_ROLE=migrate 时由 deploy.sh 注入 erp_migrate（§5.5）
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: ${DB_POOL_MAX:20}
      minimum-idle: ${DB_POOL_MIN:2}
      connection-init-sql: SET TIME ZONE 'Asia/Shanghai'
  flyway:
    enabled: ${FLYWAY_ENABLED:true}          # 生产 web / worker 置 false；迁移由 APP_ROLE=migrate 的一次性容器执行（§5.5、§11）
    locations: classpath:db/migration
    out-of-order: false
  batch.jdbc.initialize-schema: never
  tasks.scheduling.pool.size: ${SCHED_POOL:4}
  # 不配置 servlet.multipart：应用不接收文件上传，一律预签名直传（§8.9）

mybatis-plus:
  mapper-locations: classpath*:mapper/**/*.xml
  global-config.db-config:
    id-type: input            # ID 由应用侧生成 ULID；不配置 logic-delete-field——不使用逻辑删除（§5.5）

management:                                  # 顶层键：管理端口独立于业务端口，只在内网可达
  server.port: ${MANAGEMENT_PORT:8081}
  endpoints.web.exposure.include: health,info,prometheus   # 不含 quartz：首期无 Quartz（plan D17）
  metrics.tags.application: ${APP_NAME:erp}

app:
  role: ${APP_ROLE:web}                       # web | worker | migrate（一次性容器：只跑 Flyway 后退出）
  tenant:
    rls-enabled: ${RLS_ENABLED:true}
    ignore-tables: tenant,flyway_schema_history,event_publication,shedlock
  security:
    jwt.issuer: ${JWT_ISSUER:erp}
    jwt.public-key: ${JWT_PUBLIC_KEY_PEM}
    jwt.private-key: ${JWT_PRIVATE_KEY_PEM}
    jwt.access-ttl: ${JWT_ACCESS_TTL:30m}
    jwt.refresh-ttl: ${JWT_REFRESH_TTL:30d}
    safe-auth.ttl: ${SAFE_AUTH_TTL:5m}
    login.max-failures: ${LOGIN_MAX_FAILURES:10}
    login.lock-ttl: ${LOGIN_LOCK_TTL:15m}     # 同一账号连续失败达上限后的锁定时长（§8.7）
    password.min-length: ${PASSWORD_MIN_LENGTH:8}
    field-key: ${APP_FIELD_KEY}               # 敏感字段 AES-256-GCM 主密钥（base64，32 字节；§8.12）
  queue.max-retries: ${QUEUE_MAX_RETRIES:5}   # 异步任务重试上限，超过进入 dead
  quota.defaults: ${QUOTA_DEFAULTS:{"attachmentMb":512,"smsPerMonth":100,"ocrPerMonth":500,"exportsPerDay":50}}
  storage:
    endpoint: ${OSS_ENDPOINT}
    bucket: ${OSS_BUCKET}
    access-key: ${OSS_ACCESS_KEY}
    secret-key: ${OSS_SECRET_KEY}
    presign-ttl: ${OSS_PRESIGN_TTL:15m}
    allowed-extensions: ${UPLOAD_ALLOWED_EXT:xls,xlsx,csv,pdf,jpg,jpeg,png,webp,doc,docx}
    max-size: ${UPLOAD_MAX_SIZE:50MB}         # 签发预签名时的上限，不经过应用（§8.9）
  redis:
    mode: ${REDIS_MODE:single}
    address: ${REDIS_ADDRESS:redis://localhost:6379}
```

`application-worker.yml` 关闭 Web 服务器（`spring.main.web-application-type: none`）并开启调度；`application-web.yml` 开启 MVC、关闭 `@Scheduled`（`app.role=web` 时 `@Scheduled` bean 不装配）；`APP_ROLE=migrate` 时只装配 Flyway，迁移完成即退出（不启 Web、不启调度、不开管理端口），并由 `deploy.sh` 把 `DB_MIGRATE_USER` / `DB_MIGRATE_PASSWORD` 注入为 `DB_USER` / `DB_PASSWORD`——运行实例永远以 `erp_app` 连接（§5.5）；同域部署不配置 CORS（Web 与 `/api/v1` 同源，小程序请求头由微信客户端携带，不受浏览器同源策略约束）。

### 5.5 数据库约定

| 项 | 约定 |
|---|---|
| 主键 | `varchar(26)` ULID，应用侧生成（`Ids.next()`），按时间有序、无中心分配、迁移友好 |
| 租户列 | 所有业务表含 `tenant_id varchar(26) not null`；所有索引（含唯一约束）以 `tenant_id` 为首列；RLS 策略按 `app.tenant_id` 过滤（plan §6.1） |
| 数据库角色 | **两个角色**（M0 plan grilling）：`erp_migrate` 拥有全部表（Flyway 容器用），`erp_app` 运行应用（`NOBYPASSRLS`，只有 DML 与序列权限）。PostgreSQL 的 RLS 策略对表主不生效，应用若用表主账号连接，数据库层兜底会形同虚设且不报任何错；不采用同账号 + `FORCE ROW LEVEL SECURITY`，因为它容易在一条 `ALTER TABLE` 里被忘掉。本地 dev compose 与生产 RDS 各建这两个账号 |
| 时间 | 全系统固定 `Asia/Shanghai`（无夏令时，恒为 +08:00）：`timestamptz` 列 + 数据库会话时区 `Asia/Shanghai` + JVM 默认时区 `Asia/Shanghai`；`created_at` / `updated_at` 由 MetaObjectHandler 填充；业务日期用 `date`，按北京日期 |
| 金额 / 数量 | `numeric(18,4)`；税率 `numeric(9,6)` |
| JSON 列 | `jsonb`，只用于：自定义字段 `custom_fields`、辅助核算维度、规则定义、审批节点定义；热查询字段不进 JSONB，单独成列并建索引；需要按 JSONB 内字段过滤时建表达式索引或生成列 |
| 乐观锁 | 可变聚合（单据、规则、主数据）含 `version int not null default 0`；`@Version`；API 以 `ETag` / `If-Match` 暴露 |
| 不可变版本表 | 科目模板、税率表、凭证规则发布版本、套餐定义：只追加，不更新、不删除；以 `valid_from` / `valid_to` 表达生效期 |
| 审计 | 业务表统一含 `created_by` / `updated_by`；`audit_log` 只追加，**首期即按年分区**（三轮 grilling；保留 3 年，到期按分区 `DROP PARTITION`） |
| 分区 | **首期不分区**（用户决策，grilling Q3）。阈值：`bill_line`、`inventory_txn`、`voucher_entry` 中任一表超过 5,000 万行或 20 GB 时，再按创建时间做 RANGE 年分区；届时以"新建分区父表 + 分批迁移"改造，ULID 的时间有序性支持按范围批量迁移；见 §14 R11。唯一例外是 `audit_log`（见上行） |
| 删除 | **不使用逻辑删除**（三轮 grilling）：删除一律物理删除，由 `audit_log` 记录操作者、时间与被删行的关键字段快照；主数据（客户、供应商、商品、科目、仓库、职员）被任何单据或余额引用后只能停用，删除请求返回 422 `ERR-BUSINESS_RULE`；已审核单据与已复核凭证不可删除，只能反审核 / 作废 / 红冲（plan §6.3、§6.6） |
| 敏感字段 | `supplier.bank_account_no`、`customer.bank_account_no`、`employee.id_card_no` 存 AES-256-GCM 密文列，另存 `*_hash`（HMAC-SHA-256，用于精确查找与去重）；密钥经 `APP_FIELD_KEY` 注入，轮换由后台任务分批重加密（§8.12）。**成本价不加密**——它要参与运算，可见性由数据范围拦截器控制（§8.8） |
| 保留期 | `audit_log` 3 年；应用日志（SLS）180 天；导出文件 7 天；凭证与账簿 30 年（法定会计档案）；租户注销后的数据处置见 §8.13 |
| 迁移 | Flyway，文件名 `V{yyyyMMddHHmm}__{slug}.sql`（时间戳版本，避免并行分支冲突）；**已执行文件不可修改**，只能追加；`out-of-order=false`；重复性数据（科目模板等）用 `R__*.sql`。本地开发启动时自动迁移；**生产禁用启动迁移**（`prod` profile `FLYWAY_ENABLED=false`），由部署流程中以应用镜像、`APP_ROLE=migrate` 启动的一次性容器执行 Flyway（不用官方 flyway 镜像，保证版本与应用一致；三轮 grilling），成功后才滚动发布（用户决策，grilling Q7） |
| 字符集 | `UTF8`，排序规则 `C`（性能），需要语言排序的字段另设 `collate "zh_CN"` |

---

## 6. 前端工程结构

**引导策略**：干净初始化（Vite + React + TS 模板），不复制任何既有 shell；shadcn/ui 以 CLI 加入、组件源码进仓库，`components.json` 别名固定为 `@/shared/components/ui`、`@/shared/lib/utils`，样式入口 `src/styles/index.css`；`DESIGN.md`（项目专属版，已建立）为设计唯一真相；M0 按其 §2 把令牌落到 `web/src/styles/` 与 `miniapp/src/styles/tokens.scss`，页面级规格按 `DESIGN.md` 产出。

```
web/src/
├── app/                      # 启动、路由装配、全局 Provider（QueryClient、Toast）与会话 Store（Zustand）
│   ├── main.tsx  router.tsx  providers.tsx
│   └── shell/                # AppShell：侧栏 + 顶栏 + 面包屑；页面标题由壳层持有
├── shared/
│   ├── api/                  # openapi-fetch 客户端、错误映射；schema.d.ts 在 @erp/shared
│   ├── components/           # 跨 feature 的通用组件（ui/ 为 shadcn/ui，patterns/ 为模式组件）
│   ├── hooks/                # useTenant、usePermission、useOptimisticMutation（ETag）
│   └── lib/  config/  utils/ # 仅 Web 用的工具；格式化、时间、文案在 @erp/shared
├── features/
│   ├── auth/                 # 登录、租户切换、二级认证
│   ├── dashboard/            # 工作台（P1 极简版，plan Q34）
│   ├── masterdata/  purchase/  sales/  inventory/  arap/  accounting/  reports/  system/
│   │   └── <feature>/
│   │       ├── api/          # 本 feature 的查询与变更（TanStack Query hooks）
│   │       ├── components/
│   │       ├── pages/        # 路由页面（.tsx）；JSX 中不得出现 h1–h6
│   │       ├── routes.tsx    # 本 feature 的路由片段，由 app/router.tsx 聚合
│   │       └── utils/  types/
└── styles/                   # Tailwind 与设计令牌入口（index.css、tokens.css）
```

| 关注点 | 规则 |
|---|---|
| 路由与壳层 | 页面只负责内容区；标题、面包屑、返回由 `AppShell` 持有；feature 内 `routes.tsx` 聚合到 `app/router.tsx` |
| 状态分工 | 服务端状态只走 TanStack Query（缓存键强制包含 `tenantId`，切换租户即清空缓存）；Zustand 只放会话、当前租户、UI 偏好 |
| 契约类型 | `scripts/gen-api-types.sh`：先由集成测试 `OpenApiExportTest` 把 OpenAPI 导出到 `docs/api/`（CI 不需要运行中的应用，M0 plan grilling）→ `openapi-typescript` 生成到 `packages/shared/src/api/schema.d.ts`，Web 与小程序共用一份；任何手写 DTO 与之重复即违规 |
| 共享代码边界 | `@erp/shared` 是依赖图的叶子：可被任何层引用，不得引用 `web/`、`miniapp/` 或任何框架包（React、Vue）；由 ESLint 内置 `no-restricted-imports` 守护（`DESIGN.md §7.1`）。两端共用的格式化、时间、文案、校验 schema 放这里，仅 Web 用的放 `web/src/shared` |
| 设计守护 | 根 `DESIGN.md` 定义语义色令牌、字号层级、组件准入规则、壳层布局，以及 React 工程范式（依赖方向、数据流、路由 `handle`、组件规则，见其 §7）；`web/` 与 `miniapp/` 共用同一令牌表 |
| 自定义 ESLint 规则（CI 强制） | `packages/eslint-plugin-erp` 双端实现（Web 的 TSX 与小程序的 `.vue`），同一规则名与报错文案：`no-raw-color-class`：`className` 内禁止裸 `bg-[#xxxxxx]` 与调色板类名，只允许语义令牌类（小程序无 Tailwind，裸色值改由 stylelint `color-no-hex` 承担）；`no-page-heading`：`features/**/pages` 的 JSX 内禁止 `<h1>`–`<h6>`；`no-direct-fetch`：禁止直接调用 `fetch` / `axios`（小程序侧为 `uni.request` / `uni.uploadFile`），只能用 `shared/api` 客户端 |
| 金额展示 | API 金额为十进制字符串，前端用 `decimal.js` 格式化，不经 `Number()`；时间一律经 `@erp/shared` 的 `datetime.ts`（dayjs + `utc` / `timezone` 插件）固定 `Asia/Shanghai` |
| 国际化 | 首期仅 zh-CN，文案集中到 `@erp/shared` 的 `messages.ts`（键名 `模块.页面.动作`），为 P4 多语言留口 |
| 打印 | 服务端 Thymeleaf 渲染 HTML，前端带 bearer 取回后注入 `<iframe srcDoc>`（`PrintPreviewDialog`）；P1 固定模板覆盖全部业务单据类型、凭证、三大报表、往来对账单；账簿（总账 / 明细账 / 科目余额表）以导出 Excel 代替 |
| 主题 | 深色模式进 P1（plan V0.15）：Web 端浅 / 深 / 跟随系统三态，`<html class="dark">` 切换，默认跟随系统，选择经 Zustand `persist` 存 localStorage；浅 / 深两套 Token 均在 M0 落地，`no-raw-color-class` 守护无硬编码亮色（`DESIGN.md §2.2、§7.6`） |

`miniapp/` 与 `web/` 目录同构（`app / shared / features`），首期只含 `auth` 与 `dashboard` 两个 feature 的最小实现；API 客户端为 openapi-fetch + `uni.request` 适配，共享代码经 `@erp/shared`；登录为账号密码，微信登录只保留接口与桩；开启 `darkmode: true` 跟随系统深色，Token 值与 Web 深色一致，不提供手动切换；lint 为 `eslint-plugin-vue` + `@erp/eslint-plugin-erp` + stylelint（`color-no-hex`）。

---

## 7. 独立辅助服务工程结构

首期没有独立服务，但后台执行器以**同镜像、不同角色**运行：

| 项 | 约定 |
|---|---|
| 启动 | `APP_ROLE=worker` + `--spring.profiles.active=worker`：无 Web 服务器、不注册到负载均衡、不暴露端口 |
| 内容 | `app/job/` 下全部 `@Scheduled` 入口；Spring Batch 作业；Redisson 队列消费者。Spring Batch 元数据表（`BATCH_*`）由 Flyway 迁移引入（复制官方 `schema-postgresql.sql`），`initialize-schema=never` |
| 队列真相 | 异步任务（导入导出、识别、对账）的真相在 PostgreSQL `job` 表——状态机 `queued → running → succeeded / failed → dead`，记录重试次数（上限 `app.queue.max-retries`）；Redisson 只负责唤醒与延迟投递，不是真相来源；worker 启动时扫描 `job` 表补回 `queued` 与超时的 `running` 任务；`job_run` 只记录定时任务（用户决策，grilling Q6，详见 §8.11） |
| 契约 | 与 web 实例共享同一 jar、同一配置骨架、同一数据库；任务体只调用各模块根包 Service，不复制业务逻辑 |
| 多实例 | 首期 1 个 worker；扩到多实例时由 ShedLock（定时）与 Redisson 队列（异步）保证不重复执行 |
| 内存 | `-XX:MaxRAMPercentage=75`；Spring Batch 读写 chunk 固定 1000 行；导入文件上限 50 MB（plan §5.4） |
| 生命周期 | 优雅停机：等待进行中的任务完成（最长 `app.worker.shutdown-grace=60s`），未完成任务由幂等补齐逻辑接管 |

---

## 8. 关键技术实现要点

### 8.1 租户上下文与 RLS

- `TenantContext` 存 `ThreadLocal`；`TenantContextFilter` 从 JWT claim 解析 `tenantId / userId / orgId / accountSetId` 写入；`TaskDecorator` 与 Modulith 事件监听器在执行前复制上下文。
- MyBatis-Plus `TenantLineInnerInterceptor` 对所有 `tenant_id` 表自动追加条件；`RLS_ENABLED` 时 `RlsDataSourceTransactionManager`（`DataSourceTransactionManager` 子类，覆写 `doBegin`）在事务开始时于绑定的连接执行 `SET LOCAL app.tenant_id`，PostgreSQL 策略据此过滤。选 `doBegin` 是因为 Spring 没有事务开始回调，而只读事务与 `REQUIRES_NEW` 同样经过它（M0 plan grilling）。**所有数据访问都必须在事务内**（只读用 `@Transactional(readOnly = true)`），否则 RLS 变量为空将被策略拒绝——这是有意的失败关闭。
- 数据库账号恒为运行角色 `erp_app`（`NOBYPASSRLS`），表主是 `erp_migrate`——RLS 策略对表主不生效，用表主账号连接会让本节的兜底全部失效（§5.5）。
- `platform` 维护的 exempt 表（`tenant`、`flyway_schema_history`、`event_publication`、`shedlock`）不建 RLS 策略。
- 定时任务：任务参数携带 `tenantId`（或按租户迭代），执行前显式设置上下文；忘记设置的后果是该任务看不到任何数据，而非越权。

### 8.2 单据审核的原子性与事件

`BillService.approve(billId)` 在**一个事务**内：状态机校验 → 期间校验（按业务日期）→ `BillLink` 反写 → 库存事务（出入库类）→ 往来款（出入库即挂账，plan Q1）→ 写 `event_publication`。事务提交后由 Modulith 投递 `BillApproved`，`accounting` 消费并生成凭证（独立事务）。凭证生成的幂等键为 `(event_id)`，`voucher_entry_source` 上有唯一约束。

批量操作（三轮 grilling）不另写一套服务：`BillBatchService` 对请求中的每个 `(id, ifMatch)` **逐条调用同一个** `approve`，每条独立事务，任一条失败只记入该条结果、不影响其他条；整体在入口做一次二级认证，不在循环内重复校验。契约见 §9「批量操作」。

### 8.3 滚动凭证与日终定稿

- 合并键 `merge_key = account_set_id + biz_date + bill_type + partner_id`（“当日”= 北京日期）；`accounting` 收到事件后 `pg_advisory_xact_lock(hashtext(merge_key))`，然后 upsert 当日滚动凭证并追加分录。
- `VoucherFinalizeJob`（每日 00:30 北京时间）扫描"存在未定稿滚动凭证且业务日期早于今天"的全部账套，置为已定稿；同时兜底扫描更早日期——这是补齐式扫描，停机漏跑自然追上。
- 反审核：凭证未复核 → 删除该单据对应的分录行并重算凭证余额；已复核 → 生成只含该单据金额的红冲分录；已结账 → 拒绝（plan Q3、Q19）。

### 8.4 科目余额固化与报表取数

- 总账结账时写入 `account_balance`（账套 × 期间 × 科目 × 辅助核算组合）。
- 报表 = 已结账期间的固化余额 ∪ 未结账期间从 `voucher_entry` 实时聚合；年初数 = 上年最后一期期末。
- 结果按 `(tenant, accountSet, report, period, params)` 在 Redis 缓存 60 s，任何凭证变更主动失效。
- 下钻链路：报表行 → 科目发生额 → 凭证列表（经 `voucher_entry_source`）→ 单据列表。

### 8.5 成本与库存

- 移动加权：出库审核时 `SELECT … FOR UPDATE` 锁 `(tenant_id, item_id)` 的成本行，再计算；批次只追溯，不分批计价（plan Q22）。
- 月末一次加权：期末任务按物料重算并回填出库成本。
- 负库存：默认禁止（`BusinessRuleException(NEGATIVE_STOCK)` → 422）；账套参数开启时按最近入库成本计价，不追溯（plan Q20）。
- 余额表 `inventory_balance` 增量维护，每日校验任务重算比对，差异告警。

### 8.6 外部适配器（P2 实装，首期定义契约）

`platform.events` 旁的 `platform.adapters` 定义 `ExternalAdapter<Req, Res>`（kind、capabilities、invoke）；实现类按 `kind` 注册为 bean；调用前校验租户用量限额；失败指数退避（1 / 4 / 16 min，最多 5 次）后转人工；外部不可用时核心记账链路不受影响。P1 无真实适配器：短信与微信登录适配器只保留接口与 WireMock 桩（plan §11），契约、注册表、限额校验与测试基座在 M0 建立，真实接入在 P2。

### 8.7 认证与会话

- P1 登录方式只有账号密码（一个 `AuthenticationProvider`）；短信验证码登录与微信登录的 `AuthenticationProvider` 及对应适配器只定义接口，P2 实装。租户注册与邀请成员不依赖短信——激活链接由管理员复制转交。
- JWT 自签发（RS256，密钥对由环境变量注入），资源服务器校验；claim：`sub`、`tid`（租户）、`org`、`ver`（令牌版本）、`authorities`。
- `TokenVersionFilter` 在 `BearerTokenAuthenticationFilter` 之后比对 `app_user.token_version`（Redis 缓存，变更即失效）。
- 令牌生命周期（用户决策，grilling Q5；存放方式为二轮 grilling）：access JWT 30 min + refresh token 30 天；refresh token 以哈希存 Redis，每次刷新即轮换（旧 token 立即失效），并随 `app_user.token_version` 一同失效。**Web**：access token 只存内存；refresh token 放 `httpOnly` + `Secure` + `SameSite=Strict` cookie，`Path=/api/v1/auth`（`local` / `e2e` profile 不加 `Secure`）；多标签页用 Web Locks API 串行化刷新，后端对刚轮换的旧 refresh token 给 30 s 宽限期兜底（仅一次）。**小程序**无 cookie：refresh token 存本地存储（`uni.setStorageSync`），经请求体发送，access token 只存内存。
- 二级认证：敏感操作要求 `X-Safe-Token`（重新输入密码换取，`POST /api/v1/auth/safe-token`，Redis 存 5 min），`@PreAuthorize("… and @safeAuth.verified()")`；批量操作整体只验一次（§8.2）。
- 租户切换与会话信息（三轮 grilling）：`POST /api/v1/auth/switch-tenant` 以当前 refresh token 换发目标租户的 access / refresh（用户须是该租户成员）；前端只经 `GET /api/v1/auth/me` 取用户、权限点、套餐开关与可切换租户列表——菜单、路由守卫（`handle.permission` / `handle.planFeature`，`DESIGN.md §7.5`）都从这一份状态派生，不在页面里另行推断。
- 密码策略（三轮 grilling，plan §11）：至少 8 位且同时含字母与数字；不强制周期更换；管理员重置后首次登录必须改密（`app_user.must_change_password`）；改密、重置都递增 `app_user.token_version` 使旧会话失效。哈希用 `Argon2PasswordEncoder`，参数按 OWASP 当前推荐，以 CI runner（与 ECS 同为 x86 Linux）实测后锁定并记录单次哈希耗时，M1.4 在真实 ECS 上复核（M0 plan grilling）。
- 登录失败限速：Redis 计数 `(account, ip)`，超限 429；**同一账号**连续失败达 `app.security.login.max-failures`（10）次锁定 `lock-ttl`（15 min），按账号维度独立于 IP 维度。IP 取自 `RemoteIpValve` 解析后的地址，只信任 `TRUSTED_PROXIES` 中的代理（§5.4），攻击者伪造 XFF 无法重置计数。

### 8.8 数据范围拦截器

`DataPermissionHandler` 从 `SecurityContext` 读取当前用户的数据范围（全部 / 本部门 / 本人 / 指定仓库），对带 `@DataScope` 注解的 Mapper 方法注入 `WHERE` 条件；销售员角色强制附加 `hide_cost = true`，由字段级序列化器剥离成本与毛利字段（plan Q15）。

### 8.9 对象存储与附件

应用**不接收 multipart**（三轮 grilling）：浏览器 / 小程序先 `POST /api/v1/attachments/presign`（文件名、大小、Content-Type）→ 服务端校验扩展名白名单（`app.storage.allowed-extensions`）与大小上限（`max-size`）、生成对象键并**在签名中锁定 Content-Type** → 返回预签名 PUT URL（15 min）→ 客户端直传 → `POST /api/v1/attachments/{id}/complete` 登记 `sha256` 并落库。对象键 `{tenantId}/{yyyyMM}/{ulid}.{ext}`；同哈希去重；原件不可覆盖，新版本即新对象；导出文件 7 天生命周期过期。

- 存储桶为私有：所有读取都走 15 min 预签名 GET，且下载链接强制 `response-content-disposition=attachment`，附件永远不会以桶域名内联渲染（防存储型 XSS 与站内钓鱼页）。
- 签名包含 Content-Type：直传时客户端实际发送的 Content-Type 与签名不一致，对象存储直接拒绝，无法用 `.png` 的签名上传 HTML；可执行与可渲染类扩展名（`exe`、`js`、`html`、`svg` 等）不在白名单内。
- 应用服务器不落盘、不解析上传文件本体；导入类文件（xlsx / csv）由 worker 从 OSS 读取，在 `job` 中处理（§8.11）。

### 8.10 可观测性

- JSON 日志（logstash-logback-encoder），字段含 MDC；时间戳为北京时间（ISO-8601，`+08:00`）；`traceId` 取自 `X-Request-ID` 或自动生成并回写响应头。
- 指标：`erp_bill_approved{type}`、`erp_voucher_generated{type}`、`erp_report_seconds{name}`、`erp_rls_denied_total`、`erp_job_run{job,result}`、`erp_event_lag_seconds`。
- 告警：错误率、任务失败、事件积压、RLS 拒绝突增、报表 P95 超阈值；**通知渠道只有邮件**（用户决策，三轮 grilling Q15）——由 Grafana 的 SMTP 联系点直接发送，不接钉钉、不经应用；告警规则与联系点以 provisioning 文件放 `deploy/grafana/`，进仓库。
- 日志与指标的落地（用户决策，grilling Q9）：应用只写 stdout，生产由阿里云 SLS 采集——这是基础设施层选择，换云只换采集端，代码不依赖云厂商；等保审计日志直接对接 SLS。指标用 Prometheus + Grafana 首期自建在**同一台 ECS**（三轮 grilling），抓取管理端口 8081；面板只绑内网，经 SSH 隧道访问。

### 8.11 异步任务的可靠队列

- **真相在 PostgreSQL**（用户决策，grilling Q6）：导入导出、识别、对账等用户触发的异步任务先写 `job`（`queued`），再向 Redisson 投递一条"唤醒"消息；worker 收到唤醒后从 `job` 表领取（`queued → running`，乐观锁防止重复领取）。
- **丢失兜底**：Redis 丢消息不影响任务——worker 启动时扫描 `queued`，并由定时任务每 5 分钟补扫长时间未被领取的 `queued` 与超时的 `running`（超时阈值按任务类型配置）。
- **重试**：失败按指数退避重试，超过 `app.queue.max-retries`（默认 5）置为 `dead` 并告警，可人工重放。
- **场景**：用户上传 5,000 行商品导入时 Redis 故障——任务仍在 `job` 表，恢复后被补扫领取；界面状态来自 `job` 表，不会出现永远"处理中"。

### 8.12 敏感字段加密（三轮 grilling）

- 范围（plan §11）：银行账号（`supplier.bank_account_no`、`customer.bank_account_no`）、身份证号（`employee.id_card_no`）。**成本价不加密**：它要参与成本运算，可见性由数据范围拦截器剥离（§8.8）。
- 方式：`platform.crypto` 提供 `FieldCipher`（AES-256-GCM，每值随机 12 字节 IV，密文列 `bytea`/base64 存 `iv ‖ ciphertext ‖ tag`）与 `FieldHash`（HMAC-SHA-256）；实体字段用 `@Encrypted` 标注，经 MyBatis `TypeHandler` 在读写时透明加解密，业务代码不感知。
- 检索：密文不可查询，精确查找走 `*_hash` 列（如按银行账号查重）；模糊查询不支持，界面只显示脱敏值（末 4 位）。
- 密钥：主密钥经 `APP_FIELD_KEY` 注入（base64 的 32 字节），只存 Secret Manager；密文自带密钥编号，轮换时换入新密钥、由后台任务分批重加密存量密文，过渡期双读（P1 只需单一密钥，轮换任务随 M2 合规需求实装）。
- 留痕：解密本身不记日志；查看完整值（如有）走独立权限点并写 `audit_log`。

### 8.13 租户注销与数据保留（三轮 grilling；plan §11）

`tenant.status`：`active → pending_offboarding → offboarding → archived → purged`。

1. **申请注销**：管理员提交（二级认证）→ `pending_offboarding`，进入 30 天**注销冷静期**：数据只读、可随时撤销、可完整导出（§8.11 的导出任务）。
2. **到期处置**（`TenantOffboardingJob`，每日扫描）：转 `offboarding` → 个人信息脱敏（成员账号、联系人姓名 / 电话 / 地址 / 银行账号明文均置空或替换）→ 账务数据（单据、凭证、账簿、报表快照、期初）导出为归档包写 OSS 归档存储（键 `archive/{tenantId}/`，生命周期 30 年）→ 转为 `archived`。
3. **清理**：注销后 90 天内删除数据库行与原始附件（`purged`）；对象存储归档包 30 年后由生命周期规则过期。归档包只在租户凭法定事由（税务稽查、司法）申请且平台核验后可取回。
4. 法定会计档案义务优先于删除请求——这是产品语义，以 `plan.md` §11 为准；本文只落编排与保留期。

---

## 9. 接口约定

| 项 | 约定 |
|---|---|
| 前缀 | `/api/v1/**`（用户会话 JWT）；`/open/v1/**`（P3，API Key / OAuth2，独立 `SecurityFilterChain`）；`/actuator/**` 只在管理端口 8081（不经 Nginx，仅内网）；`GET /healthz` 在业务端口、公开给健康检查 |
| 信封 | `{ "code": "OK", "message": "...", "data": …, "traceId": "…" }`；错误时 `data` 为 `null` 或 `errors` |
| 错误码与状态 | 400 `ERR-VALIDATION`；401 `ERR-UNAUTHENTICATED`；403 `ERR-FORBIDDEN`；404 `ERR-NOT_FOUND`；409 `ERR-CONFLICT`（版本冲突）；422 `ERR-BUSINESS_RULE`（如负库存、超信用）；429 `ERR-RATE_LIMITED`；500 `ERR-INTERNAL` |
| 校验错误 | `errors: [{ "field": "lines[0].qty", "message": "…", "rule": "positive" }]` |
| 分页 | 请求 `page=0&size=20&sort=createdAt,desc`（零基）；响应 `{ "items": […], "total": 123, "page": 0, "size": 20 }`；单页上限 200 |
| 乐观并发 | 可变资源的 GET 返回 `ETag: "<version>"`；PUT / PATCH 必须带 `If-Match`，不匹配返回 409 并附最新版本 |
| 幂等 | 创建类 POST 支持 `Idempotency-Key`，24 h 内重复请求返回首次结果 |
| 时间与金额 | 时间 ISO-8601 固定偏移 `+08:00`（`2026-12-31T10:00:00+08:00`），日期 `2026-12-31`；金额与数量为十进制**字符串**（`"amount": "1234.50"`）；ID 为字符串 |
| 二级认证 | 敏感操作需 `X-Safe-Token` 头 |
| 认证端点 | `POST /api/v1/auth/login` 返回 access + refresh（Web 同时下发 httpOnly cookie）；`POST /api/v1/auth/refresh` 轮换 refresh（Web 经 cookie、小程序经请求体）；`POST /api/v1/auth/logout` 递增令牌版本并清除 cookie；`POST /api/v1/auth/switch-tenant`（`{ tenantId }`）以有效会话换发目标租户的令牌对；`POST /api/v1/auth/safe-token`（`{ password }`）换取 `X-Safe-Token`（5 min）；`GET /api/v1/auth/me` 返回 `{ user, permissions[], planFlags{}, tenants[] }`——用户、权限点、套餐开关、可切换租户列表（三轮 grilling） |
| 批量操作 | `POST /api/v1/{resource}/batch-{action}`（如 `POST /api/v1/bills/batch-approve`）：请求 `{ "items": [{ "id": "…", "ifMatch": "3" }, …] }`，上限 100 条；响应 `{ "results": [{ "id", "status": "ok" 或 "failed", "code", "message", "version" }] }`，HTTP 恒为 200（部分成功不是请求级错误）；每条独立事务，单条失败不影响其他条；整体只做一次二级认证（三轮 grilling，§8.2） |
| 附件上传 | `POST /api/v1/attachments/presign`（`{ fileName, size, contentType }`）→ `{ attachmentId, uploadUrl, expiresAt }`，服务端校验扩展名白名单与大小并在签名中锁定 Content-Type；直传后 `POST /api/v1/attachments/{id}/complete`（`{ sha256 }`）登记；下载经 `GET /api/v1/attachments/{id}/url` 取强制 `attachment` 的预签名 GET；应用不接收 multipart（§8.9） |
| 打印 | `GET /api/v1/print/{template}/{id}` 返回 HTML（需 bearer；前端取回后注入 `<iframe srcDoc>`，不走 URL 免鉴权） |
| OpenAPI | springdoc 按 `admin` / `open` 分组导出至 `docs/api/openapi-{group}.json`；CI 校验与代码一致 |

---

## 10. 开发环境

| 工具 | 版本 |
|---|---|
| JDK | Temurin 21 |
| Maven | 3.9（经 `mvnw`，无需本机安装） |
| Node.js | 24 LTS（`.nvmrc`；各 `package.json` `engines.node >= 24`） |
| pnpm | 10 |
| Docker | Docker Desktop 24+（Compose v2） |
| Git | 2.4x |
| 微信开发者工具 | 最新稳定版（仅小程序开发时） |

```bash
./scripts/dev-infra.sh        # 启动本地 PostgreSQL 17 / Valkey / MinIO（deploy/compose/docker-compose.dev.yml）
./scripts/dev-server.sh       # mvnw spring-boot:run -Dspring-boot.run.profiles=local（自动跑 Flyway，含 dev 数据初始化）
./scripts/dev-web.sh          # pnpm --dir web dev（Vite，代理 /api 到 :8080）
./scripts/gen-api-types.sh    # 导出 OpenAPI 并生成 packages/shared/src/api/schema.d.ts（两端共用）
./scripts/check.sh            # 唯一验证入口：格式、编译、架构边界、单测、前端 lint/typecheck/test/build、体积预算（size-limit）、契约漂移、漏洞扫描
```

- `.env.example` 列全所有环境变量与示例值；`cp .env.example .env` 后本地即可启动；CI 从 `.env.example` 校验"配置项与代码一致"。
- `check.sh` 的范围（M0 plan grilling）：本地默认跑到漏洞扫描为止，镜像构建 + Trivy 与 E2E 两个重阶段只在 CI 跑，本地显式 `./scripts/check.sh --full` 才执行；CI 在 PR 与主干都跑全量，PR 构建并扫描镜像但不推送。
- 本地唯一支持的环境是 Windows + Git Bash + Docker Desktop（WSL2 后端，M0 plan grilling）；macOS / Linux 不承诺，但脚本保持 bash 以便 CI 复用。
- `local` profile：MinIO、本地 Redis、`RLS_ENABLED=true`（本地也开 RLS，避免"本地能跑、线上被拒"）。
- 开发种子数据（演示租户、管理员、小企业会计准则科目模板）由 `local` profile 的初始化器写入；科目模板本身是生产数据，放在 `R__chart_templates.sql`。
- 外部服务：P1 无真实调用；测试一律 WireMock；任何自动化测试都不得依赖外部 API。

---

## 11. 部署方案

| 环境 | 编排 | 说明 |
|---|---|---|
| 开发 | `deploy/compose/docker-compose.dev.yml` | 只起 PostgreSQL 17、Valkey、MinIO；应用在本机运行 |
| 生产（首期） | `deploy/compose/docker-compose.prod.yml` on **单台 ECS** | `nginx` + `app-web ×2` + `app-worker ×1` + `prometheus` / `grafana` 同机；数据库、Redis、OSS 用阿里云托管；`.env` 由 Secret Manager 渲染；`FLYWAY_ENABLED=false` |
| E2E（CI） | `deploy/compose/docker-compose.e2e.yml` | GitHub Actions 内起完整栈，每次运行全新数据库，不依赖阿里云 |
| 生产（P2 后） | `deploy/k8s/` on ACK | 同一镜像、同一环境变量；增加 HPA、滚动发布、PodDisruptionBudget |

**镜像**：`backend/Dockerfile` 多阶段——`maven:3.9-eclipse-temurin-21` 构建 → `eclipse-temurin:21-jre-jammy` 运行；JVM 参数 `-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError -Duser.timezone=Asia/Shanghai`；非 root 用户。`web/Dockerfile`——`node:24-alpine` 构建 → `nginx:1.27-alpine` 运行。所有第三方镜像 tag 在 `deploy/compose/*.yml` 中固定到具体版本。同一后端镜像按 `APP_ROLE` 启动为 web / worker / migrate 三种角色（§5.4）。

**发布通道**（用户决策，三轮 grilling，方案 A）：CI 与主机之间**没有任何凭据通路**。

- GitHub Actions 只做三件事：构建镜像并推 ACR、跑 E2E、生成发布说明；不持有 SSH 私钥与云 API 凭据。
- 发布由人从运维网络执行 `./scripts/deploy.sh <git-sha>`：SSH 到主机 → 拉取指定 tag 镜像 → 迁移 → 滚动替换 → 健康检查。脚本从本机读取主机别名，私钥只在运维人员本机。
- 安全组对 22 端口只放行运维出口 IP；`sshd` 禁密码登录（`PasswordAuthentication no`），只允许密钥；运维网络变化时先改安全组再发布。

**发布流程**（`deploy.sh` 内的步骤，失败即停在当前步并告警）：① `docker compose pull` 指定 tag → ② 迁移：以 `APP_ROLE=migrate` 启动一次性容器（同一应用镜像，Flyway 版本与应用一致；注入表主账号 `erp_migrate`），执行 `flyway migrate` 后退出；失败则到此为止，在跑实例不受影响 → ③ `docker compose up -d --no-deps app-web-1`，等 `/healthz` 通过后再替换 `app-web-2`（Nginx upstream 两实例始终至少一个在线）→ ④ 替换 `app-worker`（ShedLock 保证切换中同一调度只有一份）→ ⑤ 任一步健康检查失败，`deploy.sh` 以上一 tag 重新执行 ③–④ 回滚。

**单主机与重建**（runbook：`docs/ops/rebuild.md`；用户决策，三轮 grilling）：首期不上 Terraform——有状态数据都在托管服务，主机本身是可替换的计算资源。

- 快照：ECS 云盘每日自动快照（含 Docker 数据目录与 Compose 文件），保留 7 天；每月从运行中的主机制作一次自定义镜像（已含 Docker 与基础配置）。
- 重建：`./scripts/bootstrap.sh <new-host>` 在新 ECS 上执行——安装 Docker → 从 Secret Manager 拉取 `.env` → 从 Git 拉取 `deploy/compose/` → `docker compose up -d` → 修改 SLB 后端 → 切换安全组白名单。目标 RTO ≤ 1 h，与 §1.4 一致；RDS / Redis / OSS 不受主机故障影响。
- 演练：每季度在临时 ECS 上按 `rebuild.md` 走一遍，记录耗时；脚本与文档不一致时以修脚本为准。

**数据库变更纪律**：迁移必须向后兼容（expand / contract：先加列与双写，再切读，最后删旧），保证新版本迁移后旧版本实例仍能运行，以支持零停机与回滚。

**备份与恢复**（runbook：`docs/ops/backup-restore.md`）：RDS 自动备份 + WAL 归档，PITR 窗口 7 天；OSS 开启版本控制；每季度在隔离环境做一次恢复演练并记录 RTO。

**回滚**（runbook：`docs/ops/rollback.md`）：重新部署上一镜像 tag；已执行的迁移不回滚，靠向后兼容保证。

**安全基线**：TLS 1.2+、HSTS、安全响应头由 Nginx 统一注入；管理入口（actuator，8081）不经 Nginx、仅内网；SSH 22 只对运维出口 IP 放行、禁密码登录；密钥只在环境变量（Secret Manager 渲染）；同域部署不配 CORS；等保二级测评项对照表放 `docs/ops/compliance.md`。

---

## 12. 测试策略

| 层 | 工具 | 覆盖重点 | CI 门禁 |
|---|---|---|---|
| 单元测试 | JUnit 5 + AssertJ | 纯函数：凭证规则求值、价税分离、移动加权、结转、取价优先级、编号规则、状态机 | 必跑；领域包 ≥ 70% |
| 模块边界 | Spring Modulith `verify()` + ArchUnit | DAG 方向、`internal` 不可见、无循环；Mapper 自定义 SQL 必带 `@DataScope` / `@TenantBypass` | 必跑 |
| 集成测试 | Spring Boot Test + Testcontainers（PostgreSQL / Valkey / MinIO） | 单据审核原子性、滚动凭证与定稿、部分红冲、结账全流程、RLS 双租户交叉、数据范围、令牌版本强制下线、ShedLock 去重 | 必跑（PR 跑核心子集，主干跑全量） |
| 契约 | springdoc 导出 vs `docs/api/*.json`；WireMock | OpenAPI 漂移检测；适配器契约与重试 | 必跑 |
| 前端 | Vitest + React Testing Library；ESLint / stylelint 自定义规则；size-limit | hooks、金额格式化、主题三态切换与持久化、三条设计规则、体积预算 | 必跑 |
| E2E | Playwright；环境为 GitHub Actions 内用 `docker-compose.e2e.yml` 起的完整栈（PostgreSQL / Valkey / MinIO / app / nginx），每次运行全新数据库，不依赖阿里云（用户决策，grilling Q8） | 主链路（注册 → 建账 → 采购 → 销售 → 结账 → 报表）+ 四条专项（登录与 cookie 刷新、切换租户后缓存清空、单据新建 → 审核 → 生成凭证、结账向导）+ 深色切换冒烟；逐页视觉检查走 PR 自检清单，P1 不做截图比对 | PR 与主干构建都过（M0 plan grilling：一个人开发，主干坏了没人兜底；M0 只有登录与 cookie 刷新、深色切换两个用例）；staging 只用于人工验收与压测 |
| 压测 | k6 | 报表 P95 < 3 s @ 10 万行；单据审核吞吐 | M0 S7 与每个里程碑末；只在主干构建跑，基线环境 GitHub Actions `ubuntu-latest`（§1.4） |
| 安全 | osv-scanner、Trivy、gitleaks | 依赖漏洞、许可证清单、镜像扫描、密钥 | 必跑；高危 0 |

测试数据的租户隔离用固定双租户夹具（`TenantA` / `TenantB`），任何新 Mapper 的交叉测试由 ArchUnit 规则强制生成对应测试占位（M0 S2 决定是否可行，否则由代码审查清单兜底）。集成测试的「核心子集」= S1–S4、S9、S10 对应的测试，PR 必跑；S5–S8 的测试数据量大，只在主干全量跑（M0 plan grilling）。

---

## 13. 分阶段落地计划

| 阶段 | 内容概要 | 依赖 |
|---|---|---|
| **M0** 工程骨架与技术验证 | 仓库布局、`scripts/`、CI、`README.md`、`DESIGN.md` 令牌落地、Compose、基础骨架；技术验证 S1–S10 | — |
| **M1.1** 平台与主数据 | 租户 / 用户 / 成员 / 角色 / 数据范围 / 审批流 / 消息 / 附件 / 套餐与限额 / 自定义字段；深色模式切换；主数据全部；期初建账与导入 | M0 |
| **M1.2** 供应链与往来 | 单据引擎；采购 / 销售 / 库存核心；应收应付、核销、信用；成本基础 | M1.1 |
| **M1.3** 会计与报表 | 凭证引擎、滚动凭证与定稿、复核 / 红冲、科目余额表、结账编排与检查、跨年结转、账簿、三大报表、经营报表、工作台（P1 极简版） | M1.2 |
| **M1.4** 上线准备 | 小程序页面（登录 / 工作台；工程骨架已在 M0 搭好）、等保二级测评、备份恢复演练、监控告警、生产 Compose、图形 Logo | M1.3 |
| **M2** 财务成熟（plan §13 P2） | 出纳、资产、薪酬、费控、开票、纳税；小程序审批与报销；外部适配器实装 | M1；需先过 grilling |
| **M3 / M4** | 按 plan §13；技术预留见下 | M2 |

### M0 工程

M0 的任务级展开——工程批次、任务卡、每个 S 项的验证步骤与回退路径——见 `m0-plan.md`（权威在本文之下）；本节只定范围与验收。

- 按 §4 建仓；`backend/` 六个 Maven 模块骨架（含 `package-info` 与 `ModuleStructureTest`）；pnpm workspace 与 `packages/shared`、`packages/eslint-plugin-erp`；`web/`、`miniapp/` 初始化并接入三条自定义规则（小程序另加 stylelint；根 `.npmrc` `shamefully-hoist=true`，§2.4）；`.nvmrc` = 24；`components.json` 别名；`size-limit` 四条预算。
- `scripts/lib.sh` + `check.sh`（§10）；`.github/workflows/ci.yml` 只调用 `check.sh` 并在主干构建时推送镜像（不持有主机凭据）；`scripts/deploy.sh`、`scripts/bootstrap.sh` 与 `deploy/grafana/` 的告警 provisioning；GitHub 分支保护按 §15 配置；gitleaks 经 `.githooks/` 在 pre-commit 运行。
- `README.md`：仓库布局、不可违反的约定（§1.3）、脚本命令、文档权威顺序 `plan.md > DESIGN.md > dev-landing.md > code`，并写明 `blueprint.md` 不属于本产品。
- `DESIGN.md` 已建立（晴空透亮 / 深空净夜；OKLCH 语义令牌、状态与图表色板、字体与金额排版、shadcn/ui 准入、七类页面范式、React 工程范式）；M0 将浅 / 深两套令牌落到 `web/src/styles/` 与 `miniapp/src/styles/tokens.scss`。
- `deploy/compose/docker-compose.dev.yml` + `.env.example`；Flyway 第一批迁移（租户、`app_user`、成员、`shedlock`、`event_publication`、RLS 基础策略函数）与两个数据库角色 `erp_migrate` / `erp_app`（§5.5）。
- 基础骨架：登录、`TenantContext`、拦截器链、统一信封、OpenAPI 分组、健康检查。

### M0 技术验证（S1–S10）

| 编号 | 验证内容 | 通过标准 | 产出 |
|---|---|---|---|
| S1 | 版本矩阵：Boot 3.5 + Security 6.5 + Modulith 1.4 + MyBatis-Plus + Redisson + ShedLock + Flyway + FastExcel 在 Java 21 上协同 | `check.sh` 全绿；应用启动并完成迁移；FastExcel 与 MapStruct + Lombok 注解处理器顺序无冲突 | 版本锁定写入 §2；不通过项替换并记录 |
| S2 | 多租户隔离：拦截器 + `SET LOCAL` + RLS 策略 + Hikari；读写路径、定时任务上下文 | 双租户交叉测试越界 0；绕过拦截器的原生 SQL 被 RLS 拒绝；无事务访问被拒绝（失败关闭） | 结论回写 §8.1、§14 |
| S3 | 模块边界与事件发布注册表：Modulith `verify()`；`BillApproved` 持久化发布；消费端幂等 | 违规依赖使测试失败；数据库重启后待处理事件 0 丢失；重复投递不产生重复凭证 | 结论回写 §8.2、§14 |
| S4 | 认证授权：JWT 资源服务器、`TokenVersionFilter`、租户切换换发、二级认证、数据范围拦截器 | plan §13 P0 的四条验收全部成立 | 结论回写 §8.7、§14 |
| S5 | 单据引擎：元数据驱动的 销售订单 → 销售出库 → 库存事务 / 应收 / 事件 同事务；`BillLink` 勾稽；编号与归期；赠品行与折扣 | 场景通过；任一步失败整体回滚；负库存默认被拒 | — |
| S6 | 凭证规则引擎：plan §6.4 的 10 种单据；滚动合并、日终定稿、部分红冲；`BY_DIMENSION` 科目取数 | 10 种单据各生成正确凭证且可回溯到单据行；定稿后新单据进入新凭证；反审核只红冲对应部分 | — |
| S7 | 余额固化与报表性能：`account_balance` 固化 + 实时聚合；下钻链路 | 10 万行明细下三大报表 P95 < 3 s；下钻 报表 → 凭证 → 单据 可用 | 性能基线写入 §1.4 |
| S8 | 自定义字段：JSONB + 元数据 + 表单 / 列表 / 打印渲染 + Excel 导出 | 三类渲染与导出一致；无 JSONB 查询性能退化 | — |
| S9 | 定时任务：`@Scheduled` + ShedLock 多实例；补齐式扫描；`job_run` 记录与手动触发接口 | 两实例并行同一调度只执行一份；停机错过的定稿在恢复后自动补齐；手动触发留痕 | 结论回写 §7、§14 |
| S10 | 小程序工具链：uni-app CLI（HBuilderX 5 线）在 Node 24 + pnpm 10 下构建 `mp-weixin`；`@erp/shared` 源码直引可编译；`darkmode: true` 生效；三条自定义规则与 stylelint 可运行（M0 plan grilling） | `build:mp-weixin` 通过；共享包可编译；规则可运行。不通过时按 §2.4 回退：workspace 加 `shamefully-hoist` 仍不行则小程序成独立 pnpm 根；源码直引不行则退回 `tsup`；Vite override 不行则书面豁免 | 结论回写 §2.4、§4、§14 |

S1–S10 的通过 / 不通过结论一律回写到本文对应章节（§1.4 基线、§2 版本锁定、§8 实现要点、§14 风险），未通过的项在本阶段内替换方案，不得带入 M1。

### M1.1 平台与主数据

- **后端**：`platform` 全部能力，含账号密码登录与短信 / 微信登录适配器的接口和 WireMock 桩；`masterdata` 全部实体与导入；科目模板（小企业会计准则默认、企业会计准则可选，plan Q8）；税率表（系统级、带生效期，plan Q23/Q30）；期初余额与试算平衡（plan Q35）。
- **前端**：登录 / 租户切换 / 二级认证；主数据全部页面；期初建账向导；系统管理（成员、角色、审批流配置、用量限额）。
- **基础设施**：生产 Compose 骨架、Secret 注入、Prometheus 采集；`scripts/deploy.sh` 含滚动替换 web ×2 的完整演练（M0 只在 e2e 栈演练迁移失败与回滚两条路径，M0 plan grilling）。
- **交付物**：可注册、可建账、可录期初并试算平衡的空系统。
- **端到端验收**：注册租户 → 选择纳税人资格与会计准则 → 导入客户 / 供应商 / 商品 → 录入期初 → 试算平衡 → 账套启用。

### M1.2 供应链与往来

- **后端**：`supplychain` 单据引擎、采购 / 销售 / 库存核心、赠品行与折扣、批次、预留与锁库、成本（移动加权 / 月末一次加权）、暂估红冲回估；`arap` 挂账、收付款、核销、账龄、信用。
- **前端**：采购、销售、库存、往来全部页面；单据列表 / 详情 / 转换；打印模板（固定：全部单据类型、凭证、三大报表、往来对账单，服务端渲染）。
- **交付物**：出入库即挂账、库存实时正确的业务闭环。
- **端到端验收**：plan §13 P1 的采购链路与销售链路（含出库即产生应收、赠品行与折扣正确入账）；超信用销售订单可走审批；负库存默认被拒。

### M1.3 会计与报表

- **后端**：`accounting` 凭证引擎、滚动凭证与定稿、复核 / 红冲、科目余额表、结账编排与检查、跨年结转、账簿、三大报表、经营报表取数；`job/VoucherFinalizeJob`、成本与校验任务。
- **前端**：凭证、账簿、三大报表、商品 / 客户毛利表、销售员业绩表、工作台（P1 极简版）、结账向导。
- **交付物**：plan §13 P1 的全部验收成立：三大报表与手工账一致、三张经营报表与账面一致、下钻到单据、阻断项存在时无法结账、反审核只红冲对应部分。
- **端到端验收**：完整走完 plan 附录 B 的 B1–B3、B6。

### M1.4 上线准备

- **后端 / 基础设施**：小程序最小实现——账号密码登录 + 工作台（P1 极简版）四个数字；微信登录只保留适配器接口与 `code2session` 桩，不做真实接入、不在 M1 验证微信登录链路（用户决策）；监控告警接入（仅邮件，§8.10）；备份恢复演练与单机重建演练（§11）；等保二级测评与整改；**灰度 = 按租户分批激活**（`tenant.status` 人工控制，不做 feature flag，§2.7）；租户注销编排（§8.13）首次演练。
- **交付物**：生产环境首版。

### 后续技术预留

- Boot 4.x 升级评估（M2 前）；Quartz JDBC 集群或 XXL-Job（按 plan §6.11 触发条件）；K8s 迁移；大租户独立库路由（`tenant.dataset`）；开放平台 OAuth2（P3）；AI 识别适配器（P2）；多语言（P4）。

---

## 14. 风险与应对

| 编号 | 风险 | 影响 | 应对 |
|---|---|---|---|
| R1 | Spring Boot 3.5.x 开源支持已结束（2026 年中） | 后续安全补丁只能靠商业支持或自担 | 不购商业支持（用户决策）：每次构建跑 osv-scanner 并以高危 0 为门禁；M2 前评估升级 4.x（Spring Security 7、Modulith 2、MyBatis-Plus Boot 4 starter）；S1 已把升级所需的隔离面（Security 配置集中在 `app/config`）固定下来 |
| R2 | 凭证规则引擎通用性不足 | 每个客户都要改代码 | S6 用 10 种单据验证；规则全部数据化；预置行业模板；规则配置带试算工具 |
| R3 | 多租户越界 | 致命 | 拦截器 + RLS 双保险 + 失败关闭 + 双租户交叉测试 CI 必跑 + ArchUnit 兜底 |
| R4 | 滚动凭证并发写冲突 | 重复或丢失分录 | 合并键上的 advisory lock；`(event_id)` 唯一约束；S3 / S6 验证 |
| R5 | 事件积压或消费者失败 | 凭证延迟、报表不准 | 持久化发布注册表 + 重投；`erp_event_lag_seconds` 告警；失败事件进人工队列 |
| R6 | 报表在大数据量下退化 | 用户流失 | 余额固化 + 60 s 缓存 + 年分区；S7 定基线；每里程碑末压测 |
| R7 | 迁移失败或不可回滚 | 停机 | expand / contract 纪律；迁移单独步骤执行；向后兼容保证可回滚镜像 |
| R8 | 外部对接变化（发票、支付、银企） | 功能中断 | 适配器抽象 + 多供应商可切换 + 外部不可用不影响核心记账 |
| R9 | 存量数据迁移困难 | 客户上不了线 | M1.1 即交付 Excel 导入与试算平衡；竞品迁移工具 P2 |
| R10 | 成本与手工账不一致 | 信任崩塌 | 三大报表与成本有对账与下钻；每日库存余额校验任务 |
| R11 | 数据量增长超出预期，单表过大（首期不分区） | 查询与报表退化 | 监控 `bill_line`、`inventory_txn`、`voucher_entry` 三张大表的行数与体积；达到 5,000 万行 / 20 GB 阈值即启动分区改造（§5.5），ULID 时间有序支持分批迁移；`audit_log` 已按年分区 |
| R12 | 仓库并存 React（Web）与 Vue（小程序）两种框架 | 维护成本；共享代码误耦合 | 共享限定为 `packages/shared` 纯 TS（无框架依赖，ESLint 守护）；Vue 仅限小程序且 P1 体量极小；M2 小程序上线审批 / 报销时重新评估是否迁 Taro |
| R13 | **宿主机单点**：首期只有一台 ECS，Nginx、web、worker、Prometheus / Grafana 同机（用户决策，三轮 grilling） | 主机故障即全站不可用；发布窗口内 CPU / 内存争抢；监控与应用同时宕机时无告警 | 有状态数据全在托管服务（RDS / Redis / OSS），主机只是可替换的计算资源：云盘每日快照（保留 7 天）+ 每月自定义镜像 + `scripts/bootstrap.sh` 一键重建（RTO ≤ 1 h，§11）；每季度演练重建并记录耗时；可用性目标如实定为 99.0%（§1.4）；资源水位（CPU / 内存 / 磁盘）告警走邮件；P2 迁多主机 + K8s 时解除此项 |
| R14 | **小程序工具链**：uni-app 的 `peerDependencies` 精确锁定 Vite 5.2.8（2024-03），后续 Vite 5 安全公告集中在 5.4.x 修复，可能撞上「高危依赖 0」门禁；且 uni-app 在 pnpm 严格模式下有未决问题（workspace 白屏、monorepo 输出目录异常） | 小程序无法构建，或 CI 门禁长期红 | S10 专项验证（M0 plan grilling）；先 `pnpm.overrides` 提到 5.4 最新，不行则对这条只影响开发服务器的 devDependency 做书面豁免并记录在此；pnpm 先加根 `.npmrc` `shamefully-hoist=true`，不行则小程序成独立 pnpm 根；`@dcloudio/*` 版本精确固定、不追 npm `latest` |
| L1 | **许可证：Redis** ≥ 7.4 为 RSAL / SSPL，Redis 8 为 AGPL | 自建 Redis 的许可风险 | 生产用云托管 Redis 兼容服务；自建 / 测试用 Valkey（BSD-3） |
| L2 | **许可证：MinIO** 为 AGPL-3.0 | 若进入生产分发可能触发 AGPL 义务 | 仅限开发 / 测试；生产用阿里云 OSS（S3 兼容 API）；不修改、不分发 MinIO |
| L3 | **许可证：XXL-Job** 为 GPL-3.0 | 若未来引入需法务确认 | 首期不引入；plan §6.11 升级路径已标注 GPL 与安全基线 |
| L4 | 其余依赖 | — | Spring 全家桶、MyBatis-Plus、Modulith、ShedLock、Redisson、MapStruct、FastExcel、Flyway、Testcontainers、React、Recharts、Vite、uni-app 均为 Apache 2.0 / MIT；PostgreSQL 为 PostgreSQL License；Valkey 为 BSD-3。osv-scanner 每次构建生成许可证清单并拦截禁入许可证（AGPL、SSPL、BUSL、GPL 应用于会链接进产品的库） |
| L5 | uni-app / 微信平台条款 | 小程序上架与数据合规 | 只用开源 CLI；遵守微信小程序备案、隐私协议与数据存储要求 |

---

## 15. 开发规范

| 项 | 规范 |
|---|---|
| 仓库约定入口 | `README.md` 是仓库约定的唯一入口（布局、命令、文档权威顺序）；不引入 `AGENTS.md`、`docs/agents/` 等其他约定目录（用户决策） |
| 分支 | 主干开发（trunk-based）：`main` 受保护——**必需 PR + CI 全绿**才能合并，禁止直接 push（三轮 grilling：PR 记录是变更审计链，直接 push 会绕过 `check.sh`）；审批数在单人阶段为 0，团队 ≥ 2 人时设 ≥ 1（M0 plan grilling：GitHub 不允许作者审批自己的 PR，「自审」不可执行）；唯一的例外是 M0 的初始提交（含 CI 本身）直接落 `main`，随后立即开启保护；短生命周期分支 `feat/<module>-<slug>`、`fix/<slug>`；存活 ≤ 3 天 |
| 提交 | Conventional Commits，scope 用模块名：`feat(accounting): rolling voucher finalize`、`fix(supplychain): negative stock guard`；任务编号（如 `E2.4`）只出现在 PR 标题，不进提交信息（M0 plan grilling） |
| 发布 | tag `v<milestone>.<patch>`（如 `v1.3.0` 对应 M1.3；M0 退出打 `v0.0.0`，M0 plan grilling）；CHANGELOG 按 milestone 记录；镜像 tag = git SHA |
| 验证 | 本地与 CI 只有一个入口 `./scripts/check.sh`；不过不合并 |
| 脚本纪律 | 所有可重复命令放 `scripts/`，`set -euo pipefail`，共享 `lib.sh`；禁止在 README 里写与脚本不一致的命令 |
| 迁移 | 已执行迁移文件不可改；只追加；禁止 `DROP` 不经 expand / contract；迁移 review 必须包含回滚说明 |
| 密钥 | 仓库零密钥；`.env.example` 与配置项同步；gitleaks 在 pre-commit 与 CI 双跑；日志与审计永不输出明文密钥 |
| Java | 构造器注入；`record` 优先；禁 Lombok `@Data` 于实体（用 `@Getter/@Setter` 且明确）；禁 `System.out`；禁 `Date`；金额只经 `Money` |
| 文档同步 | **plan-first**：任何改变产品语义的变更先改 `plan.md`，再改本文，再改代码；代码与文档冲突时以 `plan.md` 为准并修正代码 |
| 架构变更 | 新增模块、改变 DAG 方向、替换 §2 的锁定版本，必须：更新 §5.1 / §2，并把备选与取舍写进 §2.7 → PR 中说明 |

---

## 附录 A：plan 概念与代码对照

| plan 概念（§） | 数据表 | 后端模块 / 位置 | 前端目录 |
|---|---|---|---|
| 租户、用户、成员（§3、§6.1） | `tenant`、`app_user`、`membership` | `platform/tenancy`、`platform/internal` | `web/src/features/auth`、`features/system` |
| 角色、权限点、数据范围（§6.7） | `role`、`permission`、`role_permission` | `platform/datascope`、`platform/internal` | `features/system` |
| 令牌版本号强制下线、二级认证（§6.7、D14） | `app_user.token_version`、Redis `safe-auth:*` | `platform/security`、`app/config` | `features/auth` |
| 套餐开关与用量限额（§6.1） | `tenant.plan`、`tenant.quota` | `platform/quota` | `features/system` |
| 审批流（§6.8） | `approval_flow`、`approval_instance` | `platform/approval` | `features/system`、`miniapp`（P2） |
| 消息、附件、审计（§6.8） | `message`、`attachment`、`audit_log` | `platform/message`、`attachment`、`audit` | `shared/components` |
| 敏感字段加密、租户注销编排（plan §11） | `*.bank_account_no`、`*.id_card_no` 密文列 + `*_hash`；`tenant.status` | `platform/crypto`、`platform/tenancy`、`app/job`（§8.12、§8.13） | `features/system` |
| 自定义字段（§6.3、Q12） | `custom_field_meta`、各表 `custom_fields` | `platform/customfield` | `shared/components`（动态表单 / 列） |
| 打印模板（§6.3） | `print_template` | `platform/print` | `shared/components` |
| 定时任务与运行记录（§6.11） | `job`、`job_run`、`shedlock` | `app/job`、`platform/job` | `features/system` |
| 公司主体、账套、会计期间（§3） | `org`、`account_set`、`period` | `masterdata`（账套）；`accounting/period`（期间状态） | `features/masterdata` |
| 科目、辅助核算项、模板（§6.2、Q8） | `account`、`auxiliary_item`、`auxiliary_value`、`R__chart_templates` | `masterdata` | `features/masterdata` |
| 客户、供应商、客户归属（§6.2、Q25） | `customer`、`supplier`、`customer.owner_id` | `masterdata` | `features/masterdata` |
| 商品、单位、批次策略（§6.2、Q13） | `item`、`item_category`、`unit`、`unit_conversion` | `masterdata` | `features/masterdata` |
| 仓库、预留（§6.2、§6.3） | `warehouse`、`reservation` | `masterdata`（仓库）；`supplychain/inventory`（预留） | `features/masterdata`、`features/inventory` |
| 税率表（Q23、Q30） | `tax_rate`（带生效期） | `masterdata` | `features/masterdata` |
| 价格：统一价、等级价、特价（Q13、Q22） | `price_policy`、`customer_special_price` | `masterdata`；`supplychain/pricing`（取价） | `features/masterdata` |
| 信用额度与账期（§7.2） | `credit_policy` | `masterdata`；`arap`（校验） | `features/masterdata`、`features/sales` |
| 业务单据、明细行、单据关联（§6.3、Q2） | `bill`、`bill_line`、`bill_link`、`bill_type`（元数据） | `supplychain`（引擎 + 采购 / 销售 / 库存） | `features/purchase`、`sales`、`inventory` |
| 编号规则、业务日期归期（Q24） | `numbering_rule`、`period` 校验 | `supplychain`；`accounting/period` | — |
| 库存事务、现存量、成本（§6.5、Q20、Q22） | `inventory_txn`、`inventory_balance`、`cost_adjustment`（P3） | `supplychain/inventory`、`costing` | `features/inventory` |
| 应收应付、收付款、核销、账龄（§7.2、Q1） | `receivable_payable`、`receipt_payment`（单据类型）、`writeoff`、`writeoff_detail` | `arap` | `features/arap` |
| 凭证规则（§6.4、Q2） | `voucher_rule`、`voucher_rule_line`（版本化、只追加） | `accounting/rule` | `features/accounting` |
| 滚动凭证、定稿、复核、红冲、分录来源（Q3、Q19） | `voucher`、`voucher_entry`、`voucher_entry_source` | `accounting/voucher`；`app/job/VoucherFinalizeJob` | `features/accounting` |
| 科目余额表（Q4） | `account_balance` | `accounting/ledger` | `features/reports` |
| 结账编排、结账检查、跨年结转（§6.6、Q31–Q33） | `closing_log`、`carry_forward_rule`、`period` | `accounting/period` | `features/accounting`（结账向导） |
| 账簿、三大报表（§7.3） | 读 `voucher_entry`、`account_balance` | `accounting/ledger`、`accounting/report` | `features/reports` |
| 经营报表、工作台（P1 极简版）（Q34） | 读 `bill_line`、`inventory_txn`、`receivable_payable` | `accounting/report`（取数） | `features/reports`、`features/dashboard` |
| 期初建账与导入（Q16、Q35） | `opening_balance`、`import_batch` | `masterdata`；`app/job`（Spring Batch） | `features/masterdata`（建账向导） |
| 发票与开票勾稽（§7.7、Q17–Q28，P2） | `invoice`、`invoice_line`、`invoice_match`、`red_invoice_pending` | `invoicing`（P2 新模块） | `features/invoicing`（P2） |
| 外部适配器（§6.9） | `adapter_config`、`adapter_call_log` | `platform/adapters` | — |
| 开放平台（§6.10，P3） | `api_key`、`webhook_endpoint` | `openapi`（P3 新模块） | — |
