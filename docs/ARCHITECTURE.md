# 技术架构与目录规划

## 技术边界

- 官网前端：Next.js App Router、TypeScript、Tailwind CSS。当前源码位于项目根目录 `app/`。
- 未来数字化管理平台：FastAPI API 服务与 PostgreSQL 数据库，和公开官网内容/静态资源保持清晰边界。具体部署形态、认证方式和数据同步方式待需求阶段确定。
- 当前本地 Git 仓库位于 `main`，已建立首次基线提交；没有配置远程仓库。后续流程见 `docs/GIT_WORKFLOW.md`。

## 当前目录概况

```text
daozhiwei-website/
├── .next/               # Next.js 生成产物，不提交
├── app/                 # Next.js 页面、全局样式和布局
├── .git/                # 本地 Git 元数据（main 基线已提交；不要手工修改）
├── docs/                # 项目管理与技术文档
├── node_modules/        # 本地安装依赖，不提交
├── public/              # Next.js 模板附带的默认 SVG 静态资源
├── .gitignore
├── AGENTS.md
├── eslint.config.mjs
├── next-env.d.ts
├── next.config.ts
├── package.json
├── package-lock.json
├── README.md
└── tsconfig.json
```

当前 `public/` 中保留 Next.js 初始模板自带的 SVG 文件，尚未加入企业素材。当前字体使用系统字体栈，不依赖构建时在线下载 Google Fonts。

> 页面代码保持现状，本轮不进行搬迁。

## 建议的官网结构

```text
app/
├── layout.tsx
├── page.tsx                     # 首页
├── about/page.tsx                # 企业介绍（资料确认后）
├── products/page.tsx             # 产品列表（产品信息确认后）
├── products/[slug]/page.tsx      # 产品详情
├── processing/page.tsx           # 食品加工
├── livestream/page.tsx           # 电商与直播
├── training/page.tsx             # 农业培训
├── rural-revitalization/page.tsx  # 乡村振兴案例
└── contact/page.tsx              # 联系方式

components/
├── layout/                        # Header、Footer、导航
├── sections/                      # 页面业务区块
├── ui/                            # 按钮、链接等通用 UI
└── forms/                         # 联系及咨询表单

content/                           # 已核实、可公开的结构化内容
lib/                               # SEO、格式化、数据访问等共享逻辑
types/                             # 共享 TypeScript 类型
public/
├── images/{brand,products,company,people,events}/
├── videos/
└── documents/                     # 仅放可公开且获授权的资料
docs/                              # 项目管理和技术文档
```

上述页面是规划候选项，最终导航与路由需基于需求阶段确认，不代表企业已开展相关具体项目或服务。

## 后台平台候选结构

```text
backend/
├── app/
│   ├── api/                       # 版本化 API 路由
│   ├── core/                      # 配置、认证与权限
│   ├── db/                        # PostgreSQL 会话与迁移
│   ├── models/                    # 持久化模型
│   ├── schemas/                   # 请求/响应验证模型
│   └── services/                  # 业务逻辑
└── tests/
```

后台模块、数据模型、角色权限、审计、备份和与官网的数据接口须先完成需求确认，再分阶段实现。不得把密钥或内部数据放入 `public/`。

## 目录管理原则

- 先保持现有 Next.js 根目录结构；按阶段逐步增加目录，避免为规划而预建空目录。
- 页面路由放在 `app/`；可复用组件、业务内容、共享逻辑和类型分别放在明确目录。
- 公开静态素材放在 `public/`，内部资料不得放入其中。
- 只有获得授权且需求明确后，才加入后台目录或拆分独立前端应用。
