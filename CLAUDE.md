# CLAUDE.md

本文件是 Claude Code 在 `alongor666/autinsudash` 仓库中的工作入口。

## 唯一事实源

- 开始处理任务前，先读取仓库根目录的 [`AGENTS.md`](./AGENTS.md)。本仓库的工作边界、架构目录、真实命令、业务口径、图表显示规范与文档同步规则均以 `AGENTS.md` 为唯一事实源，不在本文件重复抄录。
- 低频背景资料按需读取（非每次任务强制前置）：
  - 完整 16 项 KPI 公式与 26 列模板说明：[`README.md`](./README.md)
  - 产品需求、筛选交互与校验细则：[`prd.md`](./prd.md)
  - 静态部署重构背景与 M0 模块状态：[`开发进度.md`](./开发进度.md)
  - `PLAN.md` 与 `docs/blueprint.md` 仅为历史归档，不作为现行命令或视觉配色规范依据。

## 入口缺失兜底

若 `AGENTS.md` 缺失或不可读，直接以 `package.json`、`next.config.ts` 与 `src/` 为事实源核查后继续工作，并保持以下硬边界：
1. 全程中文沟通；区分纯讨论/状态查询与明确执行委托，仅对未决业务口径、合并 `pujt`、改动 `.github/workflows/` 部署流程、破坏性操作或敏感数据请求确认。
2. 遵循纯静态导出架构（`next.config.ts` 中 `output: 'export'`，无 `src/ai` 服务端流程；CSV 为 `src/lib/csv.ts` 中的 26 列契约）。
3. 严禁提交真实业务 CSV/Excel、`.env`、凭据或含真实数据的 `bug/` 文件。
4. 本地校验使用 `npx tsc --noEmit`、`npm run lint` 与 `npm run build`（注意 `next.config.ts` 当前忽略构建期 TS/Lint 错误），如实区分通过、失败与未执行。
