# Yantoo UI 设计规范与工程范式（DESIGN.md）

> **设计主题**：晴空透亮（Airy Daylight） / 深空净夜（Deep Slate Night）  
> **适用范围**：`yantoo-web/` 全部页面、共享组件、shadcn/ui 控件、Agent 工作台与任务流画布编辑器  
> **权威地位**：本文件为 `yantoo-web` 视觉与交互的唯一事实源（Single Source of Truth）。产品语义冲突以 `blueprint.md` 为准，视觉与组件实现规范以本文件为准（`blueprint.md` > `DESIGN.md` > `dev-landing.md`）。  
> **协作约束**：人类开发者与 AI 编程助手在**新增页面、修改样式、通过 `shadcn` CLI 引入新控件**前，必须先遵循本规范。

---

## 1. 产品定位与视觉气质

Yantoo 是**大小模型协同的工业视觉识别平台**（资源、模型、视觉算法、任务流、任务、结果、告警、应用与多模态智能体）。界面同时承载三类高频场景：

1. **视觉内容优先**：工厂现场图片、实时视频流、YOLO 检测框与 VLM 证据图本身色彩复杂、信息密度高；UI 壳层必须**清透、低噪、克制**，把视觉焦点还给图像与数据。
2. **智能体对话体验**：全局 `/agent` 工作台面向多模态推理与主动巡检，需具备类似 **Gemini 网页版** 与 **DeepSeek Harness** 的**空气感、轻盈感与微光层次**。
3. **高密度中后台操作**：资源/模型/算法/任务/结果等列表与配置页追求高信噪比，不能靠“高饱和实心块 + 1px 硬黑框”堆砌层次，而应通过**色温面差、轻透语义徽章、微弱阴影与克制留白**建立秩序。

### 四大核心设计原则

| 原则 | 含义 | 反模式（禁止） |
| :--- | :--- | :--- |
| **1. 靠“面”托起，不靠“线”硬切** | 用极浅冷蓝灰壳层（`--sidebar`）托起纯白画布（`--background`），弱化分割线透明度（`/50`–`/70`） | 侧栏、会话栏、顶栏、画布同为纯白，全靠 `1px solid` 灰线画“框中框” |
| **2. 冷调净透，拒绝死灰与死黑** | 中性色统一带极微弱冷蓝偏色（Hue `250°–258°`），正文用深靛蓝灰替代纯黑 | 使用无色温 `zinc`/`neutral` 死灰或 `#000`/`#09090B` 纯黑文字 |
| **3. 一主一辅，语义克制** | **清透钴蓝**为唯一全局主色；**靛紫微光（`--ai-accent`）**仅作 AI/Agent 局部点缀；状态徽章一律“浅底微边 + 状态点” | 全局混用深青绿与高饱和紫；表格整列铺满高饱和实心徽章 |
| **4. 字体分工，呼吸有度** | 正文与界面回归无衬线体（`Inter Variable` + 系统无衬线中文）；等宽体仅用于代码、ID、DSL、数值 | 全局 `html { font-mono }` 导致界面拥挤呆板；随意硬编码非体系字号 |

---

## 2. 色彩系统（OKLCH Token 架构）

