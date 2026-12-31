# 小微企业 ERP 技术落地方案（dev-landing）

> 依据 plan.md V0.15（P0–P1 已确认）· 把产品计划翻译成可执行、可部署、可验证的工程计划

| 项 | 内容 |
|---|---|
| 文档版本 | Dev Landing V1.1 |
| 编制日期 | 2026-12-31 |
| 依据文档 | `plan.md` V0.15（决策 D1–D17、P1 细节决策 Q1–Q35） |
| 复用来源 | 无。全新工程，不复用任何既有 shell 或脚手架 |
| 文档状态 | 已确认（2026-12-31，经 grilling 12 项决策，见 §2.7）；V1.1 随 plan V0.14 将 `web/` 前端由 Vue 3 改为 React（用户决策），小程序仍为 uni-app，图表库定为 Recharts，深色模式进 P1（均为用户决策，plan V0.15）；M0 的 S1–S9 结论回写本文对应章节 |

**范围声明**：产品语义一律以 `plan.md` 为准，本文只以 `plan §x.y` 引用，不复述、不改写。本文只回答五件事——用什么建、代码放哪、边界怎么守、按什么顺序建、怎样算完成。

**文档权威顺序**：`plan.md > DESIGN.md > dev-landing.md > code`。仓库根目录的 `blueprint.md` 属于另一个产品（企业税务管理平台），不在本产品的权威链内，不得用它推导或修正本文与代码。

---

## 1. 落地目标与边界

### 1.1 落地目标

交付 plan §13 中 **P0（技术验证 + 工程骨架）** 与 **P1（业财一体骨架）** 对应的可上线版本：租户注册 → 建账套与期初 → 采购 / 销售 → 出入库与往来 → 滚动凭证 → 月末结账 → 法定报表与经营报表，端到端贯通且多租户隔离。M2–M4 在本文只做技术预留，不展开。

### 1.2 首期范围

| 做 | 不做（首期） |
|---|---|
| 平台底座：租户、用户、成员、角色权限、数据范围、审批流、消息、附件、审计、套餐开关与用量限额、自定义字段、固定打印模板（plan §6.1、§6.7、§6.8）；登录——P1 仅账号密码，短信与微信登录只保留适配器接口与桩（plan §11）；深色模式——Web 浅 / 深 / 跟随系统三态，小程序跟随系统（plan V0.15） | 出纳、资产、薪酬、费控、开票、纳税（P2，plan §13）；短信验证码登录与微信登录的真实接入（P2） |
| 主数据（plan §6.2）；单据引擎（plan §6.3）；供应链核心——采购 / 销售 / 库存（plan §7.1 的 P1 列）；应收应付与信用（plan §7.2 的 P1 列） | 成本深化、多公司合并、客户经营、分析与看板、自定义中心、开放平台（P3） |
| 账务：科目与辅助核算、滚动凭证与日终定稿、凭证复核、科目余额表、期末与跨年结转、结账检查、账簿、三大报表（plan §6.4、§6.6、§7.3 的 P1 列） | 生产、订货商城、零售 / POS、电商、多语言（P4） |
| 凭证引擎（plan §6.4）；成本——移动加权、月末一次加权（plan §6.5）；经营报表与极简首页（plan Q34） | 小程序业务页面：首期只搭工程骨架，审批与报销页面 P2 起 |
| 期初建账（试算平衡）与 Excel 导入（plan Q16、Q35）；定时任务（plan §6.11） | 外币与期末调汇（plan Q6）；库位、序列号、按量阶梯价（plan Q13、Q21） |
| CI/CD、首期 Compose 部署、备份与恢复演练、等保二级基线（plan §10–§11、D15） | Kubernetes（首期 Compose，P2 后迁）；微服务拆分；AI 识别；自动申报；原生 App |

按用户要求，本文不估算工期；§13 只给依赖顺序与验收标准。

### 1.3 技术边界

| 边界 | 规则 |
|---|---|
| 架构形态 | **模块化单体**（plan D4）：一个 Spring Boot 镜像，两种进程角色（web / worker）。禁止按模块拆成服务 |
| 模块依赖 | 只允许 §5.1 DAG 中的方向；反向通信只走领域事件或 `platform` 的 SPI；禁止跨模块引用 `internal` 子包，禁止跨模块读写对方的表 |
| 外部能力 | 只经 `ExternalAdapter`（plan §6.9）接入；业务代码不得直接依赖第三方 SDK；外部不可用时核心记账链路必须仍可用 |
| 存储分工 | PostgreSQL 是唯一业务真相；Redis 只存会话、限流、锁、队列与可重建的缓存，不存唯一副本；对象存储存附件 / 导出 / 档案原件，数据库只存 URI 与哈希；应用不写本地磁盘 |
| 数据访问 | 只用 MyBatis-Plus Mapper；禁止与 JPA 混用；禁止 `${}` 字符串拼接 SQL |
| 认证 | 只用 Spring Security（plan D14、§6.7）；自研部分限于令牌版本过滤器、二级认证、数据范围拦截器 |
| 前端 | 只用 React 19 + shadcn/ui 一套组件体系，以 `DESIGN.md` 为设计真相，禁止引入第二套 UI 库；小程序用 uni-app（plan D10） |
| 调度 | 首期只用 `@Scheduled` + ShedLock（plan D17、§6.11）；升级路径固定为 Quartz JDBC 集群 → XXL-Job，只换"触发"层 |
| 云中立 | 只依赖 PostgreSQL、Redis、S3 兼容三种标准协议（plan D15）；不使用云厂商专有 SDK 直连业务代码 |

### 1.4 非功能目标

