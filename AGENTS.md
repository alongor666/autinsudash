# Repository Guidelines (`alongor666/autinsudash`)

全程使用中文沟通。本文件是本仓库（车险多维分析系统，纯静态导出 Next.js 应用）Agent 指令的**唯一事实源**；`CLAUDE.md` 与 `.trae/rules/project_rules.md` 为各工具入口副本，遵循本文件约定，不再重复维护细则。

## 1. 工作边界与判断原则

- **区分讨论与执行**：按语义和上下文辨别纯讨论、状态查询与执行委托（包括礼貌问句形式的明确修改请求）。纯讨论只给判断与可行方案，不改文件；范围明确、低风险可逆的常规开发、修复与检查在授权范围内直接执行，不设“所有操作都必须先停下等待确认”的机械前置门。
- **暂停与授权边界**：用户要求暂停后，后续的状态查询或讨论不构成恢复写入或新授权，核实并如实汇报当前状态即可。常规任务内的独立分支开发、本地校验、相关说明更新与可评审 PR 沿用已有委托；以下操作须逐项获得明确授权：
  - 合并到默认分支 `pujt` 或强推；
  - 修改 `.github/workflows/` 部署流水线或发布到 GitHub Pages；
  - 删除或覆盖非本次创建的资产；
  - 扩大范围改动其他仓库，或接触/提交真实业务明细数据与凭据。
- **业务口径与事实纠错**：已在本文件或本仓源码明确锚定的业务口径直接复用，不重复反问；涉及新增、调整或存在歧义的指标公式、阈值区间、筛选口径或客户类别映射时，暂停并列出依据与选项请用户裁决。遇到用户质疑或文档与代码矛盾时，先以 `src/`、`package.json`、`next.config.ts` 与命令实测结果核查：判断有误直接修正，事实支持原结论则摆出源码或实测证据说明，不无条件迎合，也不盲从旧文档。
- **验证诚实性**：汇报检查结果时，明确区分“已实测通过”“实测失败（含既有基线错误）”与“未执行（如工作区缺少 `node_modules`）”。严禁将未执行、跳过或被构建配置静默忽略的检查记为通过，严禁通过降标、删用例或放宽配置求过。

## 2. 实际架构与目录速览

本应用为**纯前端静态导出**架构（`next.config.ts` 启用 `output: 'export'`，生产环境 `basePath: '/autinsudash'`，开发环境为空），无后端 API 路由与服务端 AI 流程（原 `src/ai` 与 Genkit 脚本已移除，AI 能力仅保留前端静态适配与标记解析）。

- `src/app/`：Next.js App Router 入口与全局样式；`page.tsx` 通过 `useState` 切换六大板块：`overview`（经营概览）、`trend`（趋势洞察）、`structure`（结构分析）、`comparison`（对比分析）、`expense`（费用分析）、`settings`（设置）。
- `src/components/dashboard/`：仪表盘核心业务组件（`header.tsx`、`time-period-toggle.tsx`、`kpi-grid.tsx`、`weekly-trend.tsx`、`customer-performance.tsx`、`comparison-analysis.tsx`、`settings-menu.tsx`、`ai-deterioration-analysis.tsx`、`ai-analysis-display.tsx` 等）。
- `src/components/ui/`：shadcn/ui 基础 UI 组件。
- `src/contexts/data-context.tsx` 与 `src/hooks/`：全局数据状态、`timePeriod`（年累计 / 当周）切换与筛选聚合（`use-filtered-data.ts`、`use-kpi-data.ts`）。
- `src/lib/`：纯函数与数据层，避免混入 UI 副作用：
  - `types.ts`：核心类型定义（`RawDataRow`、`KPIKey`、`Filters`、`TimePeriod` 等）；
  - `csv.ts`：26 列 CSV 导入校验、模板导出与数据导出；
  - `idb.ts`：IndexedDB 客户端持久化；
  - `kpi-calculator.ts`：年累计与周度核心 KPI 计算；
  - `utils.ts`：周度增量（`computeDeltaRows`）、图表聚合（`aggregateChartData`）、车辆属性归一化（`normalizeVehicleAttributes`）与格式化；
  - `color-scale.ts`：满期边际贡献率四区间颜色映射；
  - `data.ts`：默认配置、筛选项与客户类别组合规则（`customerCategoryCombinations`）；
  - `ai-markup.ts`：AI 报告标记语言解析；
  - `metrics-engine.ts`：指标计算引擎。

## 3. 常用命令与质量闸门

以 `package.json` 与 `next.config.ts` 实际配置为准：

- `npm run dev`：运行 `next dev` 启动本地开发服务器（默认端口 `3000`；需自定义端口可用 `npx next dev -p <port>`）。
- `npm run build`：运行 `next build`，生成静态站点产物到 `out/`。
  - **重要提醒**：`next.config.ts` 当前开启了 `typescript.ignoreBuildErrors: true` 与 `eslint.ignoreDuringBuilds: true`，因此 `npm run build` 成功**不能**替代类型检查与 Lint 检查。