全部颜色定义收敛在 `yantoo-web/src/index.css` 的 `:root`、`.dark` 与 `@theme inline` 中，采用 **OKLCH 感知均匀色彩空间**。**业务代码严禁硬编码 Hex 值或原始 Tailwind 调色板类名（如 `bg-violet-600`、`border-gray-200`、`text-gray-900`）**，必须消费语义 Token。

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
| **全局品牌主色** | `--primary` | `oklch(0.546 0.215 262.8)` | `#2563EB` | 主操作按钮、激活链接、关键强调（白字对比度 5.1:1） |
| 主色前景色 | `--primary-foreground` | `oklch(0.99 0.004 255)` | `#FAFCFF` | 主色按钮文字 |
| 主色柔底 | `--primary-soft` | `oklch(0.955 0.025 256)` | `#EFF6FF` | 选中态淡底、悬停轻高亮 |
| **AI 专属点缀色** | `--ai-accent` | `oklch(0.56 0.205 278)` | `#5B5CE6` | **仅限** Agent Sparkles、深度思考开关、AI 引用标识 |
| AI 柔底 | `--ai-accent-soft` | `oklch(0.956 0.026 278)` | `#F1F0FF` | 深度思考激活胶囊、AI 拖拽高亮底 |
| 次级表面 | `--secondary` | `oklch(0.962 0.009 252)` | `#EFF3F9` | 次级按钮、Segmented Tabs 轨道、无框搜索底 |
| 次级前景色 | `--secondary-foreground` | `oklch(0.28 0.024 256)` | `#243248` | 次级按钮与标签文字 |
| 柔化背景 | `--muted` | `oklch(0.965 0.007 252)` | `#F2F5FA` | 表头淡底、只读区域、代码块底 |
| 辅助文字 | `--muted-foreground` | `oklch(0.515 0.022 254)` | `#607089` | 说明、时间戳、表头文字（对比度 4.9:1） |
| 悬停强调表面 | `--accent` | `oklch(0.955 0.012 254)` | `#EBF0F8` | 菜单项/列表行 Hover 底色 |
| 全局边框 | `--border` | `oklch(0.915 0.011 252)` | `#DFE6F0` | 卡片、表格外框（内部细线常用 `border-border/60`） |
| 输入框边框 | `--input` | `oklch(0.89 0.014 252)` | `#D6DFEC` | 默认表单输入框边线 |
| 聚焦光环 | `--ring` | `oklch(0.60 0.19 260)` | `#3B82F6` | 统一配合 `/25`–`/35` 透明度使用 |
| 危险操作色 | `--destructive` | `oklch(0.577 0.22 25)` | `#DC2626` | 删除、失败、严重告警 |

### 2.2 深色模式（Deep Slate Night）

深色模式同步保持冷蓝灰基调，拒绝纯黑 `#000000` 与死灰 `zinc-900`：

| 语义角色 | CSS 变量 | OKLCH 值 | 用途说明 |
| :--- | :--- | :--- | :--- |
| 壳层/侧栏底色 | `--sidebar` | `oklch(0.165 0.016 258)` | 深海石板壳层 |
| 主画布背景 | `--background` | `oklch(0.195 0.018 258)` | 比侧栏略亮 3%，在深色下同样“托起画布” |
| 卡片/浮层 | `--card` / `--popover` | `oklch(0.228 0.019 258)` | 轻微抬升层级 |
| 主文字 | `--foreground` | `oklch(0.955 0.008 252)` | 柔和冷白，避免纯白刺眼 |
| 辅助文字 | `--muted-foreground` | `oklch(0.69 0.020 254)` | 清晰可读的冷灰 |
| 品牌主色 | `--primary` | `oklch(0.64 0.195 258)` | 深底上适度提亮，确保对比度 |
| AI 专属点缀色 | `--ai-accent` | `oklch(0.68 0.18 278)` | 柔和电光靛紫 |
| 边框 | `--border` | `oklch(0.95 0.015 255 / 11%)` | 极细半透明冷白微边 |
| 侧栏选中态 | `--sidebar-accent` | `oklch(0.26 0.024 258)` | 浮起深蓝灰胶囊 |

### 2.3 状态语义色板（Tinted Soft Status System）

所有业务状态（资源就绪/失败、任务运行/完成、模型发布/草稿、服务在线/离线）**禁止使用实心高饱和胶囊**，统一使用 5 组轻透语义 Token：

| 语义档位 | 适用业务状态 | 浅色模式样式（底 / 字 / 描边 / 圆点） | 深色模式适配 |
| :--- | :--- | :--- | :--- |
| **`success`** | 就绪、在线、已发布、已完成（成功）、命中确认 | `bg-status-success-bg text-status-success ring-status-success/20` | `bg-emerald-500/15 text-emerald-300 ring-emerald-400/25` |
| **`info`** | 运行中、上传中、处理中、流式执行 | `bg-status-info-bg text-status-info ring-status-info/20`（配呼吸圆点） | `bg-blue-500/15 text-blue-300 ring-blue-400/25` |
| **`warning`** | 待启动、草稿、校验警告、需复核 | `bg-status-warning-bg text-status-warning ring-status-warning/25` | `bg-amber-500/15 text-amber-300 ring-amber-400/25` |
| **`danger`** | 失败、处理失败、错误、严重告警 | `bg-status-danger-bg text-status-danger ring-status-danger/20` | `bg-rose-500/15 text-rose-300 ring-rose-400/25` |
| **`neutral`** | 离线、已停止、已停用、未命中、已归档 | `bg-status-neutral-bg text-status-neutral ring-border/70` | `bg-slate-400/12 text-slate-300 ring-slate-400/20` |

