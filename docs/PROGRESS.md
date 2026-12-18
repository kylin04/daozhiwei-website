# 项目进度记录

## 最近更新：2026-12-18

### 当前阶段

阶段 1：Git 版本管理与项目基线，已完成。Git 用户身份、`main` 分支、忽略规则、敏感信息扫描及代码质量验收均通过，首次基线提交已创建。此前 Codex 执行环境中的 `spawn EPERM` 未通过修改代码处理；项目负责人在普通 Windows PowerShell 中确认 Node.js 子进程启动、Next.js 源码编译、TypeScript 检查、静态页面生成及完整生产构建均通过。

### Git 与敏感信息检查

- Git 已安装：`2.56.1.windows.2`。
- 项目此前没有 Git 仓库；已在 `F:\daozhiwei-website` 初始化本地仓库，当前分支为 `main`，没有配置远程仓库。
- Git `user.name` 和 `user.email` 均已配置并完成验证；未修改全局 Git 配置，也不在项目文档中记录身份值。
- `.gitignore` 已通过 `git check-ignore` 验证 15 个样例路径，涵盖环境变量、Next.js 产物、依赖、根目录及嵌套缓存、凭据/密钥、数据库、日志、内部资料和个人信息命名文件；新增 `cache/` 规则也已验证。
- 使用 PowerShell 内置文件读取扫描 27 个项目文件，没有发现密钥、凭据或手机号、身份证号、邮箱等个人信息模式；扫描不输出匹配内容或实际值。Google Fonts 源码引用为 0。
- 本次提交前再次核对 `.gitignore`：`node_modules`、`.next`、`.env*`、密钥、凭据和缓存样例均被忽略。待提交路径共 25 个，不含环境变量、密钥或个人信息文件。
- 已创建首次基线提交，提交信息为 `chore: initialize DaoZhiwei website project`。依据为普通 Windows PowerShell 中已经通过的外部构建结果。提交后确认 `main` 分支工作区干净；未配置或推送远程仓库。

### 质量检查

- ESLint：`npm run lint` 通过。
- TypeScript：本地 `tsc --noEmit` 通过。
- 生产构建：此前 Codex 执行环境中 `npm run build` 在启动 TypeScript 子进程时遇到 `spawn EPERM`。项目负责人随后在 Codex 外部的普通 Windows PowerShell 中验证 Node.js 子进程启动成功，且 `npm run build` 完整通过：Next.js 源码编译、TypeScript 检查、静态页面生成及生产构建均成功。该结果由项目负责人报告，本轮未在 Codex 内部重复运行构建。
- 已从 `app/layout.tsx` 移除 `next/font/google` 引用，并在 `app/globals.css` 保留字体变量、使用系统无衬线及等宽字体栈；布局结构、颜色及非字体样式保持原样。源码中已无 Google Fonts 引用。
- 未安装依赖；首页内容和整体视觉布局未修改。

### 本轮完成项

- 建立本地 `main` 分支仓库并验证 `.gitignore` 规则。
- 验证 Git 用户身份已配置；验证 lint 与 TypeScript 检查通过。
- 移除生产构建对在线 Google Fonts 下载的依赖。
- 创建 `docs/GIT_WORKFLOW.md`，记录分支、提交、回滚和远程备份流程。
- 更新实施计划、架构说明、进度和更新日志以反映 Git 阶段现状及构建限制。
- 在普通 Windows PowerShell 外部验证完整生产构建通过后，完成敏感信息复核并创建首次本地基线提交。

### 待解决问题

- 阶段 1 无遗留验收项。项目没有远程仓库，也未进行推送。

### 下一步

进入阶段 2：需求与资料确认。先由企业代表确认官网目标、受众、真实业务及产品信息、联系方式、品牌资料和素材授权；未知信息继续标注为“待补充”。

### 阶段 0 记录

项目初始化与环境检查已完成：运行时与依赖版本已记录，长期规范及项目文档已建立，lint 和 TypeScript 基线检查通过。
