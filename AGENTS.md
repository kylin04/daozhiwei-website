<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

# 道滋味项目长期开发规范

## 项目范围

本项目建设道滋味企业官方网站，并为后续数字化管理平台预留清晰边界。项目资料必须来自企业确认的信息；未知内容统一标记为“待补充”。项目管理文档默认使用中文。

## 技术与代码规范

- 官网前端采用 Next.js、TypeScript 和 Tailwind CSS；后续管理平台 API 采用 FastAPI，数据存储采用 PostgreSQL。
- 按页面、业务模块和通用 UI 组件拆分代码，避免超大组件和重复实现。组件文件使用 PascalCase，变量、函数和目录使用 lowerCamelCase 或 kebab-case；路由使用小写语义名称。
- 新增依赖前先确认现有依赖不能满足需求，并优先选择稳定、兼容、维护活跃的方案；不得为初始化或文档工作安装依赖。
- 开始 Next.js 代码工作前，先阅读当前安装版本在 `node_modules/next/dist/docs/` 中与任务相关的文档，遵循当前版本 API 和迁移提示。
- 页面与交互需覆盖手机、平板和桌面尺寸；代码修改后按改动范围运行 lint、TypeScript 检查和构建验证，并记录结果。

## 设计规范

- 视觉方向围绕现代农业和高端食品品牌，重视品牌辨识度、信息层次、字体、留白和真实摄影。
- 避免模板化农业站点、过度渐变、无意义的卡片堆叠和缺少内容依据的装饰。
- 正式页面设计与开发前，先结合已确认的品牌资料形成视觉规范并完成阶段验收；本规范不代表已批准具体视觉方案。
- 未取得授权不得使用第三方图片、字体、视频或其他素材。

## 内容与素材

- 不得编造企业介绍、产品参数、价格、产地、荣誉资质、人物经历、经营数据或客户评价。
- 未获得或未确认的信息标为“待补充”，并在 `docs/ASSETS_CHECKLIST.md` 或需求文档中登记。
- 优先采用企业提供且授权范围清晰的照片、视频、商标和文案；保留素材来源、授权方、授权范围及有效期记录。

## 安全与操作边界

- 不在代码、日志、提交或文档中写入 API Key、密码、数据库连接串、令牌、个人隐私或其他秘密信息。
- 不擅自删除已有文件、修改 Windows 系统配置、影响其他项目或 AI 工具配置。
- 未获明确许可不得购买服务、部署网站、推送远程仓库或向第三方发送项目内容。
- 本地密钥放在被忽略的环境变量文件或安全凭据存储中；提交前检查变更和敏感文件状态。

## 阶段与记录

- 每个阶段按 `docs/PROJECT_PLAN.md` 的验收门槛独立完成，不跨阶段提前开发。
- 每次完成任务后更新 `docs/PROGRESS.md` 和 `docs/CHANGELOG.md`。
- 发现问题先复现并定位原因，再修复；记录未解决的问题、验证方式和风险。
- 文档中的未确认事项须明确标为待确认，不把建议写成已决策事实。