### 2.4 任务流画布节点分类色（主题感知 Token）

任务流编辑器（`features/workflows`）保留节点左侧 4px 分类色条以支持快速扫视，但全部迁移为 CSS 变量（支持深浅色切换）：

- `--wf-canvas-bg` / `--wf-canvas-dot`：画布浅冷底 `oklch(0.982 0.005 252)` + 极淡点阵 `oklch(0.88 0.012 252)`（深色：`oklch(0.16 0.015 258)` + `oklch(0.32 0.018 258)`）
- `--wf-cat-input`：石板灰 `oklch(0.55 0.02 254)`（入口/参数）
- `--wf-cat-model`：天青蓝 `oklch(0.58 0.18 245)`（CV 模型 / VLM 检测 / 视觉算法）
- `--wf-cat-transform`：琥珀橙 `oklch(0.68 0.16 68)`（裁剪、叠框、图像变换）
- `--wf-cat-logic`：靛紫 `oklch(0.58 0.19 278)`（条件分支、合并、过滤）
- `--wf-cat-output`：翠绿 `oklch(0.58 0.16 156)`（输出 / 告警）

### 2.5 结构化抽取 Schema 字段类型语义色（主题感知 Token）

结构化抽取视觉算法的树形 Schema 编辑器与嵌套结果视图消费以下 6 组 OKLCH 类型 Token（同步映射至 `@theme inline` 的 `text-schema-type-*`，严禁在业务组件硬编码原始色板）：

- `--schema-type-string`：清翠绿 `oklch(0.47 0.145 156)`（深色：`oklch(0.75 0.14 156)`）
- `--schema-type-integer`：玫红 `oklch(0.52 0.19 355)`（深色：`oklch(0.76 0.16 355)`）
- `--schema-type-number`：琥珀橙 `oklch(0.54 0.165 55)`（深色：`oklch(0.78 0.14 60)`）
- `--schema-type-boolean`：钴蓝 `oklch(0.50 0.18 252)`（深色：`oklch(0.74 0.16 250)`）
- `--schema-type-object`：靛紫 `oklch(0.50 0.19 282)`（深色：`oklch(0.74 0.17 282)`）
- `--schema-type-array`：青碧 `oklch(0.49 0.14 205)`（深色：`oklch(0.74 0.13 205)`）

---

## 3. 字体与排版规范（Typography）

> **关键原则**：工业内网与 Docker 离线部署环境下，**禁止引入外部 Google Fonts CDN**。所有 WebFont 必须通过 `@fontsource-variable/*` 本地打包，中文走各操作系统原生高品质无衬线回退链。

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
| **无衬线正文** | 默认（`font-sans`） | 导航、按钮、表头、名称、正文、对话文本、提示语、表单标签 | 代码块、DSL、ID |
| **等宽技术体** | `font-mono` | 模型/算法/任务流 `code`、资源/任务 `id`、版本号 `v1.2`、`/skill` 指令、JSON/YAML/DSL、坐标系 | 中文说明、导航项、常规按钮 |
| **等宽数字** | `tabular-nums` | 表格文件大小、时长、时间戳、帧进度 `120/500`、耗时 `42ms`、置信度 `0.94` | 段落自然文本 |

### 3.3 字阶与行高体系

遵循现有 ESLint 规则 `yantoo-page/no-page-heading`：**业务页内禁用 `h1`–`h6`**，页面主标题统一在壳层顶栏面包屑呈现；页面内部层级通过 `div`/`span` 搭配以下字阶实现：

| 层级 | Class 组合 | 用途 |
| :--- | :--- | :--- |
| **Hero 欢迎语** | `text-2xl font-semibold tracking-tight text-foreground` | 仅限 Agent 空态居中问候语、登录页标题 |
| **区块/弹层标题** | `text-base font-semibold tracking-tight text-foreground` | `CardTitle`、`DialogTitle`、详情页分区标题 |
| **正文/控件默认** | `text-sm leading-relaxed text-foreground`（14px） | 表单项、列表主列、按钮、常规正文 |
| **紧凑数据/次级控件** | `text-[13px] leading-5`（13px）或 `text-xs`（12px） | 表格辅助列、侧栏分组标题、筛选条、时间戳 |
| **微标/角标** | `text-[11px] font-medium`（11px） | 徽章、节点类别标签、快捷键提示 `Kbd` |

---

