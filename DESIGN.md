# 小微企业 ERP UI 设计规范与工程范式（DESIGN.md）

> **设计主题**：晴空透亮（Airy Daylight） / 深空净夜（Deep Slate Night）
> **适用范围**：`web/`（React 管理端）与 `miniapp/`（uni-app 小程序）的全部页面、模式组件、shadcn/ui 控件
> **权威地位**：本文件是前端视觉、交互与工程范式的唯一事实源（Single Source of Truth）。产品语义以 `plan.md` 为准；文档权威顺序 `plan.md > DESIGN.md > dev-landing.md > code`。仓库根目录的 `blueprint.md` 属于另一产品，不在本产品权威链内。
> **协作约束**：人类开发者与 AI 编程助手在**新增页面、修改样式、通过 `shadcn` CLI 引入新控件、引入新的状态或数据流写法**前，必须先遵循本规范。页面级设计规格依据本文产出，放在 `docs/ui-ux/<feature>.md`；本文只定系统级规则。
> **版本**：V2.4（2026-12-31，React 版；深色模式纳入 P1；经 dev-landing 二轮 grilling 对齐术语、状态码与 workspace 结构；经 m0-plan grilling 调整 Logo 确定时点、`no-raw-color-class` 级别，并统一「三大报表」「工作台」为规范名；V2.4 记入品牌名「马克」与英文名 MarkStar）。V1 为 Vue 3 版及其 React 补丁版，已被本版取代。

---

## 1. 产品定位与视觉气质

本产品是**面向小微企业的业财税一体化 SaaS**（plan §0）：采购、销售、库存、往来、凭证、结账、报表在一条链路上贯通。界面同时承载三类高频场景：

1. **高密度单据与账表**：单据明细网格、凭证分录、账簿与三大报表追求高信噪比，不能靠"高饱和实心块 + 1px 硬黑框"堆砌层次，而应通过**色温面差、轻透语义徽章、微弱阴影与克制留白**建立秩序。
2. **经营者看板**：工作台与经营报表面向老板，数字要大而准、一眼可读，可下钻到单据。
3. **数字优先，可核对**：财务数据的第一要求是**可核对**——金额右对齐、千分位、负数红字加括号、合计行位置固定、任一报表数字可逐级下钻到凭证与单据（plan Q4）。

### 五大核心设计原则

| 原则 | 含义 | 反模式（禁止） |
| :--- | :--- | :--- |
| **1. 靠"面"托起，不靠"线"硬切** | 用极浅冷蓝灰壳层（`--sidebar`）托起纯白画布（`--background`），弱化分割线透明度（`/50`–`/70`）；单据明细网格零竖向网格线 | 侧栏、顶栏、画布同为纯白，全靠 `1px solid` 灰线画"框中框"；明细表格铺满竖线 |
| **2. 冷调净透，拒绝死灰与死黑** | 中性色统一带极微弱冷蓝偏色（Hue `250°–258°`），正文用深靛蓝灰替代纯黑 | 使用无色温 `zinc`/`neutral` 死灰或 `#000`/`#09090B` 纯黑文字 |
| **3. 一主一辅，语义克制** | **清透钴蓝**为唯一全局主色；**靛紫微光（`--ai-accent`）仅预留给 P2 之后的 AI 识别与智能凭证**，P1 不使用；状态徽章一律"浅底微边 + 状态点" | 全局混用深青绿与高饱和紫；表格整列铺满高饱和实心徽章；把 AI 点缀色用于普通强调 |
| **4. 字体分工，呼吸有度** | 正文与界面回归无衬线体（`Inter Variable` + 系统无衬线中文）；等宽体仅用于单据编号、凭证字号、科目编码、商品编码与 ID；`tabular-nums` 用于一切金额、数量、余额、百分比 | 全局 `html { font-mono }` 导致界面拥挤呆板；金额列用比例数字导致无法对齐；随意硬编码非体系字号 |
| **5. 状态显性，边界清楚** | 单据 / 凭证 / 期间 / 任务的状态一律用 `StatusBadge` 显性呈现；无权限的列与按钮**不渲染**而非禁用；状态不允许的操作禁用并用 Tooltip 说明原因 | 用颜色单独传达状态；把无权限按钮灰掉让用户猜测；已结账期间仍可点进编辑 |

---

## 2. 色彩系统（OKLCH Token 架构）

全部颜色定义收敛在 `web/src/styles/` 的 Tailwind 入口样式表（`:root`、`.dark` 与 `@theme inline`），采用 **OKLCH 感知均匀色彩空间**；小程序把同一组 Token **值**映射为 `miniapp/src/styles/tokens.scss` 的 CSS 变量。**业务代码严禁硬编码 Hex 值或原始 Tailwind 调色板类名（如 `bg-violet-600`、`border-gray-200`、`text-gray-900`）**，必须消费语义 Token。

### 2.1 浅色模式（默认 · Airy Daylight）

| 语义角色 | CSS 变量 | OKLCH 值 | 近似 Hex | 用途说明 |
| :--- | :--- | :--- | :--- | :--- |
| 主画布背景 | `--background` | `oklch(1 0 0)` | `#FFFFFF` | 主工作区纯白底板 |
| 主文字（墨蓝灰） | `--foreground` | `oklch(0.225 0.024 256)` | `#182235` | 正文、标题、核心数据（对比度 > 14:1） |
| 卡片表面 | `--card` | `oklch(1 0 0)` | `#FFFFFF` | 内容卡片、表格外框 |
| 浮层表面 | `--popover` | `oklch(1 0 0)` | `#FFFFFF` | 弹层/菜单配合 `bg-popover/85 backdrop-blur-xl` |
| **壳层/侧栏底色** | `--sidebar` | `oklch(0.966 0.008 252)` | `#F1F5FA` | 主侧栏底色，与右侧全铺纯白画布自然拉开面差 |
| 侧栏选中态背景 | `--sidebar-accent` | `oklch(1 0 0)` | `#FFFFFF` | 选中导航项浮起白底胶囊（配合微阴影） |
| 侧栏选中态文字 | `--sidebar-accent-foreground` | `oklch(0.50 0.20 262)` | `#1D4ED8` | 选中导航项文字与图标着色 |
| 侧栏分割线 | `--sidebar-border` | `oklch(0.91 0.012 252 / 65%)` | `#DCE4F0` | 极淡弱化边线 |
| **全局品牌主色** | `--primary` | `oklch(0.546 0.215 262.8)` | `#2563EB` | 主操作按钮、激活链接、下钻链接、关键强调（白字对比度 5.1:1） |
| 主色前景色 | `--primary-foreground` | `oklch(0.99 0.004 255)` | `#FAFCFF` | 主色按钮文字 |
| 主色柔底 | `--primary-soft` | `oklch(0.955 0.025 256)` | `#EFF6FF` | 选中态淡底、悬停轻高亮、KPI 图标圆块 |
| **AI 专属点缀色** | `--ai-accent` | `oklch(0.56 0.205 278)` | `#5B5CE6` | **仅限** P2+ 的 AI 识别、智能凭证标识；P1 不使用 |
| AI 柔底 | `--ai-accent-soft` | `oklch(0.956 0.026 278)` | `#F1F0FF` | 同上 |
| 次级表面 | `--secondary` | `oklch(0.962 0.009 252)` | `#EFF3F9` | 次级按钮、Segmented Tabs 轨道、无框搜索底 |
| 次级前景色 | `--secondary-foreground` | `oklch(0.28 0.024 256)` | `#243248` | 次级按钮与标签文字 |
| 柔化背景 | `--muted` | `oklch(0.965 0.007 252)` | `#F2F5FA` | 表头淡底、合计行底、只读区域 |
| 辅助文字 | `--muted-foreground` | `oklch(0.515 0.022 254)` | `#607089` | 说明、时间戳、表头文字（对比度 4.9:1） |
| 悬停强调表面 | `--accent` | `oklch(0.955 0.012 254)` | `#EBF0F8` | 菜单项/列表行 Hover 底色 |
| 全局边框 | `--border` | `oklch(0.915 0.011 252)` | `#DFE6F0` | 卡片、表格外框（内部细线常用 `border-border/60`） |
| 输入框边框 | `--input` | `oklch(0.89 0.014 252)` | `#D6DFEC` | 默认表单输入框边线 |
| 聚焦光环 | `--ring` | `oklch(0.60 0.19 260)` | `#3B82F6` | 统一配合 `/25`–`/35` 透明度使用 |
| 危险操作色 | `--destructive` | `oklch(0.577 0.22 25)` | `#DC2626` | 删除、作废、失败、严重告警、**负数金额红字** |
| 品牌 Logo 渐变起 | `--brand-mark-start` | `oklch(0.546 0.215 262.8)` | `#2563EB` | 仅 `BrandMark` 使用（清透钴蓝 →）；语义独立，不借作他用 |
| 品牌 Logo 渐变止 | `--brand-mark-end` | `oklch(0.56 0.205 278)` | `#5B5CE6` | 仅 `BrandMark` 使用（→ 靛紫）；与 `--ai-accent` 同值但语义独立 |