| 指标 | 目标 | 验收阶段 |
|---|---|---|
| 租户隔离 | 双租户交叉测试越界记录 0 条；CI 每次构建必跑 | M0 S2 起持续 |
| 报表性能 | 单租户 10 万行明细，三大报表 P95 < 3 s | M0 S7；M1 验收 |
| 写路径 | 单据审核（不含外部调用）P95 < 300 ms | M1 验收 |
| 凭证不丢 | 事件发布注册表持久化；数据库重启后待处理事件丢失 0 | M0 S3 |
| 定时任务 | 多实例下同一调度只执行一份；停机漏跑在恢复后自动补齐 | M0 S9 |
| 可用性 | 99.5%（首期，按月） | M1 上线后 |
| 备份恢复 | RPO ≤ 5 min、RTO ≤ 1 h；每季度演练 | M1 上线前首次演练 |
| 安全 | 高危依赖漏洞 0；镜像扫描高危 0；等保二级基线 | 每次构建；M1 上线前测评 |
| 可观测 | 结构化日志 traceId 覆盖 100%；单据审核、凭证生成、报表耗时、RLS 拒绝四类指标可查 | M0 |
| 代码质量 | 领域包行覆盖 ≥ 70%，整体 ≥ 60% | M0 定门槛，CI 门禁 |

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
| 指标 | Micrometer（Boot 管理）+ Prometheus registry | `/actuator/prometheus`，仅内网 |
| 密码哈希 | `Argon2PasswordEncoder` + BouncyCastle 1.80 | plan §11 |
| JSON | Jackson（Boot 管理），`jackson-datatype-jsr310` | 金额、数量一律 `BigDecimal`，禁用浮点 |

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
| Recharts（经 shadcn/ui `chart` 组件） | 3.x | 仅首页与经营报表；序列颜色经 CSS 变量映射 `--chart-1`–`--chart-5`（`DESIGN.md §2.4、§5.8`）；法定报表不做图；小程序若需图表另行选型 |
| shadcn/ui + Tailwind CSS | 最新稳定线（Tailwind 4） | Radix UI + lucide-react；组件以源码形式进入仓库；设计令牌见 `DESIGN.md` |
| 表单 | react-hook-form 7.x + zod 3.x | 校验 schema 与后端规则对应 |
| 契约类型 | openapi-typescript 7.x + openapi-fetch | 从 OpenAPI 生成类型，不手写 DTO（§6） |
| 工具链 | pnpm 10、ESLint 9（flat config）、eslint-plugin-react-hooks、typescript-eslint、Prettier 3 | 含三条自定义规则（§6） |
| 测试 | Vitest 3.x + React Testing Library；Playwright 1.5x | §12 |

### 2.4 小程序（`miniapp/`）

| 库 | 版本锁定 | 说明 |
|---|---|---|
| uni-app（Vue 3 + Vite + TS） | `@dcloudio/*` 4.x（`uni-preset-vue` CLI） | 不依赖 HBuilderX；产物上传微信平台；仓库内唯一的 Vue 代码，P1 仅两个最小页面 |
| 契约类型 | 与 `web/` 共用同一份生成的 `schema.d.ts` | 登录态、租户切换与 `web/` 同一套 JWT 规则 |

### 2.5 基础设施（阿里云暂定，云中立）

| 组件 | 选型 | 说明 |
|---|---|---|
| 数据库 | 阿里云 RDS PostgreSQL 17 | 托管备份 + PITR；RLS 全功能（plan D5、D13） |
| 缓存 | 阿里云 Redis 兼容实例（7.x 协议） | 自建 / 测试环境用 **Valkey 8**（BSD-3），避免 Redis ≥ 7.4 的非 OSI 许可（§14） |
| 对象存储 | 阿里云 OSS（S3 兼容端点）；开发 / 测试用 MinIO | 只用 S3 兼容 API；MinIO 仅限开发（AGPL，§14） |
| 计算 | ECS + Docker Compose（首期）；P2 后 ACK | plan §5.1 |
| 接入 | SLB + Nginx 1.27（容器） | TLS 终止、静态资源、`/api` 反代 |
| 容器 | Docker Engine 24+；镜像仓库 ACR | 镜像 tag 一律用 git SHA，禁止 `latest` |
| CI | GitHub Actions（远端即 GitHub） | 只调用 `./scripts/check.sh`，与本地完全一致 |
| 日志 | 阿里云 SLS（日志服务） | 应用只写 stdout；采集在基础设施层，不进代码（§8.10） |
| 指标 | Prometheus + Grafana（首期 ECS 自建） | P2 后可换托管；告警规则进 Grafana |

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
| M1.4 验证小程序微信登录链路 | 小程序最小实现：账号密码登录 + 极简首页；微信登录只留接口，不真实接入、不验证链路（用户决策） | 与上一行一致，P1 不依赖外部服务；微信登录链路随适配器在 P2 实装并验证 |
| 数据库与日志时间用 UTC，仅展示层转北京时区 | 全系统固定 `Asia/Shanghai`——含数据库会话时区、JVM 默认时区、日志时间戳（用户决策） | 单一时区市场，运维与排查无需换算；北京无夏令时，恒为 +08:00 无歧义；多时区需求留待 P4 国际化 |
| `bigint` 自增主键 | ULID `varchar(26)`（grilling Q2 确认） | 应用侧生成、无中心分配、迁移与合并友好；代价是索引比 8 字节整数宽，在目标数据量下可接受 |
| 金额以 JSON number 传输 | 十进制字符串传输（grilling Q2 确认） | JS 浮点会让金额失真；字符串是唯一无歧义的传输方式 |
| 自建 outbox 表 + 轮询 | Spring Modulith 事件发布注册表（grilling Q2 确认） | 与模块边界校验同一框架，持久化 + 至少一次投递 + 完成跟踪现成 |
| 首期即按年分区 | 首期不分区，设阈值触发（grilling Q3 确认） | 目标数据量不分区完全撑得住；分区带来主键与外键约束、维护负担 |
| 长效 access token（30 天） | access 30 min + refresh 30 天轮换（grilling Q5 确认） | 缩小泄露窗口；小程序与 Web 免频繁登录 |
| 仅用 Redisson 队列承载异步任务 | PostgreSQL `job` 表为真相，Redisson 只做唤醒（grilling Q6 确认） | Redis 故障不丢任务；界面状态有据可查 |
| 应用启动时自动迁移 | 生产禁用启动迁移，部署流程独立执行（grilling Q7 确认） | 消除多实例启动时的迁移竞争；迁移失败不影响在跑实例 |
| E2E 跑真实 staging / 每夜 | CI 内 Compose 栈，每次主干构建（grilling Q8 确认） | 不依赖云环境、反馈快；staging 留给人工验收与压测 |
| Loki 自建日志 | 阿里云 SLS + Prometheus / Grafana（grilling Q9 确认） | SLS 开箱即用并与等保审计对接；代码只写 stdout，不破坏云中立 |