## 4. 空间、圆角、阴影与光感体系（Elevation & Atmosphere）

### 4.1 圆角规范（适度柔和，消除生硬方框）

全局基准 `--radius: 0.625rem`（`10px`，由原 `0.45rem / 7.2px` 上调）：

| 元素层级 | 圆角 Class | 实际尺寸 | 适用对象 |
| :--- | :--- | :--- | :--- |
| 微控件 / 小标签 | `rounded-md` | `8px` | 小尺寸按钮（`sm`/`xs`）、缩略图、下拉菜单项 |
| 标准交互控件 | `rounded-lg` | `10px` | `Button`、`Input`、`SelectTrigger`、`SidebarMenuButton` |
| 容器 / 卡片 / 表格框 | `rounded-xl` | `12px` | `Card`、`DataTableFrame`、`Dialog`、`Popover` |
| 模态弹窗 | `rounded-2xl` | `16px` | `DialogContent`、`AlertDialogContent` |
| 沉浸式悬浮输入卡 | `rounded-3xl` | `24px` | `AgentComposer`（对齐 Gemini / DeepSeek） |
| 胶囊控件 | `rounded-full` | `9999px` | `Badge`、快捷提示胶囊、发送按钮、圆形图标按钮 |

### 4.2 阴影与通透材质（4 级微层级）

禁止使用纯黑重投影（`rgba(0,0,0,0.2)`），统一采用**冷靛灰低饱和弥散阴影**（基色 `15 23 42`）：

| 层级 | Utility / Token | 效果定义 | 使用场景 |
| :--- | :--- | :--- | :--- |
| **L0 平面** | 无阴影 + `border border-border/70` | 轻边框界定 | 页面内嵌分组框、普通表格外框 |
| **L1 轻托起** | `shadow-surface` | `0 1px 2px rgb(15 23 42 / 4%), 0 1px 3px rgb(15 23 42 / 3%)` | `SidebarInset` 主画布、侧栏选中态、标准 `Card` |
| **L2 悬浮交互** | `shadow-float` | `0 8px 28px -6px rgb(15 23 42 / 7%), 0 2px 8px -2px rgb(37 99 235 / 5%)` | `AgentComposer`、画布底部药丸工具栏、`Popover` / `Dropdown` |
| **L3 模态弹层** | `shadow-modal` | `0 20px 50px -12px rgb(15 23 42 / 14%), 0 4px 16px -4px rgb(15 23 42 / 6%)` | `Dialog`、`AlertDialog`、`Command` 面板 |

**通透毛玻璃材质（Translucent Surface）**：
- 顶栏吸顶区：`bg-background/80 backdrop-blur-md`
- 菜单与浮层（`SelectContent`、`DropdownMenuContent`、`PopoverContent`）：`bg-popover/85 backdrop-blur-xl backdrop-saturate-150 ring-1 ring-border/70 shadow-float`
- 对话框遮罩（`DialogOverlay`）：`bg-slate-950/20 backdrop-blur-[2px]`（告别暗沉黑幕）

### 4.3 氛围光晕（Ambient Glow）使用红线

吸收 Gemini 网页版的“光感”但严格克制，防止中后台花哨：
- **允许使用**：仅限 **Agent 空态居中画布（`.ambient-hero-glow`）** 与 **登录页视觉区**。
- **实现规范**：单一 `pointer-events-none` 径向渐变背景层，中心冷蓝 `rgba(59, 130, 246, 0.13)` → 过渡淡靛 `rgba(129, 140, 248, 0.06)` → `68%` 处完全透明，不叠加多余动画或噪点。
- **严禁使用**：列表页、表格页、表单详情页、任务流画布内禁止加渐变光晕，保持纯白净度。

---

## 5. 基础控件与壳层规范（Base Primitives）

所有基础控件均位于 `yantoo-web/src/components/ui/`，遵循以下统一调校标准：