### 2.2 深色模式（Deep Slate Night）

**P1 交付范围**（用户决策，plan V0.15）：Web 端提供浅色 / 深色 / 跟随系统三态切换，小程序跟随系统。深色模式同步保持冷蓝灰基调，拒绝纯黑 `#000000` 与死灰 `zinc-900`：

| 语义角色 | CSS 变量 | OKLCH 值 | 用途说明 |
| :--- | :--- | :--- | :--- |
| 壳层/侧栏底色 | `--sidebar` | `oklch(0.165 0.016 258)` | 深海石板壳层 |
| 主画布背景 | `--background` | `oklch(0.195 0.018 258)` | 比侧栏略亮 3%，在深色下同样"托起画布" |
| 卡片/浮层 | `--card` / `--popover` | `oklch(0.228 0.019 258)` | 轻微抬升层级 |
| 主文字 | `--foreground` | `oklch(0.955 0.008 252)` | 柔和冷白，避免纯白刺眼 |
| 辅助文字 | `--muted-foreground` | `oklch(0.69 0.020 254)` | 清晰可读的冷灰 |
| 品牌主色 | `--primary` | `oklch(0.64 0.195 258)` | 深底上适度提亮，确保对比度 |
| AI 专属点缀色 | `--ai-accent` | `oklch(0.68 0.18 278)` | 柔和电光靛紫 |
| 边框 | `--border` | `oklch(0.95 0.015 255 / 11%)` | 极细半透明冷白微边 |
| 侧栏选中态 | `--sidebar-accent` | `oklch(0.26 0.024 258)` | 浮起深蓝灰胶囊 |
| 柔化背景 | `--muted` | `oklch(0.25 0.018 258)` | 表头、合计行底 |
| 品牌 Logo 渐变起 / 止 | `--brand-mark-start` / `--brand-mark-end` | `oklch(0.93 0.015 255)` / `oklch(0.86 0.035 278)` | 深色下转为偏冷白微光 |

### 2.3 状态语义色板（Tinted Soft Status System）

所有业务状态**禁止使用实心高饱和胶囊**，统一使用 5 组轻透语义 Token。Token 定义（浅色模式；深色模式按右列）：

| 语义档位 | 适用业务状态 | Token（浅色：文字 / 底色） | 深色模式样式 |
| :--- | :--- | :--- | :--- |
| **`success`** | 已审核、已完成、已复核、试算平衡、导入成功、结账检查通过 | `--status-success: oklch(0.50 0.14 156)` / `--status-success-bg: oklch(0.962 0.035 156)` | `bg-emerald-500/15 text-emerald-300 ring-emerald-400/25` |
| **`info`** | 审批中以外的进行态：部分执行、凭证已定稿、任务处理中（配呼吸圆点） | `--status-info: oklch(0.50 0.18 255)` / `--status-info-bg: oklch(0.955 0.03 255)` | `bg-blue-500/15 text-blue-300 ring-blue-400/25` |
| **`warning`** | 审批中、待处理、校验警告、结账提示项、库存预警、临期 | `--status-warning: oklch(0.55 0.13 65)` / `--status-warning-bg: oklch(0.965 0.05 85)` | `bg-amber-500/15 text-amber-300 ring-amber-400/25` |
| **`danger`** | 失败、错误、死信、负库存、试算不平衡、阻断项、已红冲 | `--status-danger: oklch(0.577 0.22 25)` / `--status-danger-bg: oklch(0.96 0.03 25)` | `bg-rose-500/15 text-rose-300 ring-rose-400/25` |
| **`neutral`** | 草稿、已关闭、已作废、已结账（带锁图标）、排队中、无数据 | `--status-neutral: var(--muted-foreground)` / `--status-neutral-bg: var(--muted)` | `bg-slate-400/12 text-slate-300 ring-slate-400/20` |

上表「适用业务状态」列就是业务状态到 tone 的**权威映射**：页面级规格遇到新状态时必须先归入这 5 档，不得新增色值或第 6 档。业务组件只写 `<StatusBadge tone="success" dot>`，不得自己拼 `bg-status-*` 类；浅色 / 深色两套样式只存在于 `StatusBadge` 内部。

### 2.4 图表色板（Chart Palette）

工作台与经营报表的图表（销售趋势、毛利趋势、应收账龄分布、客户 / 商品排行）只允许消费以下 5 个 Token，禁止使用图表库默认的橙棕 / 彩虹色板：

| Token | 色相 | 浅色模式 OKLCH（近似 Hex） | 深色模式 OKLCH | 典型用途 |
| :--- | :--- | :--- | :--- | :--- |
| `--chart-1` | 钴蓝 | `oklch(0.546 0.215 262.8)`（`#2563EB`） | `oklch(0.70 0.16 262)` | 第一序列：销售额、资产 |
| `--chart-2` | 天青 | `oklch(0.64 0.13 215)`（`#2BA3E3`） | `oklch(0.76 0.11 215)` | 第二序列：毛利、负债 |
| `--chart-3` | 靛紫 | `oklch(0.56 0.205 278)`（`#5B5CE6`） | `oklch(0.72 0.15 278)` | 第三序列：成本、所有者权益 |
| `--chart-4` | 翠绿 | `oklch(0.60 0.15 156)`（`#22B07D`） | `oklch(0.74 0.13 156)` | 第四序列 / 正向对比 |
| `--chart-5` | 琥珀 | `oklch(0.72 0.15 75)`（`#F5A524`） | `oklch(0.80 0.13 80)` | 第五序列 / 预警对比 |

图表底色透明、网格线 `--border / 50%`、坐标文字 `--muted-foreground`；禁止渐变填充与阴影。

### 2.5 Token 实现管线

```
web/src/styles/tokens.css（或入口样式表）
├── :root            原始 OKLCH 值（§2.1）           --background / --primary / --status-success / --chart-1 …
├── .dark            深色覆盖（§2.2）
└── @theme inline    暴露为 Tailwind 工具类            --color-background: var(--background) …
```

- 业务代码**只用工具类**（`bg-sidebar`、`text-muted-foreground`、`ring-border/70`），不在 JSX 里直接读 CSS 变量。
- 图表用 Recharts（经 shadcn/ui `chart` 组件）：SVG 属性直接写 `fill="var(--chart-1)"`，由 CSS 变量解析，**深色模式切换无需重绘**；序列与 Token 的映射集中在 `ChartContainer` 的 `config`（`color: 'var(--chart-1)'`）。
- 类名合并一律走 `cn()`（`clsx` + `tailwind-merge`）；变体（如 `Button` 的 `variant` / `size`）用 `cva` 定义，禁止在组件体内手拼条件字符串。
- 小程序：`tokens.scss` 复制 §2.1「近似 Hex」列的值（小程序基础库对 OKLCH 支持不稳定），不复制 OKLCH。

