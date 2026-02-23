# Jim Deng's Personal Blog

基于 [Hugo](https://gohugo.io/) 和 [Blowfish](https://blowfish.page/) 主题构建的个人博客网站。

🌐 **在线访问**: [https://jimdeng.com](https://jimdeng.com)

## 📋 项目特性

- ✨ 现代化响应式设计
- 🌍 多语言支持（中文/英文）
- 🎨 使用 Blowfish 主题
- 🔍 SEO 优化（sitemap、robots.txt）
- 📊 集成 Google Analytics
- 🏷️ 支持标签、分类、作者、系列等分类法
- 📱 完美适配移动端
- 🚀 静态站点，加载速度快

## 🛠️ 技术栈

- **静态站点生成器**: [Hugo](https://gohugo.io/) (Extended Version)
- **主题**: [Blowfish](https://github.com/nunocoracao/blowfish)
- **部署**: 静态托管服务

## 📦 快速开始

### 前置要求

- Hugo Extended >= 0.146.0
- Git

### 安装 Hugo

**macOS**:
```bash
brew install hugo
```

**Windows** (使用 Chocolatey):
```bash
choco install hugo-extended
```

**Linux**:
```bash
snap install hugo --channel=extended
```

### 克隆项目

```bash
# 克隆仓库
git clone https://github.com/yourusername/blog.git
cd blog

# 初始化主题子模块
git submodule update --init --recursive
```

### 本地开发

**开发模式**（草稿可见，实时热更新）:
```bash
./start.sh
# 或
hugo serve --disableFastRender
```

**生产模式预览**:
```bash
./start_pro.sh
# 或
hugo serve --disableFastRender -e production
```

服务器启动后，在浏览器访问 `http://localhost:1313`

## 📝 创建新文章

```bash
# 创建英文文章
hugo new content/posts/my-new-post.en.md

# 创建中文文章
hugo new content/posts/my-new-post.zh-cn.md
```

文章 Front Matter 示例：

```yaml
---
title: "我的新文章"
date: 2024-02-23
draft: false
tags: ["技术", "Hugo"]
categories: ["教程"]
author: "Jim Deng"
---

在这里写你的内容...
```

## 🏗️ 项目结构

```
blog/
├── archetypes/        # 内容模板
├── assets/           # 静态资源（图片等）
│   └── img/         # 图片资源
├── config/           # 配置文件目录
│   └── _default/    # 默认配置
│       ├── hugo.toml      # 站点主配置
│       ├── languages.*.toml  # 多语言配置
│       ├── markup.toml    # Markdown 配置
│       ├── menus.*.toml   # 菜单配置
│       └── params.toml    # 主题参数配置
├── content/          # 网站内容
│   └── posts/       # 博客文章
├── data/            # 数据文件
├── i18n/            # 国际化翻译文件
├── layouts/         # 自定义布局模板
├── public/          # 构建输出目录（不提交到 Git）
├── static/          # 静态文件（直接复制到输出）
├── themes/          # 主题目录
│   └── blowfish/   # Blowfish 主题（submodule）
├── .gitmodules      # Git 子模块配置
├── start.sh         # 开发模式启动脚本
└── start_pro.sh     # 生产模式启动脚本
```

## 🚀 构建与部署

### 构建静态网站

```bash
# 开发构建（包含草稿）
hugo -D

# 生产构建
hugo --environment production
```

构建完成后，静态文件会输出到 `public/` 目录。

### 部署

将 `public/` 目录的内容部署到任何静态托管服务：

- **Netlify**: 连接 Git 仓库自动部署
- **Vercel**: 类似 Netlify
- **GitHub Pages**: 使用 GitHub Actions
- **Cloudflare Pages**: 支持自动构建
- **传统服务器**: 直接上传 `public/` 内容到 Web 目录

### GitHub Actions 部署示例

在 `.github/workflows/deploy.yml` 中：

```yaml
name: Deploy Hugo site
on:
  push:
    branches: [ main ]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          submodules: true
      - name: Setup Hugo
        uses: peaceiris/actions-hugo@v2
        with:
          hugo-version: 'latest'
          extended: true
      - name: Build
        run: hugo --minify
      - name: Deploy
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./public
```

## ⚙️ 配置说明

### 主要配置文件

- `config/_default/hugo.toml`: 站点基本信息、主题、语言等
- `config/_default/params.toml`: 主题外观、功能开关等
- `config/_default/languages.*.toml`: 各语言特定配置
- `config/_default/menus.*.toml`: 导航菜单配置

### 关键配置项

```toml
# config/_default/hugo.toml
baseURL = "https://jimdeng.com"          # 网站 URL
defaultContentLanguage = "zh-cn"          # 默认语言
theme = "blowfish"                        # 主题名称
googleAnalytics = "G-PEDMYR1V0K"          # Google Analytics ID
summaryLength = 60                        # 摘要长度
hasCJKLanguage = true                     # 中日韩语言支持
```

## 🎨 自定义

### 修改作者信息

编辑 `config/_default/languages.*.toml` 中的 `[params.author]` 部分。

### 修改外观

编辑 `config/_default/params.toml`，参考 [Blowfish 文档](https://blowfish.page/docs/)。

### 添加自定义 CSS/JS

在 `assets/css/` 或 `assets/js/` 目录下添加自定义文件。

## 📚 更多资源

- **Hugo 官方文档**: https://gohugo.io/documentation/
- **Blowfish 主题文档**: https://blowfish.page/docs/
- **Hugo 中文文档**: https://www.gohugo.org/

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

本项目内容采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 协议。

## 👤 作者

**Jim Deng**
- Website: [jimdeng.com](https://jimdeng.com)
- Email: dev@jimdeng.com
- GitHub: [@jimdengdev](https://github.com/jimdengdev)

---

⭐ 如果这个项目对你有帮助，欢迎 Star！