### 5.1 应用壳层（`SidebarLayout` + `AppSidebar`）
- **壳层结构**：`AppSidebar` 使用 `Sidebar variant="sidebar" collapsible="icon"`（对标 Gemini 网页版与 DeepSeek Harness 的全铺齐平分屏），侧栏宽度收缩为紧凑的 `13rem`（`208px`，折叠态 `3rem` / `48px`）；侧栏底色为 `--sidebar`（极浅冷蓝灰），仅以极淡冷色细线（`border-sidebar-border/55`）自然过渡到右侧 100% 铺满视口的纯白 `SidebarInset`（无四周留白与外圆角），最大化 Agent、任务流画布与高密度表格的可视空间。主侧栏折叠触发器内置于 `SidebarHeader` 右侧（折叠态悬停 Logo 切换为展开按钮），辅以 `<SidebarRail />` 与 `⌘B` 快捷键；移动端（`< md`）在各模式顶部提供 `md:hidden` 抽屉触发器。
- **场景自适应三态顶栏（`RouteMeta.headerMode`）**：
  - **`hidden`**（`/agent`、`/agent/:sessionId`）：无全局顶栏，页面占满 `100svh`，会话栏与主侧栏顶部齐平；
  - **`merged`**（`/monitor`、`/workflows/:id/editor`）：隐藏全局顶栏，由页面专属工具栏（监控分屏条 / `EditorToolbar`）作为唯一顶栏，彻底消灭双顶栏；
  - **`standard`**（其余列表、详情、控制中心与系统设置页）：收敛为利落的 `h-11`（`44px`），`border-b border-border/50 bg-background/80 backdrop-blur-md`；左区承载面包屑与 `<PageHeaderMeta>`（总数/状态徽标），右区承载 `<PageHeaderActions>`（页面主操作按钮，至多 1 个 `default`）与平台级微组件（运行中任务呼吸胶囊、`⌘K` 全局命令面板触发器）。
- **导航选中态**：无硬描边，浅色模式为**浮起白底圆角胶囊**（`data-active:bg-background data-active:text-primary data-active:shadow-xs data-active:font-medium`），深色模式为柔提亮蓝灰底。
- **分组标签**：`text-[11px] font-medium tracking-wide text-muted-foreground/80`，上下留白克制清爽。
- **品牌 Logo（昼夜智鸮 · Vision Owl）**：采用去外框单色有机剪影与开放式负空间镂空（`fill-rule="evenodd"`），寓意 7×24 工业视觉守望与大小模型双瞳协同；统一通过 `src/components/common/brand-logo.tsx`（`<BrandMark />` / `<BrandLogo />`）渲染，消费 `--brand-mark-start` 至 `--brand-mark-end` 语义 Token 渐变（浅色模式为清透钴蓝→靛紫，深色模式自动转为偏冷白微光）；站点图标（`public/favicon.svg`、`public/logo.svg`）同步内置 `@media (prefers-color-scheme: dark)` 冷白适配，并配套 `favicon.ico` 与 `apple-touch-icon.png`。

### 5.2 按钮（`Button`）
- `default`（主操作）：`bg-primary text-primary-foreground shadow-[inset_0_1px_0_rgb(255_255_255/20%),0_1px_2px_rgb(37_99_235/25%)] hover:bg-primary/92` —— 顶部 1px 极细高光带来“清透立体感”，而非平板死色块。
- `outline`（次要操作）：`border-border/90 bg-background hover:bg-accent/70 shadow-2xs`。
- `secondary`（轻量底色操作）：`bg-secondary text-secondary-foreground hover:bg-secondary/80`。
- `ghost`（工具栏/表格行图标按钮）：默认低视觉重量，悬停呈现柔和 `bg-accent`。
- `destructive`（危险操作）：列表行内与确认框默认用轻透红底 `bg-destructive/10 text-destructive hover:bg-destructive/18`；仅在最终不可逆确认的主按钮上可使用实心 `destructive-solid`（按需扩展）。
- **页面主按钮克制原则**：同一工具栏/卡片内至多 **1 个** `variant="default"` 主按钮，其余并列操作使用 `outline` 或 `secondary`。

### 5.3 徽章与状态标签（`Badge` + `StatusBadge`）
- `Badge` 扩展轻透语义变体：`success`、`info`、`warning`、`danger`、`neutral`（全部为“浅底 + 同色系深字 + 极细内环 `ring-1 ring-inset`”）。
- `Badge` 的 `default` 变体改为**轻透主色胶囊**（`bg-primary-soft text-primary ring-1 ring-inset ring-primary/18`），彻底消灭表格中成片刺眼的实心大色块！若极少数场景确需实心徽章，显式使用 `variant="solid"`。
- 新增语义组合组件 `src/components/common/status-badge.tsx`（`<StatusBadge tone="success" dot pulse={false}>就绪</StatusBadge>`），统一收敛资源、模型、算法、任务、结果、服务状态渲染。