---

## 3. 字体与排版规范（Typography）

> **关键原则**：面向国内小微企业，**禁止引入外部 Google Fonts CDN**。所有 WebFont 必须通过 `@fontsource-variable/*` 本地打包，中文走各操作系统原生高品质无衬线回退链。

### 3.1 字体族定义

```css
@theme inline {
  --font-sans:
    'Inter Variable', 'PingFang SC', 'Hiragino Sans GB', 'HarmonyOS Sans SC',
    'Microsoft YaHei', 'Noto Sans CJK SC', system-ui, -apple-system, sans-serif;
  --font-heading: var(--font-sans);
  --font-mono:
    'JetBrains Mono Variable', ui-monospace, 'SFMono-Regular', Menlo, Monaco,
    Consolas, monospace;
}
```

- `html` 默认应用 `@apply font-sans antialiased;`（彻底废除全局 `font-mono`）。
- 启用 `font-feature-settings: "cv02", "cv03", "cv04", "cv11"`（Inter 清晰数字与字符形态）。

### 3.2 字体使用边界

| 字体类型 | Class | 适用内容 | 禁止用于 |
| :--- | :--- | :--- | :--- |
| **无衬线正文** | 默认（`font-sans`） | 导航、按钮、表头、客户 / 商品名称、摘要、正文、提示语、表单标签 | 单据编号、科目编码 |
| **等宽技术体** | `font-mono` | 单据编号（`SO-2026-0123`）、凭证字号、科目编码、商品编码、ID、JSON、税率编码 | 中文说明、导航项、常规按钮 |
| **等宽数字** | `tabular-nums` | **一切金额、数量、余额、税额、百分比、时间戳、分页计数** | 段落自然文本 |

### 3.3 字阶与行高体系

遵循 ESLint 规则 `no-page-heading`（`dev-landing §6`）：**`features/**/pages` 的 JSX 中禁用 `<h1>`–`<h6>`**，页面主标题统一在壳层顶栏面包屑呈现；页面内部层级通过 `div`/`span` 搭配以下字阶实现：

| 层级 | Class 组合 | 用途 |
| :--- | :--- | :--- |
| **KPI 大数字** | `text-2xl font-semibold tracking-tight tabular-nums text-foreground` | 工作台四个指标卡、账龄汇总 |
| **区块/弹层标题** | `text-base font-semibold tracking-tight text-foreground` | `CardTitle`、`DialogTitle`、单据页"明细 / 关联单据"分区标题 |
| **正文/控件默认** | `text-sm leading-relaxed text-foreground`（14px） | 表单项、列表主列、按钮、常规正文、报表项目列 |
| **紧凑数据/次级控件** | `text-[13px] leading-5`（13px）或 `text-xs`（12px） | **单据明细网格单元格**、表格辅助列、侧栏分组标题、筛选条、时间戳 |
| **微标/角标** | `text-[11px] font-medium`（11px） | 徽章、步骤条标签、快捷键提示 `Kbd` |

### 3.4 数值、金额与时间排版（财务约定）

| 规则 | 实现 |
| :--- | :--- |
| 对齐 | 金额、数量、余额列一律**右对齐**；表头同列同对齐 |
| 格式 | 千分位、保留账套本位币小数位（默认 2 位）；数量保留 4 位；百分比保留 2 位；一律经 `formatMoney` / `formatQty` / `formatPercent`（§7.6）输出 |
| 负数 | 红字加括号：`(1,234.50)`，颜色 `text-destructive`；禁止负号与括号混用 |
| 合计行 | 固定在表体底部 `TableFooter`（`bg-muted/35 border-t border-border/60`），项目列显示"合计"，数值列加粗 |
| 借贷列 | 借方、贷方两列等宽、零值显示为空而非 `0.00`；方向列用"借 / 贷 / 平"文字，不只靠颜色 |
| 时间 | 日期 `2026-03-31`、时刻 `2026-03-31 14:05`、期间 `2026-03` / `2026-Q1` / `2026`；**固定 `Asia/Shanghai`**，不随浏览器时区变化（plan Q10）；一律经 `@erp/shared` 的 `datetime.ts`（dayjs + timezone 插件）输出 |
| 下钻 | 可下钻数字见 §5.7 `DrillDownLink`；下钻能力是报表的硬要求，不是装饰 |

---

## 4. 空间、圆角、阴影与光感体系（Elevation & Atmosphere）

### 4.1 圆角规范（适度柔和，消除生硬方框）

全局基准 `--radius: 0.625rem`（`10px`）：

| 元素层级 | 圆角 Class | 实际尺寸 | 适用对象 |
| :--- | :--- | :--- | :--- |
| 微控件 / 小标签 | `rounded-md` | `8px` | 小尺寸按钮（`sm`/`xs`）、缩略图、下拉菜单项、表格内联输入 |
| 标准交互控件 | `rounded-lg` | `10px` | `Button`、`Input`、`SelectTrigger`、`SidebarMenuButton` |
| 容器 / 卡片 / 表格框 | `rounded-xl` | `12px` | `Card`、`DataTableFrame`、`BillLineGrid` 外框、`Dialog`、`Popover` |
| 模态弹窗 | `rounded-2xl` | `16px` | `DialogContent`、`AlertDialogContent` |
| 胶囊控件 | `rounded-full` | `9999px` | `Badge`、租户切换器、圆形图标按钮 |

### 4.2 阴影与通透材质（4 级微层级）

禁止使用纯黑重投影（`rgba(0,0,0,0.2)`），统一采用**冷靛灰低饱和弥散阴影**（基色 `15 23 42`）：

| 层级 | Utility / Token | 效果定义 | 使用场景 |
| :--- | :--- | :--- | :--- |
| **L0 平面** | 无阴影 + `border border-border/70` | 轻边框界定 | 页面内嵌分组框、单据头部字段区、普通表格外框 |
| **L1 轻托起** | `shadow-surface` | `0 1px 2px rgb(15 23 42 / 4%), 0 1px 3px rgb(15 23 42 / 3%)` | `SidebarInset` 主画布、侧栏选中态、标准 `Card`、`DataTableFrame` |
| **L2 悬浮交互** | `shadow-float` | `0 8px 28px -6px rgb(15 23 42 / 7%), 0 2px 8px -2px rgb(37 99 235 / 5%)` | `EntityPicker` / `PeriodPicker` 弹层、单据页吸底操作条、`Popover` / `Dropdown` |
| **L3 模态弹层** | `shadow-modal` | `0 20px 50px -12px rgb(15 23 42 / 14%), 0 4px 16px -4px rgb(15 23 42 / 6%)` | `Dialog`、`AlertDialog`、`Command` 面板 |

**通透毛玻璃材质（Translucent Surface）**：
- 顶栏吸顶区：`bg-background/80 backdrop-blur-md`
- 菜单与浮层（`SelectContent`、`DropdownMenuContent`、`PopoverContent`）：`bg-popover/85 backdrop-blur-xl backdrop-saturate-150 ring-1 ring-border/70 shadow-float`
- 对话框遮罩（`DialogOverlay`）：`bg-slate-950/20 backdrop-blur-[2px]`
- 单据页吸底操作条：`bg-background/85 backdrop-blur-md border-t border-border/60`

### 4.3 氛围光晕（Ambient Glow）使用红线

严格克制，防止中后台花哨：
- **允许使用**：仅限 **登录页视觉区**。
- **实现规范**：单一 `pointer-events-none` 径向渐变背景层，中心冷蓝 `rgba(59, 130, 246, 0.13)` → 过渡淡靛 `rgba(129, 140, 248, 0.06)` → `68%` 处完全透明，不叠加多余动画或噪点。
- **严禁使用**：列表页、单据页、报表页、向导页、工作台、设置页内禁止加渐变光晕，保持纯白净度。

