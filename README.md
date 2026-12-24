# Shaotao 的博客

使用 [Astro](https://astro.build) 构建的个人博客，部署在 GitHub Pages。

- 站点地址：https://shaotao-art.github.io
- 仓库地址：https://github.com/shaotao-art/shaotao-art.github.io

## 本地开发

需要 Node.js >= 22.23.4。

```bash
npm install
npm run dev      # 本地开发，默认 http://localhost:4321
npm run build    # 构建静态站点到 dist/
npm run preview  # 预览构建结果
```

## 写一篇新文章

在 `src/content/blog/` 目录下新建一个 `.md` 或 `.mdx` 文件，例如 `my-new-post.md`：

```md
---
title: '文章标题'
description: '一句话摘要，会显示在文章列表和搜索结果里'
pubDate: '2026-12-24'
tags: ['随笔']
---

正文从这里开始。
```

可选的 frontmatter 字段：

- `updatedDate`：更新日期
- `heroImage`：封面图，路径相对于文章文件，例如 `../../assets/cover.jpg`，图片放到 `src/assets/`
- `draft: true`：草稿，不会出现在列表里，也不会被构建

正文中的图片放在 `public/images/` 下，用 `/images/文件名.png` 引用。

## 部署

推送到 `main` 分支后，`.github/workflows/deploy.yml` 会自动安装依赖、构建并发布到 GitHub Pages。

首次部署前，需要到仓库的 **Settings → Pages → Build and deployment**，把 **Source** 设置为 **GitHub Actions**。

## 常用自定义

- 站点标题、简介、作者、GitHub 链接：`src/consts.ts`
- 站点地址、字体：`astro.config.mjs`
- 主题颜色与正文排版：`src/styles/global.css`
- 首页：`src/pages/index.astro`
- 关于页：`src/pages/about.astro`
- 页头导航：`src/components/Header.astro`
- 文章页布局：`src/layouts/BlogPost.astro`