### 5.4 表格（`Table` + `DataTableFrame`）
- **外框**：`rounded-xl border border-border/75 bg-card shadow-surface overflow-hidden`（避免硬直深边框）。
- **表头**：`bg-muted/45 text-xs font-medium text-muted-foreground`（弱化表头字重与颜色，把视觉重心让给数据行；`h-10`）。
- **行与分割线**：行底边 `border-border/55`，悬停 `hover:bg-primary/[0.025]`（极淡冷蓝悬停感，通透明亮）。
- **右侧固定操作列（`TableActionBarHead` / `TableActionBarCell`）**：左侧分割线弱化为 `after:bg-border/55`，悬停实色混合同步使用 `primary/[0.025]` 等价实色或 `muted/45`。
- **行内操作按钮**：默认 `variant="ghost" size="icon-sm"`，非危险图标用 `text-muted-foreground hover:text-foreground`，删除图标悬停显红 `text-muted-foreground hover:text-destructive hover:bg-destructive/10`（静态时不再满屏刺眼红垃圾桶！）。

### 5.5 输入框、搜索框与标签页（`Input` / `Select` / `Tabs`）
- **表单内 `Input` / `SelectTrigger` / `Textarea`**：`h-8.5` 或 `h-9`（统一高度节奏），`border-input bg-background shadow-2xs focus-visible:border-primary/60 focus-visible:ring-3 focus-visible:ring-ring/25`。
- **工具栏搜索框（`variant="soft"` 或 `FilterSearchInput`）**：`bg-muted/65 border-transparent hover:bg-muted/85 focus-visible:bg-background focus-visible:border-primary/50`，大幅减少顶部筛选栏的杂乱线条。
- **分段 `Tabs`**：轨道 `bg-muted/80 rounded-lg p-0.5`，激活项 `bg-background text-foreground shadow-xs rounded-md`（冷灰轨道托起纯白滑块）。

### 5.6 卡片、弹窗与抽屉（`Card` / `Dialog` / `AlertDialog` / `Sheet`）
- `Card`：将原 `ring-1 ring-foreground/10`（偏暗黑边）改为 `border border-border/75 bg-card shadow-surface`；`CardFooter` 用 `bg-muted/35 border-t border-border/60`。
- `DialogContent` / `AlertDialogContent`：采用 `rounded-2xl border border-border/70 bg-card shadow-modal`，Footer 统一柔和底色与右对齐按钮节奏。

---

## 6. 六大页面范式（Page Archetypes）

Yantoo 全部现有及未来页面归入 6 类范式，新页面按所属范式直接套用骨架：

### 范式 A · 沉浸式 AI 对话工作台（`/agent`、`layout: "full"`）
- **借鉴对象**：Gemini 网页版（中心冷蓝光晕 + 大圆角悬浮输入框）+ DeepSeek Harness（冷灰极简会话栏 + 克制交互）。
- **结构规范**：
  - 左侧历史会话栏：`w-64`，底色 `bg-sidebar/55`，右侧极淡边线 `border-r border-border/50`；顶部“新会话”按钮采用无硬边纯白微阴影胶囊（`bg-background shadow-xs hover:bg-background/90`）；搜索框采用无框柔底样式；选中会话使用 `bg-background shadow-2xs text-foreground font-medium`。
  - 空态画布：挂载 `.ambient-hero-glow` 柔和中心冷蓝光晕；欢迎语使用无衬线 `text-2xl font-semibold`，仅保留一颗小巧 `--ai-accent` 星标点缀。
  - `AgentComposer`：`rounded-3xl bg-background/92 backdrop-blur-md border border-border/80 shadow-float`，聚焦态用清透蓝光环 `focus-within:border-primary/45 focus-within:ring-4 focus-within:ring-primary/12`；底部发送按钮统一用 `bg-primary`（不再硬编码 `bg-violet-600`）；“深度思考”开关激活态使用 `bg-ai-accent-soft text-ai-accent border-ai-accent/25`。
  - 快捷场景胶囊：无重边框，改用 `bg-background/80 border-border/65 shadow-2xs hover:border-primary/35 hover:bg-primary-soft/60`。
  - 对话流吸底区：移除硬切 `border-t`，改用底部渐变淡出遮罩 + 悬浮 `AgentComposer`。

