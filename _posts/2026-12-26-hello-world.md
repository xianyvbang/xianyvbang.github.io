---
layout: post
title: "博客开张：使用 Jekyll + Chirpy 搭建 GitHub Pages"
date: 2026-12-26 10:00:00 +0800
categories: [随笔]
tags: [Jekyll, GitHub Pages, Chirpy]
---

欢迎来到我的博客！这是第一篇文章。

本站基于 **Jekyll** 搭建，使用 [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) 主题，托管在 GitHub Pages 上，通过 GitHub Actions 自动构建发布。

## 如何写新文章

在 `_posts` 目录下新建文件，文件名格式为 `YYYY-MM-DD-文章标题.md`，例如：

```text
_posts/2026-12-27-my-second-post.md
```

文章开头写上 front matter：

```yaml
---
title: "文章标题"
date: 2026-12-27 10:00:00 +0800
categories: [分类]
tags: [标签]
---
```

正文用 Markdown 书写即可，提交并推送到 `main` 分支后，GitHub Actions 会自动重新构建并发布。