### 4.4 密度与节奏

| 区域 | 行高 / 控件高度 | 说明 |
| :--- | :--- | :--- |
| 列表表格行 | `h-10`（表头）/ `h-11`（数据行） | 一屏可见约 14 行 |
| 单据明细网格行 | 单元格控件 `h-8.5`，行高约 `40px` | 字号 `text-[13px]`，保证批量录入时的高密度 |
| 表单（单据头部、设置页） | 控件 `h-8.5`–`h-9` | 统一高度节奏，禁止混用 `h-10` 以上控件（登录页除外） |
| 页面内容区 | `p-5`，卡片间距 `gap-5` | 单据页可用 `p-4` 换取更多明细行 |

---

## 5. 基础控件与壳层规范（Base Primitives）

基础控件位于 `web/src/shared/components/ui/`（shadcn/ui 生成、项目自有），模式组件位于 `web/src/shared/components/patterns/`，壳层位于 `web/src/app/shell/`（目录以 `dev-landing §6` 为准）。

### 5.1 应用壳层（`AppShell` = `AppSidebar` + `AppHeader` + `SidebarInset`）
- **壳层结构**：`AppSidebar` 使用 `Sidebar variant="sidebar" collapsible="icon"`，侧栏宽度 `13rem`（`208px`，折叠态 `3rem` / `48px`）；侧栏底色 `--sidebar`，仅以极淡冷色细线（`border-sidebar-border/55`）过渡到右侧 100% 铺满视口的纯白 `SidebarInset`（无四周留白与外圆角）。折叠触发器内置于 `SidebarHeader`，辅以 `<SidebarRail />` 与 `⌘B` 快捷键；移动端（`< md`）提供 `md:hidden` 抽屉触发器。
- **侧栏头部**：品牌标识 + **租户切换器**（`DropdownMenu`，显示当前租户名称，界面文案「切换企业」；切换即换发令牌并清空查询缓存，`plan §6.7`。P1 一租户一账套，不单独提供账套切换）。
- **侧栏底部**：用户菜单（账号、切换租户、登出）。
- **菜单与路由同源**：侧栏菜单由路由表（含 `handle` 元数据，§7.5）加权限与套餐开关过滤生成，不单独维护菜单配置。
- **场景自适应三态顶栏（路由 `handle.headerMode`）**：
  - **`merged`**（单据编辑页 `/…/new`、`/…/:id`）：隐藏全局顶栏，页面顶部的**单据概览条**（`h-12`）作为唯一顶栏，彻底消灭双顶栏；
  - **`standard`**（列表、报表、工作台、设置页，默认）：`h-11`（`44px`），`border-b border-border/50 bg-background/80 backdrop-blur-md`；左区承载面包屑与 `<PageHeaderMeta>`（总数 / 期间状态徽章），右区承载 `<PageHeaderActions>`（页面主操作，**至多 1 个 `default`**，由页面经 Portal 挂载到顶栏插槽）与平台级微组件（运行中任务呼吸胶囊、`⌘K` 触发器、消息）；
  - **`hidden`**：P1 不使用。
- **导航选中态**：无硬描边，浅色模式为**浮起白底圆角胶囊**（`data-active:bg-background data-active:text-primary data-active:shadow-xs data-active:font-medium`），深色模式为柔提亮蓝灰底。分组按业务模块（工作台 / 采购 / 销售 / 库存 / 资金 / 账务 / 基础档案 / 系统），当前模块默认展开，其余折叠。
- **分组标签**：`text-[11px] font-medium tracking-wide text-muted-foreground/80`。
- **菜单可见性**：受套餐开关（`plan §6.1`）与权限点（`plan §6.7`）双重控制，未开通 / 无权限的菜单项**不渲染**。
- **品牌标识**：品牌名「**马克**」，英文名 **MarkStar**（见 plan 文档头「产品名称」）；文字标识在 M0 落地，图形 Logo 在 M1.4 上线前确定（m0-plan grilling）；通过 `shared/components/common/BrandMark.tsx` 渲染，消费 `--brand-mark-start` 至 `--brand-mark-end` 语义 Token 渐变（浅色为清透钴蓝→靛紫，深色自动转为偏冷白微光）；站点图标同步内置 `@media (prefers-color-scheme: dark)` 适配。

### 5.2 按钮（`Button`）
- `default`（主操作）：`bg-primary text-primary-foreground shadow-[inset_0_1px_0_rgb(255_255_255/20%),0_1px_2px_rgb(37_99_235/25%)] hover:bg-primary/92` —— 顶部 1px 极细高光带来"清透立体感"。
- `outline`（次要操作）：`border-border/90 bg-background hover:bg-accent/70 shadow-2xs`。
- `secondary`（轻量底色操作）：`bg-secondary text-secondary-foreground hover:bg-secondary/80`。
- `ghost`（工具栏/表格行图标按钮）：默认低视觉重量，悬停呈现柔和 `bg-accent`。
- `destructive`（危险操作：作废、反结账、删除）：默认轻透红底 `bg-destructive/10 text-destructive hover:bg-destructive/18`；仅在最终不可逆确认的主按钮上使用实心 `destructive-solid`。
- **页面主按钮克制原则**：同一工具栏 / 卡片 / 概览条内至多 **1 个** `variant="default"`，其余并列操作使用 `outline` 或 `secondary`。单据页的 `default` 固定为「保存」，「审核」用 `outline`。
- **状态禁用**：因单据状态不允许的操作（如已审核单据的「保存」）**禁用 + Tooltip 说明原因**；因权限缺失的操作**不渲染**（§7.5）。
- 提交中的按钮 `disabled` 并显示 `Loader2` 图标，禁止重复提交。

### 5.3 徽章与状态标签（`Badge` + `StatusBadge`）
- `Badge` 扩展轻透语义变体：`success`、`info`、`warning`、`danger`、`neutral`（"浅底 + 同色系深字 + 极细内环 `ring-1 ring-inset`"）。
- `Badge` 的 `default` 变体为**轻透主色胶囊**（`bg-primary-soft text-primary ring-1 ring-inset ring-primary/18`）；确需实心时显式 `variant="solid"`。
- 语义组合组件 `StatusBadge`，统一收敛单据、凭证、期间、任务、结账检查项的状态渲染：

```tsx
type StatusTone = 'success' | 'info' | 'warning' | 'danger' | 'neutral';

interface StatusBadgeProps {
  tone: StatusTone;      // 必填，映射见 §2.3
  dot?: boolean;         // 状态圆点
  pulse?: boolean;       // 圆点呼吸（仅进行态：任务处理中、审批中）
  lock?: boolean;        // 锁图标（已结账期间）
  children: ReactNode;   // 状态文案
}
```

- **已结账期间**的徽章额外带锁图标，不只靠颜色。