### 范式 B · 高密度数据列表页（`/resources`、`/models`、`/vision-algorithms`、`/workflows`、`/tasks`、`/results`、`/alarms`、`/apps`）
- **统一骨架**：
  1. **顶部单行工具栏**（`flex flex-wrap items-center gap-2.5`）：左侧状态/类型 `Tabs`（最多 1 组），右侧软底搜索框 + 紧凑筛选器 + 1 个主按钮（`default`）+ 0~1 个次操作按钮（`outline`）。
  2. **数据表容器**：统一使用 `DataTableFrame`（`rounded-xl border border-border/75 bg-card shadow-surface`）。
  3. **列表单元格规范**：
     - 缩略图：`rounded-lg border border-border/60 object-cover`。
     - 主名称列：`font-medium text-foreground hover:text-primary transition-colors`。
     - 状态列：一律 `<StatusBadge>`（浅底微边 + 圆点）。
     - 元数据列（大小/时间/数量）：`text-xs text-muted-foreground tabular-nums`。
     - 操作列：右侧固定，图标默认柔和灰，删除图标仅 Hover 显红。
  4. **底部分页条**：统一抽离为 `<PaginationBar>`，左统计（`text-xs text-muted-foreground tabular-nums`），右上一页/下一页（`variant="outline" size="sm"`）。

### 范式 C · 资产详情、表单创建与试运行页（`/resources/:id`、`/models/:id`、`/vision-algorithms/:id`、`/tasks/:id`、`/tasks/new`、`/results/:id`）
- **顶部概览条**：左侧实体名 + `<StatusBadge>` + `font-mono` 编码胶囊；右侧操作按钮组（1 个主操作 + 次要操作）。
- **分栏布局**：详情与试运行采用“左主内容 / 右证据或试运行”双栏，间距 `gap-5`，卡片统一 `Card` L1 层级，禁止在卡片内再嵌套多层带边框小卡片（改用 `bg-muted/45 rounded-lg p-3` 的无框柔底分区）。
- **结构化树形配置表（无框化范式）**：如视觉算法 Schema 编辑器，外层仅用单一极轻容器边框（`rounded-xl border border-border/70 bg-card`），内部零竖向网格线、行间仅用极淡横线（`border-border/45`）；行内输入采用幽灵输入态（静态透明无框、Hover 显柔底、Focus 显边线与光环），低频约束收入行尾 `⚙` Popover。
- **表单吸底操作条**：长表单页底部粘性操作条使用 `bg-background/85 backdrop-blur-md border-t border-border/60`。

### 范式 D · 可视化节点画布工作台（`/workflows/:id/editor`、`layout: "full"`）
- **画布表面**：使用 `--wf-canvas-bg` + `--wf-canvas-dot` 极淡冷点阵，深浅色自适应。
- **操作条**：`h-12 bg-background/90 backdrop-blur-md border-b border-border/65`，彻底替换硬编码 `bg-white border-gray-200 text-gray-900`。
- **节点卡片**：`rounded-xl border border-border/80 bg-card shadow-surface`，左侧 `4px` 分类色条消费 `--wf-cat-*` Token，选中态外环使用 `ring-2 ring-primary/40`，把手悬停使用 `hover:border-primary`（替代硬编码 `hover:!border-violet-700`）。
- **底部工具栏与试运行面板**：底部悬浮药丸采用 `rounded-full bg-popover/90 backdrop-blur-xl border border-border/70 shadow-float`；右侧试运行面板用 `bg-card border-l border-border/65`。

### 范式 E · 控制台、系统设置与文档页（`/`、`/settings/*`、`/changelog`）
- **控制台（未来实现）**：顶部 KPI 指标卡采用轻盈白卡 + 柔和浅底图标圆块（`bg-primary-soft text-primary`）+ `tabular-nums` 大数字；图表严格使用 `--chart-1` 至 `--chart-5` 和谐蓝青靛色板（替代原橙棕色默认 chart 色板）。
- **系统设置**：左侧二级菜单使用与主侧栏一致的无框柔选态（激活 `bg-primary-soft text-primary font-medium`，悬停 `hover:bg-muted/70`）。

### 范式 F · 认证登录页（`/login`）
- 左侧品牌区：冷蓝轻透渐变蒙版 + 清晰视觉焦点；右侧登录表单：洁净纯白 + 中心微弱冷光晕 + `h-10` 柔和圆角输入框 + 品牌主色按钮。

---

## 7. shadcn/ui 新控件接入与治理规范（长效控制实践）