- `npx serve out -p 3000`：本地预览静态导出目录 `out/`（`output: 'export'` 模式下 `npm run start` 不适用）。
- `npx tsc --noEmit`：运行 TypeScript 类型检查（`package.json` 未内置 `typecheck` 脚本）。若发现与本次改动无关的既有基线错误，如实列明区分，不混报也不越权顺手大改。
- `npm run lint`：运行 `next lint` 执行 ESLint 检查。
- **测试现状**：仓库目前无自动化测试框架与 `npm test` 脚本（仅有 `test-ai-markup.html`、`test-aliases.html` 两个手工静态验证页）。新增核心计算、CSV 解析或 IndexedDB 逻辑时，建议补充 Vitest / React Testing Library 测试（`*.test.ts(x)`），且夹具必须使用合成或脱敏数据。

## 4. 核心业务口径与展示契约

### 数据安全与导入契约
- **敏感数据红线**：严禁向仓库提交真实业务明细 CSV/Excel、`.env`、凭据、密钥或含真实数据的 `bug/` 排查文件（与 `.gitignore` 一致）；示例与测试夹具必须脱敏或合成。
- **CSV 模板契约**（事实源：`src/lib/csv.ts` 中 `CSV_HEADERS`）：共 **26 列**，导入校验按列顺序匹配；`reported_claim_payment_yuan` 与 `expense_amount_yuan` 允许负值（冲销）。
- **车辆属性归一化**（事实源：`src/lib/utils.ts`）：`is_new_energy_vehicle` 统一为 `新能源` / `燃油`，`is_transferred_vehicle` 统一为 `过户` / `非过户`，导入旧的 `是`/`否`、布尔值或 `1`/`0` 时自动转换。

### KPI 聚合口径
率值指标必须在聚合后计算，严禁对行级率值直接算术平均（事实源：`src/lib/kpi-calculator.ts`、`src/components/dashboard/kpi-grid.tsx`）：
- **满期赔付率**：`SUM(reported_claim_payment_yuan) / SUM(matured_premium_yuan) × 100`
- **费用率**：`SUM(expense_amount_yuan) / SUM(signed_premium_yuan) × 100`
- **满期边际贡献率**：`SUM(marginal_contribution_amount_yuan) / SUM(matured_premium_yuan) × 100`

### 图表显示规范
- **颜色映射**（基于满期边际贡献率，事实源：`src/lib/color-scale.ts`）：
  - **绿色系**：`> 12%`，数值越大颜色越深；
  - **蓝色系**：`8%–12%`（含边界），数值越大颜色越深；
  - **黄色系**：`4%–8%`（含 4% 不含 8%），数值越小颜色越深；
  - **红色系**：`< 4%`，数值越小颜色越深。
- **排序规范**：所有图表必须支持从大到小与从小到大的排序切换，默认排序按业务需要确定。
- **数值显示规范**：
  - **绝对值**：取整数显示（如保费金额/万元、件数）；
  - **率值或占比**：百分比形式，保留两位小数（如 `12.34%`）；
  - **商业险自主系数**：保留三位小数。
- **数值标签规范**：图表默认隐藏静态数值标签，悬停时通过 Tooltip 展示详细数值。

## 5. 代码风格、提交与文档同步

- **代码规范**：全仓使用 TypeScript，优先函数式组件与 Hook，Tailwind 工具类组合样式，2 空格缩进，内部模块优先使用 `@/` 别名导入。组件文件沿用现有 kebab-case 命名（如 `kpi-grid.tsx`），导出的 React 组件符号使用 PascalCase（如 `KpiGrid`）。
- **提交与 PR**：提交标题使用祈使句（推荐 `feat:`、`fix:`、`refactor:`、`docs:` 前缀），并在 PR 中写明变更摘要、实际执行的校验命令与结果；涉及界面改动时补充界面验证证据，涉及数据格式变动时说明兼容与迁移方式。
- **按影响面同步文档**：仅在改动实际影响用户功能、架构、命令、业务口径或阶段状态时，同步对应的受影响文档（`README.md`、`prd.md`、`开发进度.md`、`AGENTS.md`）。纯内部修复或局部重构不机械触碰无关文档。

## 6. 按需参考入口与缺失兜底

低频背景与产品细则按需查阅，非每次任务的强制前置步骤：

- `README.md`：查阅全部 16 项 KPI 公式、26 列模板字段清单与面向用户的功能说明时读取。
- `prd.md`：查阅产品需求、筛选交互设计、导入校验细则与信息架构时读取（注意文件名小写）。
- `开发进度.md`：评估静态部署重构背景、M0 模块状态或后续演进方向时按需读取。
- `PLAN.md` 与 `docs/blueprint.md`：仅作历史路线图与早期脚手架归档参考，**不作为现行命令、架构或视觉色彩规范依据**（`docs/blueprint.md` 的蓝/青主色已过时，与现行状态色体系冲突）。
- **入口缺失或冲突兜底**：若上述任一文档缺失、不可读或与实现不一致，直接以 `src/`、`package.json`、`next.config.ts` 与 `.github/workflows/` 为事实源核查执行，并在回报中注明文档缺口或漂移。