---

## 3. 运行时拓扑

```mermaid
flowchart TB
  subgraph Public["公网"]
    U1["浏览器 / 小程序"]
  end
  subgraph VPC["VPC（阿里云，暂定）"]
    subgraph DMZ["DMZ 子网"]
      SLB["SLB :443 / :80"]
      NG["Nginx :80（容器）<br/>TLS 终止 · 静态资源 · 反代"]
    end
    subgraph AppSubnet["应用子网"]
      A1["app-web-1 :8080"]
      A2["app-web-2 :8080"]
      W1["app-worker-1（无入口端口）"]
    end
    subgraph DataSubnet["数据子网"]
      PG[("RDS PostgreSQL :5432<br/>仅应用子网安全组可达")]
      RD[("Redis :6379<br/>仅应用子网安全组可达")]
    end
    OSS[("OSS<br/>S3 兼容端点")]
  end
  U1 -->|HTTPS| SLB --> NG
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
  U1 -. "预签名 URL 直传 / 下载（15 min）" .-> OSS
```

| 项 | 规则 |
|---|---|
| 端口暴露 | 公网只开 SLB 的 80 / 443；应用 8080、数据库 5432、Redis 6379、actuator 端口一律不对公网；worker 无入口端口 |
| 反向代理 | Nginx 承载 `web/` 静态资源；`/api/v1/**`、`/open/v1/**` 反代到 web 实例；`/actuator/**` 只允许本机与健康检查来源 |
| 双端点 | 对象存储走预签名 URL：浏览器 / 小程序凭预签名 URL **直传** OSS，不经过应用；下载同理，15 分钟过期；应用只签发与登记哈希 |
| 小程序 | 微信要求 HTTPS 与已备案域名，统一走 SLB 域名；P1 以账号密码登录，微信登录（`code2session`）随适配器在 P2 接入 |
| 配置与密钥 | 全部经环境变量注入（§5.4）；生产由云 Secret Manager 渲染为 `.env`，不入仓库 |
| 可观测 | 每实例暴露 `/actuator/prometheus` 与 `/actuator/health`；日志以 JSON 写到标准输出，由日志服务采集 |

---

## 4. 仓库目录结构

单仓（monorepo），后端 Maven 多模块 + 前端两个 pnpm 工程：

```
/
├── README.md                  # 仓库说明：布局、开发命令、文档权威顺序（M0 创建）
├── DESIGN.md                  # 设计令牌、组件准入、壳层布局、页面范式（已建立）
├── plan.md                    # 产品与技术计划（已有）
├── dev-landing.md             # 本文
├── backend/                   # Spring Boot 模块化单体（Maven 多模块）
│   ├── pom.xml                # erp-parent
│   ├── app/  platform/  masterdata/  supplychain/  arap/  accounting/
│   └── Dockerfile
├── web/                       # React 管理端
│   └── Dockerfile  nginx.conf
├── miniapp/                   # uni-app 小程序（不上传镜像，产物上传微信）
├── deploy/
│   ├── compose/               # docker-compose.dev.yml（本地 PG/Redis/MinIO）、docker-compose.e2e.yml（CI 内完整栈）、docker-compose.prod.yml、.env.example
│   └── k8s/                   # P2 后迁 K8s 时的 manifests（预留目录，首期为空）
├── docs/
│   ├── api/                   # OpenAPI JSON（admin / open 分组），CI 校验与代码一致
│   └── ops/                   # 备份恢复、升级、回滚、告警 runbook
├── scripts/
│   ├── lib.sh  check.sh  dev-infra.sh  dev-server.sh  dev-web.sh  gen-api-types.sh  migrate.sh  e2e.sh
└── .github/workflows/ci.yml   # 只调用 ./scripts/check.sh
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
| `accounting` | 凭证规则引擎、滚动凭证与日终定稿、凭证复核 / 红冲、科目余额表固化、期末结转 / 跨年结转、结账编排与结账检查、账簿、法定报表、经营报表取数 | §6.4、§6.6、§7.3、Q2 |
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
│       ├── tenancy/      TenantContext · TenantLineHandler · RlsTransactionSynchronization
│       ├── security/     TokenVersionFilter · SafeAuth（二级认证）· 路径匹配常量
│       ├── datascope/    DataPermissionHandler · @DataScope · @TenantBypass
│       ├── audit/  message/  attachment/  approval/  print/  quota/  customfield/  job/  events/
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
spring:
  application.name: erp
  profiles.default: web
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:erp}
    username: ${DB_USER}
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: ${DB_POOL_MAX:20}
      minimum-idle: ${DB_POOL_MIN:2}
      connection-init-sql: SET TIME ZONE 'Asia/Shanghai'
  flyway:
    enabled: ${FLYWAY_ENABLED:true}          # 生产 profile 置 false：迁移由部署流程独立执行（§5.5）
    locations: classpath:db/migration
    out-of-order: false
  batch.jdbc.initialize-schema: never
  servlet.multipart:
    max-file-size: ${UPLOAD_MAX_FILE:50MB}
    max-request-size: ${UPLOAD_MAX_REQUEST:60MB}
  tasks.scheduling.pool.size: ${SCHED_POOL:4}

mybatis-plus:
  mapper-locations: classpath*:mapper/**/*.xml
  global-config.db-config:
    id-type: input            # ID 由应用侧生成 ULID
    logic-delete-field: deleted

app:
  role: ${APP_ROLE:web}                       # web | worker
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
  queue.max-retries: ${QUEUE_MAX_RETRIES:5}   # 异步任务重试上限，超过进入 dead
  quota.defaults: ${QUOTA_DEFAULTS:{"attachmentMb":512,"smsPerMonth":100,"ocrPerMonth":500,"exportsPerDay":50}}
  storage:
    endpoint: ${OSS_ENDPOINT}
    bucket: ${OSS_BUCKET}
    access-key: ${OSS_ACCESS_KEY}
    secret-key: ${OSS_SECRET_KEY}
    presign-ttl: ${OSS_PRESIGN_TTL:15m}
  redis:
    mode: ${REDIS_MODE:single}
    address: ${REDIS_ADDRESS:redis://localhost:6379}
  management:
    endpoints.web.exposure.include: health,info,prometheus   # 不含 quartz：首期无 Quartz（plan D17）
    metrics.tags.application: ${APP_NAME:erp}
```