`yantoo-web` 采用 `shadcn`（`base-nova` + `@base-ui/react` + Tailwind v4 + Tabler Icons）。为保证后续执行 `pnpm dlx shadcn@latest add <name>` 新增控件时不破坏“晴空透亮”风格，必须严格执行以下 **4 层治理防线**：

### 防线 1：`shadcn add` 准入检查清单（新增控件必做）
每次通过 CLI 添加新组件到 `src/components/ui/` 后，开发者/Agent 必须检查并微调以下 5 项：
1. **描边去暗黑**：将新生成组件中的 `ring-foreground/10` 统一替换为 `border border-border/75`（容器）或 `ring-1 ring-border/70`（浮层）。
2. **阴影用体系**：将 `shadow-md` / `shadow-lg` 对齐为体系阴影 `shadow-surface` / `shadow-float` / `shadow-modal`。
3. **浮层加通透**：菜单/弹层类组件确保带有 `bg-popover/85 backdrop-blur-xl backdrop-saturate-150`。
4. **字体对齐**：确认组件内未误写 `font-mono` 到非代码文本上（`font-heading` 已通过 `@theme` 映射到 `--font-sans`，无需额外替换）。
5. **不覆盖已定制基座**：执行 `shadcn add` 时若提示覆盖已有基础组件（`button`、`badge`、`card`、`table`、`input`、`tabs`、`sidebar`、`dialog`、`select`），**一律选 N 拒绝覆盖**。

### 防线 2：复用领域模式组件（Patterns）
在 `src/components/common/` 沉淀 4 个高频轻量组合组件，新业务页直接复用，避免各自手写样式：
- `StatusBadge`：统一轻透状态徽章（含可选圆点与脉冲动效）。
- `DataTableFrame`：统一列表表格外框容器（圆角、细边、微投影、溢出处理）。
- `PaginationBar`：统一底部统计与分页控件。
- `SearchInput`：统一带放大镜图标、清除按钮的软底搜索框。

### 防线 3：ESLint 静态门禁（自动拦截回归）
延续仓库已有 `eslint-rules/no-page-heading.js` 的轻量 AST 门禁模式，新增自定义规则并在 `./scripts/check.sh` 中执行：
- `yantoo-page/no-page-heading`（已有，`error`）：禁止业务页内使用 `h1`–`h6`。
- `yantoo-design/no-raw-color-class`（新增，初期 `warn`，全量迁移后升 `error`）：禁止在 `src/features/**` 中直接书写 `violet-*`、`purple-*`、`gray-*`、`zinc-*`、`teal-*` 或任意 Hex 颜色（如 `#[0-9a-fA-F]{3,8}`），强制使用语义 Token 或 `StatusBadge`；`src/components/media/**`（图像检测框叠加绘制）等白名单文件除外。

### 防线 4：文档与 PR 协作钩子
- 在仓库根 `AGENTS.md` 的「重要约定」与「文档权威顺序」中引入 `DESIGN.md`。
- 前端 PR 模板/自检清单加入 3 项必查：
  - [ ] 浅色模式与深色模式均已检查，无硬编码亮/暗色失效；
  - [ ] 未使用原始色值/实心大色块状态徽章，复用 `StatusBadge` 与语义 Token；
  - [ ] 若新增 shadcn 控件，已按 `DESIGN.md §7` 完成 5 项微调。

---

## 8. 速查表（Agent / 开发者 10 秒自检）

- **我要写页面背景 / 侧栏 / 卡片**：纯白 `bg-background`、侧栏 `bg-sidebar`、卡片 `bg-card border border-border/75 shadow-surface`。
- **我要写主按钮 / AI 特性点缀**：主按钮用 `<Button>`（钴蓝 `--primary`）；仅 Agent 图标/思考开关用 `text-ai-accent` / `bg-ai-accent-soft`。
- **我要写状态标签**：一律用 `<StatusBadge tone="success|info|warning|danger|neutral" dot>`，禁止 `<Badge variant="default">` 渲染成片实心深色块。
- **我要写编码 / ID / 数值 / 时间**：编码与 ID 加 `font-mono`，数值与时间加 `tabular-nums`。
- **我要写列表搜索框**：用 `<SearchInput />`（无硬边框软底），不要直接堆满边框 `<Input />`。
- **我要写表格行删除按钮**：`variant="ghost" size="icon-sm" className="text-muted-foreground hover:bg-destructive/10 hover:text-destructive"`。