### 5.4 表格（`Table` + `DataTableFrame` + `BillLineGrid`）
- **列表外框**：`rounded-xl border border-border/75 bg-card shadow-surface overflow-hidden`。
- **表头**：`bg-muted/45 text-xs font-medium text-muted-foreground`（`h-10`）；金额 / 数量表头右对齐。
- **行与分割线**：行底边 `border-border/55`，悬停 `hover:bg-primary/[0.025]`。
- **单元格**：单据编号、科目编码 `font-mono text-[13px]`，可点击进入详情（`hover:text-primary`）；金额 `tabular-nums` 右对齐；状态列 `<StatusBadge>`。
- **合计行**：`TableFooter`（`bg-muted/35 border-t border-border/60`），数值加粗。
- **右侧固定操作列**：左侧分割线弱化为 `after:bg-border/55`；行内操作按钮 `variant="ghost" size="icon-sm"`，非危险图标 `text-muted-foreground hover:text-foreground`，删除图标悬停显红 `text-muted-foreground hover:text-destructive hover:bg-destructive/10`。
- **`DataTableFrame`**：基于 TanStack Table（headless）封装的服务端分页表格。业务只传 `columns: ColumnDef<TData>[]`、分页与查询结果；外观、空态、加载骨架、合计行、固定操作列全部由它统一实现，业务不得另写 `<table>` 样式。
- **单据明细网格 `BillLineGrid`**：外层仅单一极轻容器边框（`rounded-xl border border-border/70 bg-card shadow-surface`），内部**零竖向网格线**，行间仅极淡横线（`border-border/45`）；行内输入采用**幽灵输入态**（静态透明无框、Hover 显柔底 `bg-muted/45`、Focus 显边线 `border-primary/50` 与光环 `ring-3 ring-ring/25`）；回车新增行；行校验错误就地显示（`text-destructive text-[11px]`），不弹窗；合计行固定底部；只读态（已审核）幽灵输入退化为纯文本。内部用 `useFieldArray` 接入 react-hook-form（§7.4）。

### 5.5 输入框、搜索框、选择器与标签页
- **表单内 `Input` / `SelectTrigger` / `Textarea`**：`h-8.5` 或 `h-9`，`border-input bg-background shadow-2xs focus-visible:border-primary/60 focus-visible:ring-3 focus-visible:ring-ring/25`；必填以 `*` 标记，标签 `text-[13px] text-muted-foreground`。
- **金额输入 `MoneyInput`**：文本输入 + 失焦千分位；值始终为十进制字符串，禁止 `type="number"`。
- **工具栏搜索框（`SearchInput`）**：`bg-muted/65 border-transparent hover:bg-muted/85 focus-visible:bg-background focus-visible:border-primary/50`。
- **分段 `Tabs`**：轨道 `bg-muted/80 rounded-lg p-0.5`，激活项 `bg-background text-foreground shadow-xs rounded-md`；列表状态页签与含税 / 不含税切换均用此控件。
- **实体选择器 `EntityPicker`**（客户 / 供应商 / 商品 / 仓库）：`Popover` + `Command` 搜索列表（编码 `font-mono`、名称、规格、辅助信息），键盘可达；选商品时按批次 / 保质期策略追加批次字段。
- **科目选择器 `AccountPicker`**：树形展开 + 搜索，选中带辅助核算的科目时在行内追加辅助核算字段。
- **期间选择器 `PeriodPicker`**：`Popover` + 年 / 月两级列表；已结账期间带锁图标且可选（用于查看历史报表）。

### 5.6 卡片、弹窗与抽屉（`Card` / `Dialog` / `AlertDialog` / `Sheet`）
- `Card`：`border border-border/75 bg-card shadow-surface`；`CardFooter` 用 `bg-muted/35 border-t border-border/60`；卡片内禁止再嵌套多层带边框小卡片（改用 `bg-muted/45 rounded-lg p-3` 的无框柔底分区）。
- `DialogContent` / `AlertDialogContent`：`rounded-2xl border border-border/70 bg-card shadow-modal`，Footer 统一柔和底色与右对齐按钮节奏。
- **二级认证 `SafeAuthDialog`**（弹窗标题「身份验证」）：反审核、作废、反结账等敏感操作（`plan §6.7`）前弹出，输入密码（5 分钟内免重复）；不输入则不执行，不提供"跳过"。
- `Sheet` 仅用于列表页的快速预览（如单据摘要），编辑一律进全页。

### 5.7 下钻链接（`DrillDownLink`）
- 报表与账簿中可下钻的数字：`font-medium tabular-nums text-foreground` + `underline decoration-dotted decoration-border underline-offset-4`，悬停 `text-primary decoration-primary/50`；不可下钻的数字无下划线。
- 下钻路径固定：报表 → 科目发生额 → 凭证列表 → 单据列表（`plan Q4、Q19`）；每级以页面跳转实现（React Router `<Link>`，条件写入 search params），面包屑与浏览器后退可回退。

### 5.8 图表
- 图表库为 **Recharts**（经 shadcn/ui `chart` 组件，`dev-landing §2.3`）：颜色只经 `config` 映射 `--chart-1`–`--chart-5`，网格线 `--border`、坐标文字 `--muted-foreground`；圆角柱、无渐变、无阴影；tooltip 与 legend 用组件自带的 `ChartTooltip` / `ChartLegend`（已对齐浮层材质 `bg-popover/85 backdrop-blur-xl border border-border/70 shadow-float rounded-lg`），不自绘。
- 图表用于工作台与经营报表；三大报表（资产负债表、利润表、现金流量表）**不做图**，只做表。

### 5.9 向导（`StepWizard`）
- 步骤条用 `Badge` 组合（已完成 `success`、当前 `info`、未到 `neutral`），连接线 `border-border/70`；不引入新 Token。
- 检查清单项用 `StatusBadge`：阻断项 `danger`、提示项 `warning`、通过 `success`；阻断项存在时主按钮禁用（`plan Q31`）。

---

## 6. 页面范式（Page Archetypes）

全部页面归入 7 类范式，新页面按所属范式直接套用骨架；逐页面的布局、字段与状态依据本文产出，放在 `docs/ui-ux/<feature>.md`。

### 范式 A · 认证登录页（`/login`）
- 左侧品牌区：冷蓝轻透渐变 + 清晰视觉焦点；右侧登录表单：洁净纯白 + 中心微弱冷光晕（唯一允许 `.ambient-hero-glow` 的页面）+ `h-10` 柔和圆角输入框 + 品牌主色按钮。P1 仅账号密码；「忘记密码」由管理员重置。

### 范式 B · 高密度数据列表页（单据列表、主数据、账簿与报表、审计、任务）
1. **顶部单行工具栏**：左侧状态 / 类型 `Tabs`（最多 1 组），右侧 `SearchInput` + 紧凑筛选 `Popover` + 1 个主按钮（`default`）+ 0~1 个次操作按钮（`outline`）；已选筛选条件以轻透 `Badge` 显示并可移除，「清除筛选」一键复位。
2. **数据表容器**：`DataTableFrame`；行首 `Checkbox` 支持批量操作（选中后工具栏出现批量按钮）。
3. **底部分页条**：`PaginationBar`，左统计（`text-xs text-muted-foreground tabular-nums`），右上一页 / 下一页（`variant="outline" size="sm"`）。
4. **状态在 URL**：筛选、分页、排序、期间全部写入 search params（§7.3），刷新、分享、下钻返回均能还原。
5. **报表变体**：工具栏替换为条件区（`PeriodPicker` + 报表专属条件 + 「查询」，条件改变不自动查询）；表体无竖线，项目列缩进表达层级，可下钻数字用 `DrillDownLink`；资产负债表左右两栏式；提供「导出 Excel」「打印」。

### 范式 C · 单据编辑与详情页（`/…/new`、`/…/:id`，`headerMode: merged`）
- **概览条（唯一顶栏，`h-12`）**：左 返回 + 单据编号（`font-mono` 编码胶囊）+ `StatusBadge` + 业务日期；右 操作组——至多 1 个 `default`（保存），其余 `outline`（审核、打印、复制、生成下游单据），危险操作 `destructive` 轻透红收入「更多」。
- **头部字段区**：两 / 三列网格，L0 平面；**明细区**：`BillLineGrid`；**关联信息**：下方 `Card` 内 `Tabs`（关联单据 / 收付款记录 / 凭证 / 操作记录 / 附件）。
- **只读态**：已审核、已结账期间——全页只读，概览条显示只读徽章，编辑类按钮不渲染。
- **转换**：「生成出库单」等转换动作打开新页面预填（search params 或路由 state），可改数量，超出勾稽上限即行内报错。
- **脏表单保护**：有未保存改动时离开页面经 `useBlocker` 二次确认。