`application-worker.yml` 关闭 Web 服务器（`spring.main.web-application-type: none`）并开启调度；`application-web.yml` 开启 MVC、关闭 `@Scheduled`（`app.role=web` 时 `@Scheduled` bean 不装配）。

### 5.5 数据库约定

| 项 | 约定 |
|---|---|
| 主键 | `varchar(26)` ULID，应用侧生成（`Ids.next()`），按时间有序、无中心分配、迁移友好 |
| 租户列 | 所有业务表含 `tenant_id varchar(26) not null`；所有索引（含唯一约束）以 `tenant_id` 为首列；RLS 策略按 `app.tenant_id` 过滤（plan §6.1） |
| 时间 | 全系统固定 `Asia/Shanghai`（无夏令时，恒为 +08:00）：`timestamptz` 列 + 数据库会话时区 `Asia/Shanghai` + JVM 默认时区 `Asia/Shanghai`；`created_at` / `updated_at` 由 MetaObjectHandler 填充；业务日期用 `date`，按北京日期 |
| 金额 / 数量 | `numeric(18,4)`；税率 `numeric(9,6)` |
| JSON 列 | `jsonb`，只用于：自定义字段 `custom_fields`、辅助核算维度、规则定义、审批节点定义；热查询字段不进 JSONB，单独成列并建索引；需要按 JSONB 内字段过滤时建表达式索引或生成列 |
| 乐观锁 | 可变聚合（单据、规则、主数据）含 `version int not null default 0`；`@Version`；API 以 `ETag` / `If-Match` 暴露 |
| 不可变版本表 | 科目模板、税率表、凭证规则发布版本、套餐定义：只追加，不更新、不删除；以 `valid_from` / `valid_to` 表达生效期 |
| 审计 | 业务表统一含 `created_by` / `updated_by`；`audit_log` 只追加，按年分区 |
| 分区 | **首期不分区**（用户决策，grilling Q3）。阈值：`bill_line`、`inventory_txn`、`voucher_entry`、`audit_log` 中任一表超过 5,000 万行或 20 GB 时，再按创建时间做 RANGE 年分区；届时以"新建分区父表 + 分批迁移"改造，ULID 的时间有序性支持按范围批量迁移；见 §14 R11 |
| 迁移 | Flyway，文件名 `V{yyyyMMddHHmm}__{slug}.sql`（时间戳版本，避免并行分支冲突）；**已执行文件不可修改**，只能追加；`out-of-order=false`；重复性数据（科目模板等）用 `R__*.sql`。本地开发启动时自动迁移；**生产禁用启动迁移**（`prod` profile `FLYWAY_ENABLED=false`），由部署流程中的一次性容器执行 `flyway migrate`，成功后才滚动发布（用户决策，grilling Q7） |
| 字符集 | `UTF8`，排序规则 `C`（性能），需要语言排序的字段另设 `collate "zh_CN"` |

---

## 6. 前端工程结构

**引导策略**：干净初始化（Vite + React + TS 模板），不复制任何既有 shell；shadcn/ui 以 CLI 加入、组件源码进仓库；`DESIGN.md`（项目专属版，已建立）为设计唯一真相；M0 按其 §2 把令牌落到 `web/src/styles/` 与 `miniapp/src/styles/tokens.scss`，页面级规格按 `DESIGN.md` 产出。

```
web/src/
├── app/                      # 启动、路由装配、全局 Provider（QueryClient、Toast）与会话 Store（Zustand）
│   ├── main.tsx  router.tsx  providers.tsx
│   └── shell/                # AppShell：侧栏 + 顶栏 + 面包屑；页面标题由壳层持有
├── shared/
│   ├── api/                  # openapi-fetch 客户端、schema.d.ts（生成物，禁改）、错误映射
│   ├── components/           # 跨 feature 的通用组件（基于 shadcn/ui 组合）
│   ├── hooks/                # useTenant、usePermission、useOptimisticMutation（ETag）
│   ├── lib/  config/  utils/
├── features/
│   ├── auth/                 # 登录、租户切换、二次验证
│   ├── dashboard/            # 极简首页（plan Q34）
│   ├── masterdata/  purchase/  sales/  inventory/  arap/  accounting/  reports/  system/
│   │   └── <feature>/
│   │       ├── api/          # 本 feature 的查询与变更（TanStack Query hooks）
│   │       ├── components/
│   │       ├── pages/        # 路由页面（.tsx）；JSX 中不得出现 h1–h6
│   │       ├── routes.tsx    # 本 feature 的路由片段，由 app/router.tsx 聚合
│   │       └── utils/  types/
└── styles/                   # Tailwind 与设计令牌入口
```

