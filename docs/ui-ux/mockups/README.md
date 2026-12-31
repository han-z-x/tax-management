# UI 示例图

按 `DESIGN.md` V2.1 的 OKLCH Token 与 `system-pages.md` 的页面规格手写的高保真示例，无任何外部依赖（不加载 CDN 字体与脚本）。

## 打开方式

- 直接双击 `index.html`（任意现代浏览器；Chrome / Edge 效果最佳）。
- 右下角工具条可切换页面与浅色 / 深色；加 `?bare=1` 隐藏工具条。

## 页面清单

| 文件 | 页面 | 范式 |
| :--- | :--- | :--- |
| `png/01-login.png` | 登录 | A |
| `png/01-dashboard.png` | 工作台（KPI + 图表 + 待办） | E |
| `png/01-bill-list.png` | 销售订单列表（页签 / 筛选 / 批量） | B |
| `png/01-bill-edit.png` | 销售订单编辑（草稿，幽灵输入 / 行校验 / 赠品行） | C |
| `png/01-report.png` | 科目余额表（试算平衡 / 可下钻） | B 报表变体 |
| `png/01-wizard.png` | 期末结账向导（阻断 / 提示） | D |
| `png/01-voucher.png` | 凭证（业务来源 · 已定稿 · 借贷平衡） | F |
| `png/01-masterdata.png` | 商品档案（左树右表） | C 骨架 |
| `png/01-writeoff.png` | 核销对话框 | L9 |
| `png/02-dark-*.png` | 登录 / 工作台 / 单据编辑 / 科目余额表的深色版 | — |

## 说明

- 截图视口 1440 × 900。
- 示例中的数据均为虚构。
- 字体走系统回退链（未安装 Inter 时显示微软雅黑），与真实打包后 `Inter Variable` 的字形略有差异。
- 图表为手写 SVG，用于示意 `--chart-1..5` 的用法；真实实现为 Recharts。
