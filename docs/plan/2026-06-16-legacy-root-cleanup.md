# 根 legacy 单体清理计划

## 背景

GitHub issue #1 的 P0/P1 项要求清理根目录遗留 `src/` 与根配置。当前仓库真实运行入口是 pnpm workspace 中的 `apps/web`、`packages/*`，根 `src/` 不在 `pnpm-workspace.yaml` 内，Docker 构建也通过 `.dockerignore` 排除根 `src/`。

## 目标

- 删除不参与 monorepo 构建、测试、部署的根 legacy 单体源码与配置。
- 保留 live app 与共享包所需的配置，例如 `tsconfig.base.json`、Docker/Compose、workspace package 配置。
- 降低搜索、审计、测试覆盖和贡献者入口的混淆。

## 清理范围

本轮删除以下 legacy 单体文件或目录：

- 根 `src/`：旧单体 Next 应用源码与死测试。
- 根 `public/`：旧单体静态资产副本，真实资产位于 `apps/web/public/`。
- 根 `next.config.mjs`：旧单体 Next 配置，真实配置位于 `apps/web/next.config.mjs`。
- 根 `vitest.config.ts`：只覆盖根 `src/test/**` 的旧测试配置。
- 根 `components.json`：旧 Shadcn 配置，真实配置位于 `apps/web/components.json`。
- 根 `source.config.ts`：旧 Fumadocs 配置，真实配置位于 `apps/web/source.config.ts`。
- 根 `postcss.config.mjs`：旧单体 PostCSS 配置，真实配置位于 `apps/web/postcss.config.mjs`。
- 根 `tsconfig.json`：旧单体 Next TypeScript 配置，真实包继承 `tsconfig.base.json`。
- 根 `drizzle.config.ts` 与根 `drizzle/`：旧单体数据库配置与迁移树，真实迁移位于 `packages/database/drizzle/`。
- 根 `deploy-build.bat`：按根 `.next` 打包的旧部署脚本，当前 Docker/CI/README 以 `Dockerfile.web` 与 `apps/web` 为准。

## 保留范围

- `tsconfig.base.json`：所有 workspace package 仍继承它。
- `apps/web/**`：真实 Next 应用。
- `packages/**`：真实共享包与数据库包。
- Docker/Compose 与 CI 配置：仍是当前部署和验证入口。
- `start-prod.sh`：虽然需要后续复核，但它已包含 `apps/web/.next/standalone` 逻辑，本轮不扩大范围删除。

## 验证策略

- 用 `git grep` 确认删除目标不再被 live 脚本、Docker、CI 直接引用。
- 删除后检查 `git status`，确保只提交本轮 legacy 清理相关文件。
- 运行可用的静态检查；若当前 shell 仍无 Node/pnpm，则记录验证缺口。
- 用 GitHub PR 说明本轮不触碰 live `apps/web` 业务代码。

## 风险与回滚

- 风险：有人仍手动依赖根单体入口运行旧应用。
- 缓解：issue 与已有文档均确认根 `src/` 是 legacy 死代码；真实入口为 `apps/web`。
- 回滚：该变更是纯删除，可通过 git revert 恢复。
