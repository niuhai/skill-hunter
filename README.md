# 🔥 Skills 寻找大师

一个展示热门 Agent Skills 并支持一键安装的工具。

## 🚀 快速开始

### 1. 安装依赖

```bash
npm install
```

### 2. 启动后端服务

```bash
npm start
```

服务将在 http://localhost:3001 启动

### 3. 打开前端页面

直接在浏览器中打开 `index.html`，或者使用：

```bash
# 如果有 http-server
npx http-server .
```

## 📋 功能特性

- 🔥 **热门推荐** - 精选热门 Skills 排行榜
- 🔍 **搜索功能** - 按关键词搜索 GitHub 上的 Skills
- 📦 **一键安装** - 复制安装命令到剪贴板
- 🌐 **中文显示** - Skills 描述已翻译为中文

## 📖 使用方法

1. 启动后端服务后，打开 index.html
2. 在页面浏览热门 Skills
3. 点击"一键复制"复制安装命令
4. 在终端粘贴并运行即可安装

## 🔧 安装到 AI 工具

支持的安装命令格式：

```bash
# 安装到 Claude Code / Trae
npx skills add owner/skill-name

# 或手动克隆
git clone https://github.com/owner/skill-name.git ~/.claude/skills/
```

## 📁 项目结构

```
skill寻找大师/
├── server.js          # Node.js 后端 API
├── index.html         # Vue 2 前端页面
├── package.json       # 项目依赖
└── README.md          # 说明文档
```
