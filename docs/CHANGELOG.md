# 更新日志

本文件记录项目范围、配置、文档和代码的可见变更。日期采用 `YYYY-MM-DD`。

## 2026-12-18

### 外部构建验收与首次基线提交

- 项目负责人在 Codex 外部的普通 Windows PowerShell 中完成验证：Node.js 子进程启动测试通过；`npm run build` 完整通过；Next.js 源码编译成功；TypeScript 检查通过；静态页面生成成功；生产环境构建成功。
- 此前 Codex 内部的 `spawn EPERM` 维持为执行环境权限限制的判断，未通过修改代码处理，也未在 Codex 内部重复运行生产构建。
- 提交前确认当前分支为 `main`，Git 用户身份已配置；未修改 Git 配置，未在文档中记录身份值。
- 复核 `.gitignore` 与全部待提交路径，未发现环境变量、密钥、凭据、数据库文件或个人信息；未使用 `git add -f`。
- 创建首次本地基线提交，提交信息为 `chore: initialize DaoZhiwei website project`。未创建远程仓库，未推送。
- 阶段 1（Git 版本管理与项目基线）验收状态更新为已完成。未修改页面，未安装依赖。

## 2026-12-13

- 新增项目实施计划、进度记录、素材收集清单、技术架构规划、初步视觉规范和功能需求文档。
- 在既有 `AGENTS.md` 中保留 Next.js 生成规则，并补充道滋味项目的长期开发、设计、内容、安全和阶段管理规范。
- 扩展 `.gitignore`，忽略凭据目录、密钥文件、本地数据库文件及日志。
- 检查 Node.js、npm 和已安装依赖；`npm run lint` 与 TypeScript `tsc --noEmit` 通过。
- 未修改页面源码、未安装依赖、未运行部署或远程推送操作。
- Git 状态无法获取：项目目录中未发现 `.git`。

### Git 版本管理与项目基线

- 安装检查确认 Git `2.56.1.windows.2`；在项目根目录初始化本地仓库，主分支为 `main`，未配置远程。
- 扩展 `.gitignore` 并使用 `git check-ignore` 验证环境变量、API Key/凭据、密钥、本地数据库、日志缓存、个人信息和内部资料规则。
- 对 25 个现有候选文件进行敏感信息特征扫描，未发现密钥、凭据或个人信息特征；未输出敏感值。
- `npm run lint` 和 `tsc --noEmit` 通过；`npm run build` 因无法访问 Google Fonts 下载 Geist/Geist Mono 失败，未修改页面或字体配置。
- 新增 Git 工作流文档；更新实施计划、进度和架构说明。
- 当时首次提交未创建：Git `user.name`/`user.email` 未配置，且生产构建未通过。未暂存文件、未创建远程仓库或推送。

### 构建字体修复与阶段复核

- 移除 `app/layout.tsx` 对 `next/font/google` 的导入，改用 `app/globals.css` 中的系统无衬线与等宽字体变量；保持页面结构、布局和非字体样式不变，未安装依赖。
- 在 `.gitignore` 中增加根目录与嵌套 `cache/` 忽略规则；通过 `git check-ignore` 对 15 个样例路径进行验证，新增规则及其他关键敏感文件规则均生效。
- ESLint 与 TypeScript 类型检查通过。`npm run build` 已完成源码编译，但在 Next.js 启动 TypeScript 子进程时因 `spawn EPERM` 退出；Node 子进程探针也得到 `EPERM`，说明当前执行环境限制了子进程启动。
- Git 用户名和邮箱已在此前检查中验证为已配置，当前分支为 `main`；未修改全局 Git 配置。PowerShell 扫描 27 个项目文件，未发现密钥、凭据或个人信息模式。
- 首次提交仍未创建：生产构建检查未通过。未创建或推送远程仓库；等待在允许 Node 子进程的环境重新运行构建后完成基线提交。
- 同步更新进度、实施计划、Git 工作流及架构文档；没有开始官网页面设计或开发。