### 范式 D · 向导页（期末结账、期初建账、Excel 导入）
- `StepWizard` 步骤条 + 当前步骤说明 + 检查清单 / 表单 + 底部按钮（上一步 / 重新检查 / 下一步）；阻断项存在时「结账」「启用账套」禁用；每步可展开明细并跳转处理。

### 范式 E · 控制台与系统设置页（`/`、`/system/*`、`/masterdata/account-set`）
- **工作台**：顶部四个 KPI 卡（轻盈白卡 + 柔和浅底图标圆块 `bg-primary-soft text-primary` + `tabular-nums` 大数字）；中部图表（`--chart-*`）；右侧待办列表（待审核、待复核、账期到期、库存预警），每项可点进列表；新租户显示建账引导卡。
- **系统设置**：左侧二级菜单使用与主侧栏一致的无框柔选态（激活 `bg-primary-soft text-primary font-medium`，悬停 `hover:bg-muted/70`）；用量以 `Progress` 呈现。

### 范式 F · 凭证页（`/accounting/vouchers`、凭证编辑）
- 列表按期间分组；凭证编辑为分录网格（摘要、科目 `AccountPicker`、辅助核算、借方、贷方），底部合计行 + 借贷平衡指示（`StatusBadge success / danger`）；来源为业务单据的凭证只读并可下钻；滚动凭证显示「包含 N 张单据」可展开。

### 范式 G · 小程序页（`pages/login`、`pages/dashboard`）
- 组件用 uni-app 原生 + 自绘，视觉 Token **值**与 Web 端一致（`miniapp/src/styles/tokens.scss`）；工作台四个数字卡 2×2 排列 + 待办数；P1 小程序只做登录与查看，不承载业务操作。

---

## 7. 工程范式（React）

适用于 `web/`（React 19 + TypeScript `strict`）。`miniapp/` 为 uni-app，只复用 §2 的 Token 值与 §3.4 的金额 / 时间约定，不套用本章。目录结构以 `dev-landing §6` 为准；本章只定**依赖方向、命名、数据流、路由与组件编写规则**。

### 7.1 分层与依赖方向

```
app/（只做装配：router / providers / shell）
  │  只允许引用 shared 与各 feature 的 routes.tsx
  ▼
features/<x>  ──▶  shared  ──▶  shared/components/ui（shadcn/ui）──▶  第三方库
                     │
                     └──▶  @erp/shared（workspace 包：OpenAPI 类型、格式化、文案、校验 schema；纯 TS，不得含 React / Vue）
```

| 规则 | 说明 |
| :--- | :--- |
| 只能向右依赖 | `features/*` 可引用 `shared`；`shared` 不得引用任何 `features/*`；`app/*` 只引用 `shared` 与 `features/*/routes.tsx` |
| `@erp/shared` 是叶子 | 任何层都可引用它；它不得引用 `web/`、`miniapp/` 或任何框架包（React、Vue），否则两端无法共用。由 `no-restricted-imports` 守护 |
| feature 之间不互相引用 | 跨 feature 只能通过路由跳转与后端数据；确需共享的逻辑下沉到 `shared` 或 `@erp/shared`。由 ESLint 内置 `no-restricted-imports` 守护（不新增自定义规则） |
| 生成物禁改 | `packages/shared/src/api/schema.d.ts` 由 `scripts/gen-api-types.sh` 生成，Web 与小程序共用这一份；任何手写 DTO 与之重复即违规 |
| 路径别名 | 只用 `@/`（`@/shared/...`、`@/features/...`）；相对路径不得上跳超过一级 |
| 不用 barrel | 不写 `index.ts` 聚合导出（保证 Fast Refresh 与 tree-shaking），直接 import 目标文件 |

**命名**：

| 对象 | 规则 | 示例 |
| :--- | :--- | :--- |
| 页面组件 | `XxxPage.tsx`，具名导出 | `SalesOrderListPage.tsx` |
| 其他组件 | `PascalCase.tsx`，一个文件一个组件，具名导出 | `StatusBadge.tsx` |
| Hook | `useXxx.ts` | `usePermission.ts` |
| Zustand store | `useXxxStore.ts` | `useSessionStore.ts` |
| 查询 / 变更 | feature 的 `api/queries.ts`、`api/mutations.ts` | `useSalesOrders`、`useAuditSalesOrder` |
| zod schema | 两端共用的放 `@erp/shared` 的 `validation/`；仅 Web 用的放 feature 的 `types/schema.ts`；一律手写并以 `satisfies z.ZodType<…>` 对齐 OpenAPI 请求类型 | `salesOrderSchema` |
| 工具 / 格式化 | `camelCase.ts`，格式化、时间、文案放 `@erp/shared`（`lib/`、`config/`）；仅 Web 用的放 `shared/lib/` | `format.ts`、`datetime.ts`、`messages.ts` |

### 7.2 组件编写规则

1. 只用函数组件 + Hooks；禁止 class 组件与 HOC；跨组件逻辑抽成自定义 Hook 或用组合（`children` / 具名 slot）解决，不用布尔 props 堆开关。
2. Props 用 `interface XxxProps`；禁止 `any`；禁止 `export default`（Fast Refresh 需要具名导出）。
3. 样式只用 Tailwind 语义 Token 类 + `cn()`；变体用 `cva`；禁止内联 `style`（Radix 定位与 CSS 变量传值除外）、CSS Modules、styled-components。
4. React 19 下 `ref` 作为普通 prop 传递，不再使用 `forwardRef`。
5. 表单中的输入类控件一律受控并经 react-hook-form `Controller` 接入（§7.4）；模式组件同时接受 `value` / `defaultValue`。
6. 列表 `key` 用稳定 ID（ULID），禁止用 index；单页行数超过 200 时再评估虚拟化（`@tanstack/react-virtual`）。
7. `useMemo` / `useCallback` 只在引用稳定有实际需要时使用（TanStack Table 的 `columns`、Query key、`useEffect` 依赖），不作为默认习惯。
8. 图标只从 `lucide-react` 具名导入，尺寸随字号（默认 `size-4`，表格行内 `size-3.5`）；禁止 emoji 与图标字体。
9. 查询错误不 `try/catch`：交给 TanStack Query 与路由级 `RouteErrorBoundary`；mutation 的业务错误经 `toast` 呈现，字段级错误映射回表单。
10. 禁止 `dangerouslySetInnerHTML`；打印预览用 `<iframe srcDoc>`，内容只来自项目模板。

### 7.3 数据与状态：三类状态，三个归宿

| 状态类型 | 归宿 | 例子 | 禁止 |
| :--- | :--- | :--- | :--- |
| 服务端状态 | TanStack Query | 单据列表、凭证、余额、字典 | 放进 Zustand；用 `useState` + `useEffect` 手工拉取 |
| 会话 / 租户 / UI 偏好 | Zustand | 登录态、权限点、套餐开关、当前账套、主题、侧栏折叠 | 存任何服务端数据；在组件之外订阅 |
| 列表条件（筛选、分页、排序、期间） | URL search params | `?status=audited&page=2&period=2026-03` | 放进本地 state（刷新即丢、无法分享、下钻无法返回） |

**查询**——每个 feature 的 `api/queries.ts` 导出 Hook，缓存键必须含 `tenantId`：

```ts
export function useSalesOrders(params: SalesOrderListParams) {
  const tenantId = useSessionStore((s) => s.tenantId);
  return useQuery({
    queryKey: ['sales-order', 'list', tenantId, params],
    queryFn: () => api.GET('/sales/orders', { params }).then(unwrap),
    staleTime: 0,
  });
}
```

