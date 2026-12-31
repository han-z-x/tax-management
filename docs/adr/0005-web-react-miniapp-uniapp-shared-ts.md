---
status: accepted
---

# Web 端用 React、小程序保留 uni-app，两端只通过 packages/shared 共享纯 TypeScript

plan V0.14 把管理端前端从 Vue 3 改为 React 19（shadcn/ui 与 TanStack Query / Table 都是 React 原生），但小程序保留 uni-app（plan D10：微信生态最成熟、免安装触达成本最低）。结果是同一仓库并存 React 与 Vue 两种框架。我们决定不为"统一语言"改用 Taro，而是把两端共享限定为纯 TypeScript——OpenAPI 生成的类型、金额与时间格式化、文案、zod schema——放进 pnpm workspace 的 `packages/shared`，其中不得出现任何 React / Vue 代码。

## Considered Options

- Taro（React 语法的小程序框架）：语言统一，但微信生态与社区小于 uni-app；P1 小程序只有登录与工作台两个只读页，收益不抵迁移与长期维护风险。
- 两端各自复制、不共享：最简单，但 `schema.d.ts` 与金额格式化逻辑双份必然漂移——金额格式漂移在财务系统里是事故。

## Consequences

- 团队需同时掌握 React 与 Vue；Vue 仅限小程序，P1 体量极小。M2 小程序上线审批与报销表单时重新评估是否迁 Taro。
- 自定义 ESLint 规则做双端实现，放在 `packages/eslint-plugin-erp`。
- `packages/shared` 的"无框架依赖"由 ESLint `no-restricted-imports` 守护。
