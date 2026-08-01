# AI 平台及相关仓库：GitHub 分支与 Actions 使用规则

版本：1.1  
日期：2026-08-01  
适用范围：AI Development Platform，以及 stock、liuyao-helper、liuyao-web、liuyao-zhushou、liuyao-case-harvester 等相关仓库。

## 0. Authoritative policy locator（强制）

- Authoritative branch：`policy/github-write-safety-20260801`
- Authoritative path：`docs/GITHUB_BRANCH_ACTIONS_POLICY.md`
- Fail-closed：`true`

开始任何 GitHub 写操作之前，必须先从上述分支和路径读取本文件，然后重新检查目标仓库当前 `.github/workflows`，确认写入目标为独立分支。未经用户本轮明确批准，不得创建 PR，不得直接写入或合并 `main`。若本文件缺失、无法读取、版本冲突或 workflow 无法复核，必须停止写操作。

## 一、核心规则

1. `main` 始终作为稳定、可发布的正式分支。
2. 日常开发、修复和阶段性功能必须在独立分支中完成。
3. 未经用户明确批准，不得直接向 `main` 写入，不得创建 Pull Request，不得合并到 `main`。
4. 新分支中的修改不会改变 `main`、线上网站或正式发布版本。
5. 当前阶段全部完成、本机验证通过、最终差异审查通过后，再一次性合并到 `main`。
6. 不使用一个永久开发分支长期堆积所有未来工作；一个完整任务或阶段使用一个分支，完成后合并并结束该分支。

## 二、新分支工作对软件功能的影响

- `main`：不受影响，继续保持当前稳定版本。
- GitHub Pages / 线上网站：不会更新，仍运行 `main` 的版本。
- 本机测试：切换到新分支后，可以完整运行和测试新功能。
- 其他电脑：拉取并切换到该分支后，也可以测试。
- 正式发布：只有合并或直接更新 `main` 后才会发生。

## 三、标准工作流程

1. 从当前稳定 `main` 创建本次任务或阶段分支。
2. 所有修改只提交到该分支。
3. 分支内允许多个清晰、可追踪的 commit。
4. 不创建 PR，不合并 `main`，避免自动触发 GitHub Actions。
5. 在 Windows 本机完成真实运行、测试和验收。
6. 检查最终 commit、文件范围和完整 diff。
7. 用户明确批准后，一次合并或更新 `main`。
8. 让必要的 Actions 只在最终发布时运行一次。
9. 发布确认后删除或归档该任务分支；下一阶段重新从最新 `main` 创建分支。

推荐分支命名：

- `task/<task-id>-<short-name>`
- `phase/<phase-number>-<short-name>`
- `fix/<short-name>`

## 四、当前仓库的具体规则

### stock

- 已检查 `main` 和 `phase3`。
- 当前没有已发现的 `.github/workflows`。
- 直接提交不会触发该仓库自身的 GitHub Actions。
- 仍建议按任务分支工作，避免影响稳定版本。

### liuyao-helper

- 当前没有已发现的 `.github/workflows`。
- 直接提交不会触发该仓库自身的 GitHub Actions。
- 仍建议按任务分支工作。

### liuyao-web

- 存在 GitHub Pages 部署和大型 Phase 17 gate。
- 推送 `main` 会运行 Pages 构建、部署和 smoke test。
- 部分 `main` 路径变更会同时运行大型 Linux + Windows gate。
- 针对 `main` 创建 PR 也会触发 gate。
- 固定规则：只提交独立分支，不创建 PR，不更新 `main`，直至用户最终批准。

### liuyao-zhushou

- 推送 `main` 会自动运行 GitHub Pages build + deploy。
- 推送普通功能分支不会触发当前 workflow。
- 固定规则：只提交独立分支，最终稳定后再更新 `main`。

### liuyao-case-harvester

- 推送 `main` 或创建 PR 都会运行完整 CI。
- CI 包含 pytest、Ruff、mypy、Phase self-test、database doctor 和失败日志 artifact。
- 固定规则：只提交独立分支，不创建 PR，最终稳定后再更新 `main`。

### AI Development Platform

- 当前 GitHub 连接尚未发现对应的 AI Platform 仓库。
- 在仓库推送并授权前，不能通过 GitHub 直接读取或修改该项目。
- 将来接入后，也默认执行本文件中的相同分支和 Actions 规则。

## 五、每次 GitHub 写操作前的强制 gate

开始任何创建分支、修改文件、提交、PR 或合并操作前，必须：

1. 从 `policy/github-write-safety-20260801` 分支读取 `docs/GITHUB_BRANCH_ACTIONS_POLICY.md`。
2. 确认文件版本、适用仓库和 fail-closed 要求。
3. 检查目标仓库 `.github/workflows` 当前实际内容，不能只依赖旧记录。
4. 确认目标是独立分支，而不是 `main`。
5. 除非用户本轮明确批准，否则不得创建 PR、直接写入 `main` 或合并 `main`。
6. 如果 policy 文件缺失、内容冲突、无法读取，或 workflow 无法可靠复核，停止写操作并报告，不得凭记忆继续。

### 固定默认指令

> 未经用户本轮明确批准，不得直接向 main 写入、不得创建 PR、不得合并。所有修改必须在独立任务/阶段分支完成；完成真实本机验证和最终差异审查后，再一次性更新 main，以尽量只运行一次必要的 GitHub Actions。

## 六、最终原则

新分支开发本身不会影响正式软件。正确做法是：保持 `main` 稳定，在独立阶段分支完成修改和真实验证，确认全部稳定后，再一次合并到 `main`。这样既保护线上功能，也减少 Actions 消耗。