- `staleTime` 默认 0（财务数据要求新鲜）；客户、商品、科目等主数据可设 5 分钟。
- **变更**——`api/mutations.ts` 导出 `useXxx` Hook；成功后 `invalidateQueries` 失效相关键。乐观更新**只用于状态翻转**（审核、复核、作废）且必须带 ETag（`useOptimisticMutation`）；`409` 冲突时回滚并提示「单据已被他人修改」。
- **租户 / 账套切换**——`queryClient.clear()` 后重取并回到工作台；缓存键含 `tenantId` 是第二道保险。
- **Zustand**——`useSessionStore`（用户、权限点、套餐开关、当前租户 / 账套、`safeAuthAt`）与 `useUiStore`（主题、侧栏折叠、密度）；按域切片，selector 取值，禁止整 store 订阅。
- **URL 状态**——列表页用 `useSearchParams`，经 zod schema 解析（非法值回落默认）；筛选改变用 `replace`（不堆历史），下钻与跳转用 `navigate`（可返回）。
- **API 客户端**——`shared/api/client.ts` 由 `openapi-fetch` 创建，统一附加 `Authorization` 与 `If-Match`（ETag）、解包信封；`401` 自动刷新令牌后重试一次（Web 经 httpOnly cookie 刷新，多标签页用 Web Locks 串行化），仍失败回 `/login?returnTo=`；`403` → 无权限；`409` → 版本冲突；`422` → 字段错误映射回表单。组件不得直接调用 `fetch`（规则 `no-direct-fetch`）。

### 7.4 表单与明细网格

- `useForm<T>({ resolver: zodResolver(schema), defaultValues })`；zod schema 放 feature 的 `types/schema.ts`，推断类型必须满足 OpenAPI 生成的请求类型（`satisfies`）。
- shadcn 控件经 `Controller` 接入；字段错误用 `<FormMessage>` 就地显示，不弹窗。
- 单据明细：`useFieldArray({ name: 'lines' })`，由 `BillLineGrid` 封装（列定义 + `renderCell`）；回车新增行，行错误读 `formState.errors.lines[i]`。
- 金额用 `<MoneyInput>`，值是字符串；计算经 `decimal.js`，禁止 `parseFloat` / `Number()`。
- 提交按钮 `disabled={formState.isSubmitting}`；脏表单离开经 React Router `useBlocker` 二次确认。

### 7.5 路由、壳层与权限

`app/router.tsx` 用 `createBrowserRouter` 聚合各 feature 的 `routes.tsx`；页面一律 `lazy` 加载，元数据写在路由 `handle`：

```tsx
// features/sales/routes.tsx
export const salesRoutes: RouteObject[] = [{
  path: 'sales/orders',
  children: [
    { index: true,
      lazy: () => import('./pages/SalesOrderListPage').then(m => ({ Component: m.SalesOrderListPage })),
      handle: { title: '销售订单', headerMode: 'standard', permission: 'sales:order:read' } },
    { path: ':id',
      lazy: () => import('./pages/SalesOrderEditPage').then(m => ({ Component: m.SalesOrderEditPage })),
      handle: { title: '销售订单', headerMode: 'merged', permission: 'sales:order:read', back: true } },
  ],
}];
```

| `handle` 字段 | 必填 | 用途 |
| :--- | :--- | :--- |
| `title` | 是 | 面包屑末项与 `document.title` |
| `headerMode` | 否（默认 `standard`） | `standard` / `merged`（§5.1） |
| `permission` | 是 | 路由级权限点；不满足渲染 403 页，菜单不显示 |
| `planFeature` | 否 | 套餐开关 key（`plan §6.1`）；未开通同上 |
| `breadcrumb` | 否 | 覆盖默认面包屑前缀 |
| `back` | 否 | `merged` 模式下显示返回 |

- 壳层用 `useMatches()` 取最近一个带 `handle` 的 match，据此渲染面包屑、顶栏模式与守卫；侧栏菜单由同一份路由表过滤生成（§5.1）。
- **按钮与列**：`const can = usePermission('sales:order:audit')`，为假则**不渲染**；禁用态只表达"状态不允许"，并用 Tooltip 说明原因。
- **二级认证**：`SafeAuthDialog` 成功后写 `useSessionStore.safeAuthAt`，5 分钟内免重复。
- **未登录**：受保护路由重定向到 `/login`，携带 `returnTo`；登录成功回跳。
- **错误边界**：每个 feature 路由片段挂 `errorElement: <RouteErrorBoundary />`；根路由处理 404。

### 7.6 主题、国际化与格式化

- **主题**：P1 交付浅色 / 深色 / 跟随系统三态。切换即增删 `<html class="dark">`；默认跟随 `prefers-color-scheme`，用户选择（`light` / `dark` / `system`）存 `useUiStore` 并经 `persist` 落 localStorage（服务端漫游偏好留 P3 自定义中心）；切换入口放在侧栏底部用户菜单；图表走 CSS 变量，切换主题无需重绘。小程序开启 `darkmode: true`，仅跟随系统。
- **国际化**：P1 仅 zh-CN；所有可见文案经 `t('sales.order.audit')` 读 `@erp/shared` 的 `messages.ts`（键名 `模块.页面.动作`），组件内不写中文字面量（PR 自检项）。
- **格式化**：`@erp/shared` 提供 `formatMoney` / `formatQty` / `formatPercent` / `formatPeriod`（`format.ts`）与 `datetime.ts`（dayjs + `utc` / `timezone` 插件，固定 `Asia/Shanghai`）；金额一律 `decimal.js`。
- **可访问性基线**：键盘可达（Radix 自带）；图标按钮必须有 `aria-label`；颜色不是唯一信息载体；焦点环始终可见（`focus-visible:ring-3 ring-ring/25`）。

---

## 8. shadcn/ui 接入治理与质量门禁

`web/` 采用 `shadcn/ui`（Radix UI + Tailwind v4 + `lucide-react`）。为保证 `pnpm dlx shadcn@latest add <name>` 新增控件时不破坏"晴空透亮"风格，并守住 §7 的工程范式，执行以下防线：

### 8.1 `shadcn add` 准入检查清单（新增控件必做）
`components.json` 别名固定为本项目目录（`@/shared/components/ui`、`@/shared/lib/utils`，样式入口 `src/styles/index.css`），不沿用 shadcn 默认的 `components/`、`lib/utils`、`index.css`；`add` 生成的 import 才能直接落在正确位置。
1. **描边去暗黑**：将新生成组件中的 `ring-foreground/10` 统一替换为 `border border-border/75`（容器）或 `ring-1 ring-border/70`（浮层）。
2. **阴影用体系**：将 `shadow-md` / `shadow-lg` 对齐为体系阴影 `shadow-surface` / `shadow-float` / `shadow-modal`。
3. **浮层加通透**：菜单 / 弹层类组件确保带有 `bg-popover/85 backdrop-blur-xl backdrop-saturate-150`。
4. **字体对齐**：确认组件内未误写 `font-mono` 到非编码文本上（`font-heading` 已通过 `@theme` 映射到 `--font-sans`）。
5. **不覆盖已定制基座**：`add` 时若提示覆盖已有基础组件（`button`、`badge`、`card`、`table`、`input`、`tabs`、`sidebar`、`dialog`、`select`、`chart`），**一律拒绝覆盖**。