| 关注点 | 规则 |
|---|---|
| 路由与壳层 | 页面只负责内容区；标题、面包屑、返回由 `AppShell` 持有；feature 内 `routes.tsx` 聚合到 `app/router.tsx` |
| 状态分工 | 服务端状态只走 TanStack Query（缓存键强制包含 `tenantId`，切换租户即清空缓存）；Zustand 只放会话、当前租户、UI 偏好 |
| 契约类型 | `scripts/gen-api-types.sh`：从运行中的应用导出 OpenAPI → `openapi-typescript` 生成 `shared/api/schema.d.ts`；任何手写 DTO 与之重复即违规 |
| 设计守护 | 根 `DESIGN.md` 定义语义色令牌、字号层级、组件准入规则、壳层布局，以及 React 工程范式（依赖方向、数据流、路由 `handle`、组件规则，见其 §7）；`web/` 与 `miniapp/` 共用同一令牌表 |
| 自定义 ESLint 规则（CI 强制） | `no-raw-color-class`：`className` 内禁止裸 `bg-[#xxxxxx]` 与调色板类名，只允许语义令牌类；`no-page-heading`：`features/**/pages` 的 JSX 内禁止 `<h1>`–`<h6>`；`no-direct-fetch`：禁止直接调用 `fetch` / `axios`，只能用 `shared/api` 客户端 |
| 金额展示 | API 金额为十进制字符串，前端用 `decimal.js` 格式化，不经 `Number()` |
| 国际化 | 首期仅 zh-CN，文案集中到 `shared/config/messages.ts`，为 P4 多语言留口 |
| 主题 | 深色模式进 P1（plan V0.15）：Web 端浅 / 深 / 跟随系统三态，`<html class="dark">` 切换，默认跟随系统，选择经 Zustand `persist` 存 localStorage；浅 / 深两套 Token 均在 M0 落地，`no-raw-color-class` 守护无硬编码亮色（`DESIGN.md §2.2、§7.6`） |

`miniapp/` 与 `web/` 同构（`app / shared / features`），首期只含 `auth` 与 `dashboard` 两个 feature 的最小实现；登录为账号密码，微信登录只保留接口与桩；开启 `darkmode: true` 跟随系统深色，Token 值与 Web 深色一致，不提供手动切换。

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
- MyBatis-Plus `TenantLineInnerInterceptor` 对所有 `tenant_id` 表自动追加条件；`RLS_ENABLED` 时 `RlsTransactionSynchronization` 在事务开始时于当前连接执行 `SET LOCAL app.tenant_id`，PostgreSQL 策略据此过滤。**所有数据访问都必须在事务内**（只读用 `@Transactional(readOnly = true)`），否则 RLS 变量为空将被策略拒绝——这是有意的失败关闭。
- `platform` 维护的 exempt 表（`tenant`、`flyway_schema_history`、`event_publication`、`shedlock`）不建 RLS 策略。
- 定时任务：任务参数携带 `tenantId`（或按租户迭代），执行前显式设置上下文；忘记设置的后果是该任务看不到任何数据，而非越权。

### 8.2 单据审核的原子性与事件

`BillService.approve(billId)` 在**一个事务**内：状态机校验 → 期间校验（按业务日期）→ `BillLink` 反写 → 库存事务（出入库类）→ 往来款（出入库即挂账，plan Q1）→ 写 `event_publication`。事务提交后由 Modulith 投递 `BillApproved`，`accounting` 消费并生成凭证（独立事务）。凭证生成的幂等键为 `(event_id)`，`voucher_entry_source` 上有唯一约束。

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
- `TokenVersionFilter` 在 `BearerTokenAuthenticationFilter` 之后比对 `user.token_version`（Redis 缓存，变更即失效）。
- 令牌生命周期（用户决策，grilling Q5）：access JWT 30 min + refresh token 30 天；refresh token 以哈希存 Redis，每次刷新即轮换（旧 token 立即失效），并随 `user.token_version` 一同失效；小程序与 Web 同一套。小程序端 refresh token 存本地存储（`uni.setStorageSync`），access token 只存内存。
- 二级认证：敏感操作要求 `X-Safe-Token`（重新输入密码或验证码换取，Redis 存 5 min），`@PreAuthorize("… and @safeAuth.verified()")`。
- 登录失败限速：Redis 计数 `(account, ip)`，超限 429。

### 8.8 数据范围拦截器

`DataPermissionHandler` 从 `SecurityContext` 读取当前用户的数据范围（全部 / 本部门 / 本人 / 指定仓库），对带 `@DataScope` 注解的 Mapper 方法注入 `WHERE` 条件；销售员角色强制附加 `hide_cost = true`，由字段级序列化器剥离成本与毛利字段（plan Q15）。

### 8.9 对象存储与附件

预签名 PUT 直传（15 min），对象键 `{tenantId}/{yyyyMM}/{ulid}.{ext}`；`attachment` 表记录 `sha256`，同哈希去重；原件不可覆盖，新版本即新对象；导出文件 7 天生命周期过期。

### 8.10 可观测性

- JSON 日志（logstash-logback-encoder），字段含 MDC；时间戳为北京时间（ISO-8601，`+08:00`）；`traceId` 取自 `X-Request-ID` 或自动生成并回写响应头。
- 指标：`erp_bill_approved{type}`、`erp_voucher_generated{type}`、`erp_report_seconds{name}`、`erp_rls_denied_total`、`erp_job_run{job,result}`、`erp_event_lag_seconds`。
- 告警：错误率、任务失败、事件积压、RLS 拒绝突增、报表 P95 超阈值。
- 日志与指标的落地（用户决策，grilling Q9）：应用只写 stdout，生产由阿里云 SLS 采集——这是基础设施层选择，换云只换采集端，代码不依赖云厂商；等保审计日志直接对接 SLS。指标用 Prometheus + Grafana 首期自建在 ECS，告警规则进 Grafana。

