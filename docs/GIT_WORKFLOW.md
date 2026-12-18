# Git 工作流

## 当前仓库状态

项目使用本地 Git 仓库，默认分支为 `main`。Git 提交身份已配置并验证；首次基线提交 `chore: initialize DaoZhiwei website project` 已创建。提交前的生产构建由项目负责人在普通 Windows PowerShell 中完整验证通过，Git 忽略规则及敏感信息检查通过。当前没有远程仓库；远程创建和推送仍须另行明确授权。

## 分支管理

- `main`：保持可验证、可交付；阶段验收后的变更合入此分支。
- 新功能使用 `feat/<简短主题>`，缺陷修复使用 `fix/<简短主题>`，文档使用 `docs/<简短主题>`，维护任务使用 `chore/<简短主题>`。
- 分支从最新 `main` 创建，完成后检查差异、运行适用验证，再合并并删除已完成的短期分支。
- 页面设计和实现仍受项目阶段验收约束，分支工作不得跨阶段开展未授权内容。

## 提交规范

采用 Conventional Commits 前缀，提交主题用英文短句，正文可用中文：

- `feat:` 新功能
- `fix:` 缺陷修复
- `docs:` 文档变更
- `refactor:` 重构
- `style:` 纯格式或样式整理
- `test:` 测试变更
- `chore:` 工具、配置和维护任务
- `build:` 构建配置
- `ci:` 持续集成配置

每个提交聚焦一项逻辑变更。提交前执行：

```powershell
git status --short
git diff --check
git diff --cached --check
git diff --cached --name-only
npm run lint
.\node_modules\.bin\tsc.cmd --noEmit
npm run build
```

在暂存前检查 `.env*`、私钥、令牌、凭据、数据库备份、个人信息和企业内部资料。优先逐项暂存；不得对被忽略的敏感文件使用 `git add -f`。提交前确认暂存列表只包含本次批准的文件。

首次基线提交使用项目负责人指定的提交信息：`chore: initialize DaoZhiwei website project`。只有身份和必需检查均通过后才创建。

## 版本标记

发布版本使用语义化版本号 `vMAJOR.MINOR.PATCH`。在发布范围、版本号和发布授权确认前，不创建发布标签。可用 `git tag -a vX.Y.Z -m "Release vX.Y.Z"` 建立带注释标签；标签应对应已验收提交。

## 回退与恢复

- 已共享或已发布提交的回退优先使用 `git revert <commit>`，以新增反向提交保留历史。
- 未共享的最近提交确需调整时，先确认工作区和暂存区内容，再使用 `git reset --soft HEAD~1` 保留改动；如需取消暂存，可使用 `git reset`。
- 恢复单个文件前先备份未提交内容，再使用 `git restore --source=<commit> -- <path>`。
- 不把 `git reset --hard`、强制推送或删除标签作为常规回退方式；涉及丢弃工作内容的操作须先取得明确授权。

## 远程备份

- 当前没有远程仓库。创建或选择远程托管服务、设置 `origin`、创建公开/私有仓库及推送均须获得明确授权；默认不得创建公开仓库。
- 获准后优先使用私有远程仓库，先检查 `git remote -v`，确认仓库归属与可见性，再执行首次推送。
- 正常备份使用 `git push -u origin <branch>`；主分支受保护并经代码审查后合入。避免强制推送。
- 推送前再次检查提交历史与差异，确认无密钥、凭据、个人信息或仅供内部使用的资料。远程备份不能替代独立数据库备份。
