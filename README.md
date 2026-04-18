# 个人网站

基于 [Astro](https://astro.build) 构建的作品集 + 博客，暗色科技感风格。

## 启动

```bash
npm install        # 只需第一次
npm run dev        # 启动开发服务器 → http://localhost:4321
npm run build      # 构建静态文件到 dist/
npm run preview    # 预览 build 产物
```

## 写作

### 添加博客文章

在 `src/content/blog/` 下新建一个 `.md` 文件，例如 `my-first-post.md`：

```md
---
title: "文章标题"
description: "一句话摘要，会显示在列表卡片上。"
pubDate: 2026-04-20
tags: ["标签1", "标签2"]
draft: false          # 设为 true 则不会公开显示
---

正文从这里开始，支持标准 Markdown 和 MDX。
```

保存后访问 `/blog` 就能看到。

### 添加项目

在 `src/content/projects/` 下新建一个 `.md` 文件：

```md
---
title: "项目名称"
description: "一句话介绍。"
tech: ["React", "TypeScript"]
repo: "https://github.com/..."
demo: "https://..."
order: 10               # 数字越大越靠前
featured: true          # 是否在首页精选里展示
---

项目详细说明，Markdown 语法。
```

## 修改个人信息

打开 `src/consts.ts`，修改 `SITE`、`SOCIAL`、`NAV` 三个常量即可。
网站标题、作者、社交链接都集中在这一个文件，不用到处改。

## 目录结构

```
src/
├── components/         UI 组件（Header, Hero, Card 等）
├── layouts/            布局（BaseLayout 通用，PostLayout 文章页）
├── content/
│   ├── blog/           博客 Markdown 文件
│   └── projects/       项目 Markdown 文件
├── pages/              页面路由
├── styles/
│   └── global.css      全局样式（CSS 变量 + 主题色 + 排版）
├── consts.ts           站点元数据
└── content.config.ts   内容集合 schema
```

## 主题色调整

全部颜色集中在 `src/styles/global.css` 顶部的 `@theme { ... }` 块：

- `--color-bg` 背景色
- `--color-accent-cyan` / `--color-accent-purple` 渐变强调色
- `--color-fg` 正文色

改这几个变量即可整站换色。

## 部署（后续再做）

Astro 默认输出静态文件到 `dist/`，可以部署到：

- **Vercel / Netlify**：直接连 Git 仓库，零配置
- **GitHub Pages**：需要在 `astro.config.mjs` 配 `site` 和 `base`
- **自有服务器**：把 `dist/` 内容丢到 Nginx 静态目录即可