### 8.11 异步任务的可靠队列

- **真相在 PostgreSQL**（用户决策，grilling Q6）：导入导出、识别、对账等用户触发的异步任务先写 `job`（`queued`），再向 Redisson 投递一条"唤醒"消息；worker 收到唤醒后从 `job` 表领取（`queued → running`，乐观锁防止重复领取）。
- **丢失兜底**：Redis 丢消息不影响任务——worker 启动时扫描 `queued`，并由定时任务每 5 分钟补扫长时间未被领取的 `queued` 与超时的 `running`（超时阈值按任务类型配置）。
- **重试**：失败按指数退避重试，超过 `app.queue.max-retries`（默认 5）置为 `dead` 并告警，可人工重放。
- **场景**：用户上传 5,000 行商品导入时 Redis 故障——任务仍在 `job` 表，恢复后被补扫领取；界面状态来自 `job` 表，不会出现永远"处理中"。

---

## 9. 接口约定

| 项 | 约定 |
|---|---|
| 前缀 | `/api/v1/**`（用户会话 JWT）；`/open/v1/**`（P3，API Key / OAuth2，独立 `SecurityFilterChain`）；`/actuator/**`（仅内网） |
| 信封 | `{ "code": "OK", "message": "...", "data": …, "traceId": "…" }`；错误时 `data` 为 `null` 或 `errors` |
| 错误码与状态 | 400 `ERR-VALIDATION`；401 `ERR-UNAUTHENTICATED`；403 `ERR-FORBIDDEN`；404 `ERR-NOT_FOUND`；409 `ERR-CONFLICT`（版本冲突）；422 `ERR-BUSINESS_RULE`（如负库存、超信用）；429 `ERR-RATE_LIMITED`；500 `ERR-INTERNAL` |
| 校验错误 | `errors: [{ "field": "lines[0].qty", "message": "…", "rule": "positive" }]` |
| 分页 | 请求 `page=0&size=20&sort=createdAt,desc`（零基）；响应 `{ "items": […], "total": 123, "page": 0, "size": 20 }`；单页上限 200 |
| 乐观并发 | 可变资源的 GET 返回 `ETag: "<version>"`；PUT / PATCH 必须带 `If-Match`，不匹配返回 409 并附最新版本 |
| 幂等 | 创建类 POST 支持 `Idempotency-Key`，24 h 内重复请求返回首次结果 |
| 时间与金额 | 时间 ISO-8601 固定偏移 `+08:00`（`2026-12-31T10:00:00+08:00`），日期 `2026-12-31`；金额与数量为十进制**字符串**（`"amount": "1234.50"`）；ID 为字符串 |
| 二级认证 | 敏感操作需 `X-Safe-Token` 头 |
| 认证端点 | `POST /api/v1/auth/login` 返回 access + refresh；`POST /api/v1/auth/refresh` 轮换 refresh；`POST /api/v1/auth/logout` 递增令牌版本 |
| OpenAPI | springdoc 按 `admin` / `open` 分组导出至 `docs/api/openapi-{group}.json`；CI 校验与代码一致 |

---

## 10. 开发环境

| 工具 | 版本 |
|---|---|
| JDK | Temurin 21 |
| Maven | 3.9（经 `mvnw`，无需本机安装） |
| Node.js | 22 LTS |
| pnpm | 10 |
| Docker | Docker Desktop 24+（Compose v2） |
| Git | 2.4x |
| 微信开发者工具 | 最新稳定版（仅小程序开发时） |

```bash
./scripts/dev-infra.sh        # 启动本地 PostgreSQL 17 / Valkey / MinIO（deploy/compose/docker-compose.dev.yml）
./scripts/dev-server.sh       # mvnw spring-boot:run -Dspring-boot.run.profiles=local（自动跑 Flyway，含 dev 数据初始化）
./scripts/dev-web.sh          # pnpm --dir web dev（Vite，代理 /api 到 :8080）
./scripts/gen-api-types.sh    # 导出 OpenAPI 并生成 web/ 与 miniapp/ 的 schema.d.ts
./scripts/check.sh            # 唯一验证入口：格式、编译、架构边界、单测、前端 lint/typecheck/test/build、契约漂移、漏洞扫描
```

- `.env.example` 列全所有环境变量与示例值；`cp .env.example .env` 后本地即可启动；CI 从 `.env.example` 校验"配置项与代码一致"。
- `local` profile：MinIO、本地 Redis、`RLS_ENABLED=true`（本地也开 RLS，避免"本地能跑、线上被拒"）。
- 开发种子数据（演示租户、管理员、小企业会计准则科目模板）由 `local` profile 的初始化器写入；科目模板本身是生产数据，放在 `R__chart_templates.sql`。
- 外部服务：P1 无真实调用；测试一律 WireMock；任何自动化测试都不得依赖外部 API。

---

## 11. 部署方案

| 环境 | 编排 | 说明 |
|---|---|---|
| 开发 | `deploy/compose/docker-compose.dev.yml` | 只起 PostgreSQL 17、Valkey、MinIO；应用在本机运行 |
| 生产（首期） | `deploy/compose/docker-compose.prod.yml` on ECS | `nginx` + `app-web ×2` + `app-worker ×1`；数据库、Redis、OSS 用阿里云托管；`.env` 由 Secret Manager 渲染；`FLYWAY_ENABLED=false` |
| E2E（CI） | `deploy/compose/docker-compose.e2e.yml` | GitHub Actions 内起完整栈，每次运行全新数据库，不依赖阿里云 |
| 生产（P2 后） | `deploy/k8s/` on ACK | 同一镜像、同一环境变量；增加 HPA、滚动发布、PodDisruptionBudget |