### 8.2 复用模式组件（Patterns）
在 `shared/components/patterns/` 沉淀高频组合组件，业务页直接复用，避免各自手写样式：
- `StatusBadge`：统一轻透状态徽章（含可选圆点、脉冲动效、锁图标）。
- `DataTableFrame` / `PaginationBar` / `SearchInput` / `FilterBar`：列表四件套。
- `PageHeaderMeta` / `PageHeaderActions`：页面挂到壳层顶栏的插槽。
- `BillLineGrid` / `MoneyInput`：单据明细可编辑网格（含合计行、幽灵输入、行校验）与金额输入。
- `EntityPicker` / `AccountPicker` / `PeriodPicker`：三个领域选择器。
- `StepWizard` / `SafeAuthDialog` / `WriteoffDialog` / `ImportWizard` / `PrintPreviewDialog` / `DrillDownLink` / `RouteErrorBoundary`：向导与关键交互。
- `KpiCard` / `TodoList` / `EmptyState` / `BatchActionBar` / `ColumnSettings`：工作台与列表的展示件。
- `BillOverviewBar` / `FormSection` / `SplitPanel` / `TreePanel` / `DateRangePicker`：页面骨架件。
- `StatementTable` / `VoucherEntryGrid`：报表表与凭证分录网格（`BillLineGrid` 变体：借贷两列 + 平衡指示）。
- `TreePanel` **自建**（Radix 无树原语，不引入树组件库）：必须实现 ARIA treeview——`role="tree"` / `treeitem`、`aria-level` / `aria-expanded` / `aria-selected`、方向键 + Home / End + 字母跳转、roving tabindex；可选 `checkable` 的父子级联与半选；P1 不做拖拽与虚拟化，对外接口（`items` 进、`selectedId` / `checkedIds` 出）保持稳定以便日后换 React Aria `Tree`。逐页用途见 `docs/ui-ux/system-pages.md §11`。

模式组件**只组合** `components/ui` 与语义 Token，不得定义新色值，不得引用任何 `features/*`。

### 8.3 ESLint 静态门禁
在 `packages/eslint-plugin-erp` 维护三条自定义规则（Web 的 TSX 与小程序的 `.vue` 双端实现，同一规则名与报错文案），由 `./scripts/check.sh` 执行；小程序没有 Tailwind，「禁止裸色值」改由 stylelint 内置 `color-no-hex`（允许变量）承担，不再为此造 ESLint 规则：
- `no-page-heading`（`error`）：禁止 `features/**/pages` 的 JSX 中出现 `<h1>`–`<h6>`。
- `no-raw-color-class`（`error`；本项目为绿地、无存量代码，M0 起即生效）：禁止在 `features/**` 与 `shared/components/patterns/**` 的 `className`（含 `cn()` 入参）中直接书写 `gray-*`、`zinc-*`、`violet-*`、`purple-*`、`teal-*` 等调色板类名或任意 Hex 颜色（`#[0-9a-fA-F]{3,8}`），强制使用语义 Token 或 `StatusBadge`；深色模式映射表（§2.3）中的 `emerald-*` / `blue-*` / `amber-*` / `rose-*` / `slate-*` 仅允许出现在 `shared/components/ui/badge.tsx` 的变体定义内，为白名单文件。
- `no-direct-fetch`（`error`）：禁止直接调用 `fetch` / `axios` / `XMLHttpRequest`（小程序侧为 `uni.request` / `uni.uploadFile`），只能经 `shared/api` 客户端。

同时启用 `eslint-plugin-react-hooks` 与内置 `no-restricted-imports`（守护 §7.1 的依赖方向）。

### 8.4 测试门禁

| 层 | 工具 | 必测范围 |
| :--- | :--- | :--- |
| 单元 / 组件 | Vitest 3 + React Testing Library | `shared/hooks`、`shared/components/patterns`、`format` / `datetime`、zod schema、主题三态切换与持久化；断言行为，不用快照代替 |
| 静态 | ESLint 9（§8.3）+ `tsc --noEmit` + `size-limit` 体积预算（入口 ≤ 200 KB gzip、单路由 ≤ 100 KB、总计 ≤ 600 KB；Recharts 单独 vendor chunk ≤ 150 KB） | 全部经 `./scripts/check.sh` |
| E2E | Playwright 1.5x（CI 内 Compose 栈） | 登录与 cookie 刷新、租户切换、单据新建→审核→生成凭证、结账向导，四条专项链路 + 深色切换冒烟；逐页视觉检查走 PR 自检清单，P1 不做截图比对 |

### 8.5 文档与 PR 协作钩子
- 仓库约定入口 `README.md` 的「文档权威顺序」引用本文件（`plan.md > DESIGN.md > dev-landing.md > code`）。
- 前端 PR 模板 / 自检清单加入 6 项必查：
  - [ ] 浅色模式与深色模式均已检查，无硬编码亮 / 暗色失效；
  - [ ] 未使用原始色值 / 实心大色块状态徽章，复用 `StatusBadge` 与语义 Token；
  - [ ] 若新增 shadcn/ui 控件，已按 §8.1 完成 5 项微调；
  - [ ] 金额 / 数量列右对齐 + `tabular-nums`，负数红字加括号，合计行位置正确；
  - [ ] 服务端状态只经 TanStack Query，列表条件在 URL，未在组件里 `fetch`；
  - [ ] 无权限的按钮与列不渲染；页面无 `h1`–`h6`、无 `export default`、无跨 feature import。

---

## 9. 速查表（Agent / 开发者 10 秒自检）

**视觉**
- **我要写页面背景 / 侧栏 / 卡片**：纯白 `bg-background`、侧栏 `bg-sidebar`、卡片 `bg-card border border-border/75 shadow-surface`。
- **我要写主按钮 / AI 点缀**：主按钮用 `<Button>`（钴蓝 `--primary`）；`text-ai-accent` / `bg-ai-accent-soft` 在 P1 不使用。
- **我要写状态标签**：一律用 `<StatusBadge tone="success|info|warning|danger|neutral" dot>`，禁止成片实心深色块；状态→tone 映射见 §2.3。
- **我要写单据编号 / 科目编码 / 金额**：编号与编码加 `font-mono`；金额、数量、余额加 `tabular-nums` 并右对齐，负数 `(1,234.50)` 红字。
- **我要写单据明细行**：用 `BillLineGrid` 的幽灵输入（透明无框 → Hover 柔底 → Focus 边线光环），不要在单元格里堆满边框 `<Input />`。
- **我要写列表搜索框**：用 `<SearchInput />`（无硬边框软底），不要直接堆满边框 `<Input />`。
- **我要写可下钻的数字**：用 `<DrillDownLink />`（虚线下划线，Hover 主色）；不可下钻的数字不加下划线。
- **我要写表格行删除按钮**：`variant="ghost" size="icon-sm" className="text-muted-foreground hover:bg-destructive/10 hover:text-destructive"`。
- **我要写无权限 / 状态不允许**：权限缺失 → 不渲染；状态不允许 → 禁用 + Tooltip 原因。
- **我要写图表**：用 shadcn `ChartContainer` + Recharts，序列颜色写 `var(--chart-1)`–`var(--chart-5)`；不要 ECharts、不要库默认色板；三大报表不做图。

**工程**
- **我要取服务端数据**：`useQuery` + feature `api/queries.ts`，缓存键含 `tenantId`；不要 `useEffect` + `fetch`。
- **我要改服务端数据**：`api/mutations.ts` 的 `useMutation`，成功后失效相关 query；乐观更新只用于状态翻转且带 ETag。
- **我要存筛选 / 分页 / 期间**：写进 URL search params；不要 `useState`。
- **我要加页面**：`features/<x>/pages/XxxPage.tsx` 具名导出，在 `routes.tsx` 配 `lazy` 与 `handle`（`title` / `headerMode` / `permission`）。
- **我要跨 feature 复用一段逻辑**：下沉到 `shared`；不要从别的 feature import。
- **我要写文案 / 格式化 / 时间**：`t('模块.页面.动作')`、`formatMoney`、`datetime.ts`；不要中文字面量、`Number()`、`toLocaleString()` 直连。
- **我要加颜色类**：只用语义 Token 类；`bg-gray-*`、`bg-[#xxxxxx]` 会被 `no-raw-color-class` 拦下。
- **我要加 shadcn 控件**：`pnpm dlx shadcn@latest add <name>` 后逐项过 §8.1，且不覆盖已定制基座。
