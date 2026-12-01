# TommyDeng.github.io

个人主页 —— 农夫、艺术家。

线上地址：<https://tommydeng.github.io/>

页面按 [Figma 设计稿](https://www.figma.com/design/bAIa44M92xtMQ1anqY5eAq/Untitled) 实现，桌面与移动两档均按设计稿校对过几何尺寸与配色。

## 技术栈

不依赖任何框架与构建工具，纯静态单页：

- `index.html` —— 页面结构，图标以内联 SVG sprite 复用
- `css/base.css` —— 各主题共用的重置、布局骨架与响应式规则
- `css/theme-*.css` —— 三套可切换的主题样式
- `assets/` —— 头像插画与 favicon
- 字体走 Google Fonts：**Lora**、**Noto Serif SC**、**Noto Sans SC**、**Space Grotesk**、**JetBrains Mono**

## 目录结构

```
.
├── index.html            # 页面本体（结构 + 图标）
├── css/
│   ├── base.css          # 共用骨架与响应式
│   ├── theme-paper.css   # 手账主题（默认）
│   ├── theme-night.css   # 夜间主题
│   └── theme-pop.css     # 活泼主题
├── assets/
│   ├── avatar-stuart.jpg # 简介区头像（600×600）
│   └── favicon.svg       # 站点图标
└── README.md
```

## 本地预览

直接双击 `index.html` 即可，或起一个静态服务器（字体与资源都用相对路径，无需配置）：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 主题

页面右上角可切换三套风格，选择存在 `localStorage`（键 `theme`），下次访问沿用；没选过时跟随系统：深色模式用「夜间」，否则用「手账」。

| 主题 | 文件 | 风格 |
| --- | --- | --- |
| 手账 `paper` | `css/theme-paper.css` | 纸张底色、Lora 大标题、编号列表式项目 |
| 夜间 `night` | `css/theme-night.css` | 深色底、荧光绿点缀、等宽标签、三列卡片 |
| 活泼 `pop` | `css/theme-pop.css` | 奶油底、黄色主色、粗描边硬阴影卡片 |

每个主题的颜色变量都在各自文件顶部的 `:root` 里。新增主题：加一个 `css/theme-<名字>.css`，再在 `index.html` 的切换按钮和两段脚本里的颜色表各加一项。

断点：`max-width: 960px`（卡片两列）、`860px`（单列）、`520px`（导航只留图标）。

## 部署

两个域名由不同服务提供，推送一次 `main` 会同时更新：

| 域名 | 提供方 | 触发方式 |
| --- | --- | --- |
| <https://tommydeng.github.io/> | GitHub Pages | push 后自动构建 |
| <https://tommydeng.org/>、<https://www.tommydeng.org/> | Cloudflare Worker `tommydeng-home` | push 后由 GitHub Actions 执行 `wrangler deploy` |

```bash
git add -A
git commit -m "update"
git push origin main
```

Actions 自动部署需要仓库配置两个 Secret（Settings → Secrets and variables → Actions）：

- `CLOUDFLARE_API_TOKEN` —— Cloudflare 后台创建的 API Token，权限需包含 *Workers Scripts: Edit*
- `CLOUDFLARE_ACCOUNT_ID` —— 账号 ID

未配置时工作流只输出告警并跳过部署，不会失败。也可以本地手动发布：

```bash
npx wrangler deploy
```

`wrangler.jsonc` 里 `assets.directory` 为 `.`，由 `.assetsignore` 排除 `.git`、`.github`、`.wrangler`、`wrangler.jsonc` 与 `README.md`。

构建状态：

```bash
gh api repos/TommyDeng/TommyDeng.github.io/pages --jq .status   # Pages
gh run list --workflow deploy.yml --limit 3                     # Cloudflare
```

## 当前项目

- **每日菜谱** —— 记录每日三餐与家庭菜谱的小工具 · 已上线，持续维护中
  <https://menu.tommydeng.org/>
- **耳语 Whisper** —— 只给亲友用的端到端加密通讯工具（Linux / Windows 桌面端）· 已发布
  <https://github.com/TommyDeng/Whisper/releases/latest>
- **诚德总账** —— 诚德围挡总账网页版（Cloudflare Workers + D1）· 已上线，内部使用
  <https://chengde.tommydeng.org/>
- **命盘** —— 八字排盘与运势推演（自建在 VPS 上）· 已上线，邀请制
  <https://bazi.tommydeng.org/>

## 联系

- Email：<reget@sohu.com>
- GitHub：<https://github.com/TommyDeng>