**镜像**：`backend/Dockerfile` 多阶段——`maven:3.9-eclipse-temurin-21` 构建 → `eclipse-temurin:21-jre-jammy` 运行；JVM 参数 `-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError -Duser.timezone=Asia/Shanghai`；非 root 用户。`web/Dockerfile`——`node:22-alpine` 构建 → `nginx:1.27-alpine` 运行。所有第三方镜像 tag 在 `deploy/compose/*.yml` 中固定到具体版本。

**发布流程**：CI 构建并推送以 git SHA 为 tag 的镜像到 ACR → `scripts/migrate.sh` 以一次性容器单独跑 Flyway（应用实例不执行迁移）→ `docker compose up -d` 滚动替换 web 实例 → 健康检查通过后替换 worker。

**数据库变更纪律**：迁移必须向后兼容（expand / contract：先加列与双写，再切读，最后删旧），保证新版本迁移后旧版本实例仍能运行，以支持零停机与回滚。

**备份与恢复**（runbook：`docs/ops/backup-restore.md`）：RDS 自动备份 + WAL 归档，PITR 窗口 7 天；OSS 开启版本控制；每季度在隔离环境做一次恢复演练并记录 RTO。

**回滚**（runbook：`docs/ops/rollback.md`）：重新部署上一镜像 tag；已执行的迁移不回滚，靠向后兼容保证。

**安全基线**：TLS 1.2+、HSTS、安全响应头由 Nginx 统一注入；管理入口（actuator）仅内网；密钥只在环境变量；等保二级测评项对照表放 `docs/ops/compliance.md`。

---

## 12. 测试策略

| 层 | 工具 | 覆盖重点 | CI 门禁 |
|---|---|---|---|
| 单元测试 | JUnit 5 + AssertJ | 纯函数：凭证规则求值、价税分离、移动加权、结转、取价优先级、编号规则、状态机 | 必跑；领域包 ≥ 70% |
| 模块边界 | Spring Modulith `verify()` + ArchUnit | DAG 方向、`internal` 不可见、无循环；Mapper 自定义 SQL 必带 `@DataScope` / `@TenantBypass` | 必跑 |
| 集成测试 | Spring Boot Test + Testcontainers（PostgreSQL / Valkey / MinIO） | 单据审核原子性、滚动凭证与定稿、部分红冲、结账全流程、RLS 双租户交叉、数据范围、令牌版本强制下线、ShedLock 去重 | 必跑（PR 跑核心子集，主干跑全量） |
| 契约 | springdoc 导出 vs `docs/api/*.json`；WireMock | OpenAPI 漂移检测；适配器契约与重试 | 必跑 |
| 前端 | Vitest + React Testing Library；ESLint 自定义规则 | hooks、金额格式化、主题三态切换与持久化、三条设计规则 | 必跑 |
| E2E | Playwright；环境为 GitHub Actions 内用 `docker-compose.e2e.yml` 起的完整栈（PostgreSQL / Valkey / MinIO / app / nginx），每次运行全新数据库，不依赖阿里云（用户决策，grilling Q8） | 注册 → 建账 → 采购 → 销售 → 结账 → 报表 主链路 | 每次主干构建必过；staging 只用于人工验收与压测 |
| 压测 | k6 | 报表 P95 < 3 s @ 10 万行；单据审核吞吐 | M0 S7 与每个里程碑末 |
| 安全 | osv-scanner、Trivy、gitleaks | 依赖漏洞、许可证清单、镜像扫描、密钥 | 必跑；高危 0 |

测试数据的租户隔离用固定双租户夹具（`TenantA` / `TenantB`），任何新 Mapper 的交叉测试由 ArchUnit 规则强制生成对应测试占位（M0 S2 决定是否可行，否则由代码审查清单兜底）。

---

## 13. 分阶段落地计划

| 阶段 | 内容概要 | 依赖 |
|---|---|---|
| **M0** 工程骨架与技术验证 | 仓库布局、`scripts/`、CI、`README.md`、`DESIGN.md` 令牌落地、Compose、基础骨架；技术验证 S1–S9 | — |
| **M1.1** 平台与主数据 | 租户 / 用户 / 成员 / 角色 / 数据范围 / 审批流 / 消息 / 附件 / 套餐与限额 / 自定义字段；深色模式切换；主数据全部；期初建账与导入 | M0 |
| **M1.2** 供应链与往来 | 单据引擎；采购 / 销售 / 库存核心；应收应付、核销、信用；成本基础 | M1.1 |
| **M1.3** 会计与报表 | 凭证引擎、滚动凭证与定稿、复核 / 红冲、科目余额表、结账编排与检查、跨年结转、账簿、三大报表、经营报表、极简首页 | M1.2 |
| **M1.4** 上线准备 | 小程序骨架（登录 / 首页）、等保二级测评、备份恢复演练、监控告警、生产 Compose | M1.3 |
| **M2** 财务成熟（plan §13 P2） | 出纳、资产、薪酬、费控、开票、纳税；小程序审批与报销；外部适配器实装 | M1；需先过 grilling |
| **M3 / M4** | 按 plan §13；技术预留见下 | M2 |

### M0 工程

- 按 §4 建仓；`backend/` 六个 Maven 模块骨架（含 `package-info` 与 `ModuleStructureTest`）；`web/`、`miniapp/` 初始化并接入三条自定义 ESLint 规则。
- `scripts/lib.sh` + `check.sh`（§10）；`.github/workflows/ci.yml` 只调用 `check.sh`。
- `README.md`：仓库布局、不可违反的约定（§1.3）、脚本命令、文档权威顺序 `plan.md > DESIGN.md > dev-landing.md > code`，并写明 `blueprint.md` 不属于本产品。
- `DESIGN.md` 已建立（晴空透亮 / 深空净夜；OKLCH 语义令牌、状态与图表色板、字体与金额排版、shadcn/ui 准入、七类页面范式、React 工程范式）；M0 将浅 / 深两套令牌落到 `web/src/styles/` 与 `miniapp/src/styles/tokens.scss`。
- `deploy/compose/docker-compose.dev.yml` + `.env.example`；Flyway 第一批迁移（租户、用户、`shedlock`、`event_publication`、RLS 基础策略函数）。
- 基础骨架：登录、`TenantContext`、拦截器链、统一信封、OpenAPI 分组、健康检查。

### M0 技术验证（S1–S9）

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

S1–S9 的通过 / 不通过结论一律回写到本文对应章节（§1.4 基线、§2 版本锁定、§8 实现要点、§14 风险），未通过的项在本阶段内替换方案，不得带入 M1。

### M1.1 平台与主数据

- **后端**：`platform` 全部能力，含账号密码登录与短信 / 微信登录适配器的接口和 WireMock 桩；`masterdata` 全部实体与导入；科目模板（小企业会计准则默认、企业会计准则可选，plan Q8）；税率表（系统级、带生效期，plan Q23/Q30）；期初余额与试算平衡（plan Q35）。
- **前端**：登录 / 租户切换 / 二次验证；主数据全部页面；期初建账向导；系统管理（成员、角色、审批流配置、用量限额）。
- **基础设施**：生产 Compose 骨架、Secret 注入、Prometheus 采集。
- **交付物**：可注册、可建账、可录期初并试算平衡的空系统。
- **端到端验收**：注册租户 → 选择纳税人资格与会计准则 → 导入客户 / 供应商 / 商品 → 录入期初 → 试算平衡 → 账套启用。

### M1.2 供应链与往来

- **后端**：`supplychain` 单据引擎、采购 / 销售 / 库存核心、赠品行与折扣、批次、预留与锁库、成本（移动加权 / 月末一次加权）、暂估红冲回估；`arap` 挂账、收付款、核销、账龄、信用。
- **前端**：采购、销售、库存、往来全部页面；单据列表 / 详情 / 转换；打印模板（固定）。
- **交付物**：出入库即挂账、库存实时正确的业务闭环。
- **端到端验收**：plan §13 P1 的采购链路与销售链路（含出库即产生应收、赠品行与折扣正确入账）；超信用销售订单可走审批；负库存默认被拒。

### M1.3 会计与报表

- **后端**：`accounting` 凭证引擎、滚动凭证与定稿、复核 / 红冲、科目余额表、结账编排与检查、跨年结转、账簿、三大报表、经营报表取数；`job/VoucherFinalizeJob`、成本与校验任务。
- **前端**：凭证、账簿、三大报表、商品 / 客户毛利表、销售员业绩表、极简首页、结账向导。
- **交付物**：plan §13 P1 的全部验收成立：三大报表与手工账一致、三张经营报表与账面一致、下钻到单据、阻断项存在时无法结账、反审核只红冲对应部分。
- **端到端验收**：完整走完 plan 附录 B 的 B1–B3、B6。

### M1.4 上线准备

- **后端 / 基础设施**：小程序最小实现——账号密码登录 + 极简首页四个数字；微信登录只保留适配器接口与 `code2session` 桩，不做真实接入、不在 M1 验证微信登录链路（用户决策）；监控告警接入；备份恢复演练；等保二级测评与整改；灰度租户。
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
| R11 | 数据量增长超出预期，单表过大（首期不分区） | 查询与报表退化 | 监控四张大表的行数与体积；达到 5,000 万行 / 20 GB 阈值即启动分区改造（§5.5），ULID 时间有序支持分批迁移 |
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
| 分支 | 主干开发（trunk-based）：`main` 受保护；短生命周期分支 `feat/<module>-<slug>`、`fix/<slug>`；存活 ≤ 3 天 |
| 提交 | Conventional Commits，scope 用模块名：`feat(accounting): rolling voucher finalize`、`fix(supplychain): negative stock guard` |
| 发布 | tag `v<milestone>.<patch>`（如 `v1.3.0` 对应 M1.3）；CHANGELOG 按 milestone 记录；镜像 tag = git SHA |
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
| 租户、用户、成员（§3、§6.1） | `tenant`、`user`、`membership` | `platform/tenancy`、`platform/internal` | `web/src/features/auth`、`features/system` |
| 角色、权限点、数据范围（§6.7） | `role`、`permission`、`role_permission` | `platform/datascope`、`platform/internal` | `features/system` |
| 令牌版本号强制下线、二级认证（§6.7、D14） | `user.token_version`、Redis `safe-auth:*` | `platform/security`、`app/config` | `features/auth` |
| 套餐开关与用量限额（§6.1） | `tenant.plan`、`tenant.quota` | `platform/quota` | `features/system` |
| 审批流（§6.8） | `approval_flow`、`approval_instance` | `platform/approval` | `features/system`、`miniapp`（P2） |
| 消息、附件、审计（§6.8） | `message`、`attachment`、`audit_log` | `platform/message`、`attachment`、`audit` | `shared/components` |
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
| 经营报表、极简首页（Q34） | 读 `bill_line`、`inventory_txn`、`receivable_payable` | `accounting/report`（取数） | `features/reports`、`features/dashboard` |
| 期初建账与导入（Q16、Q35） | `opening_balance`、`import_batch` | `masterdata`；`app/job`（Spring Batch） | `features/masterdata`（建账向导） |
| 发票与开票勾稽（§7.7、Q17–Q28，P2） | `invoice`、`invoice_line`、`invoice_match`、`red_invoice_pending` | `invoicing`（P2 新模块） | `features/invoicing`（P2） |
| 外部适配器（§6.9） | `adapter_config`、`adapter_call_log` | `platform/adapters` | — |
| 开放平台（§6.10，P3） | `api_key`、`webhook_endpoint` | `openapi`（P3 新模块） | — |
