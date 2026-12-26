---
title: Vite 与 Webpack 构建工程手册
date: 2026-12-02 08:00 +0800
categories: [Build]
tags: [Vite, Webpack, 前端构建]
mermaid: true
---

# Vite 与 Webpack 构建工程手册

Vite 与 Webpack 都是前端构建工具，但工作方式完全不同：Webpack 把所有模块打包成文件再用浏览器加载，Vite 则在开发阶段直接把源文件按需提供给浏览器，生产构建时再打包。本文按「创建项目 → 开发 → 构建 → 配置」列出两者的常用命令与配置。

## 一、创建项目

### 1. Vite：`create-vite`

```bash
# 交互式创建
npm create vite@latest my-app

# 非交互式：直接指定框架与语言
npm create vite@latest my-app --template react-ts
npm create vite@latest my-app --template vue-ts
npm create vite@latest my-app --template vanilla-ts
```

### 2. Webpack：手动脚手架

Webpack 官方不提供一键脚手架，项目结构要自己搭：

```bash
mkdir my-app && cd my-app
npm init -y
npm install --save-dev webpack webpack-cli
```

然后建 `webpack.config.js`、`src/index.js`、`src/index.html` 三个文件即可。

### 3. 对照表

| 步骤 | Vite | Webpack |
| --- | --- | --- |
| 脚手架 | `npm create vite@latest` | 无官方脚手架，手写配置 |
| 依赖安装 | `npm install` | `npm install --save-dev webpack webpack-cli` |
| 配置文件 | `vite.config.js` | `webpack.config.js` |
| 入口文件 | `index.html`（根目录） | `src/index.js` |
| 开发服务器 | `npm run dev` | `npx webpack serve` |

## 二、开发服务器

### 1. Vite

```bash
# 启动开发服务器（默认 http://localhost:5173）
npm run dev

# 指定端口
npm run dev -- --port 3000

# 监听局域网
npm run dev -- --host
```

### 2. Webpack

```bash
# 一次性构建（开发模式）
npx webpack --mode development

# 监听文件变化自动重新构建
npx webpack --watch --mode development

# 启动开发服务器（需安装 webpack-dev-server）
npm install --save-dev webpack-dev-server
npx webpack serve --mode development
```

```mermaid
flowchart LR
  V["Vite dev"] -->|浏览器请求模块| S1["原生 ESM 按需提供"]
  W["Webpack dev"] -->|先打包| S2["内存中生成 bundle"]
  S1 --> B["浏览器直接执行"]
  S2 --> B
```

## 三、构建打包

### 1. Vite

```bash
# 生产构建（输出到 dist/）
npm run build

# 预览生产构建（本地起静态服务）
npm run preview

# 查看构建产物大小分析
npm run build -- --report
```

### 2. Webpack

```bash
# 生产构建（输出到 dist/）
npx webpack --mode production

# 分析打包结果（需安装 webpack-bundle-analyzer）
npx webpack --mode production --json > stats.json
```

## 四、配置文件

### 1. Vite：`vite.config.js`

```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    port: 5173,
    host: true,
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
      },
    },
  },
  build: {
    outDir: 'dist',
    sourcemap: true,
    chunkSizeWarningLimit: 1000,
  },
})
```

### 2. Webpack：`webpack.config.js`

```javascript
const path = require('path')
const HtmlWebpackPlugin = require('html-webpack-plugin')

module.exports = {
  mode: 'production',
  entry: './src/index.js',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].[contenthash].js',
    clean: true,
  },
  module: {
    rules: [
      {
        test: /\.css$/,
        use: ['style-loader', 'css-loader'],
      },
      {
        test: /\.js$/,
        exclude: /node_modules/,
        use: 'babel-loader',
      },
    ],
  },
  plugins: [
    new HtmlWebpackPlugin({ template: './src/index.html' }),
  ],
  devServer: {
    port: 3000,
    hot: true,
  },
}
```

## 五、常用插件与 Loader

### 1. Vite 插件

```javascript
// vite.config.js
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
})
```

Vite 插件基于 Rollup，核心插件只有几个：

| 插件 | 作用 |
| --- | --- |
| `@vitejs/plugin-react` | React + JSX 支持 |
| `@vitejs/plugin-vue` | Vue 单文件组件 |
| `vite-plugin-pwa` | 生成 Service Worker，离线缓存 |
| `unplugin-auto-import` | 自动导入 API，减少手动 import |

### 2. Webpack Loader 与插件

Loader 负责把非 JS 文件转成模块，插件负责构建流程整体：

| Loader | 处理文件 |
| --- | --- |
| `css-loader` | 把 CSS 变成 JS 模块 |
| `style-loader` | 把 CSS 注入 `<style>` 标签 |
| `babel-loader` | 转译 ES6+ 语法 |
| `file-loader` | 处理图片、字体等资源 |

| 插件 | 作用 |
| --- | --- |
| `HtmlWebpackPlugin` | 生成 HTML 入口 |
| `MiniCssExtractPlugin` | 把 CSS 抽成独立文件 |
| `CopyWebpackPlugin` | 拷贝静态资源 |
| `DefinePlugin` | 注入全局常量 |

## 六、环境变量与代理

### 1. Vite

```bash
# .env
VITE_API_BASE_URL=http://localhost:8080
```

```javascript
// 代码里读取（必须以 VITE_ 开头）
const apiBase = import.meta.env.VITE_API_BASE_URL
```

### 2. Webpack

```javascript
// webpack.config.js
const webpack = require('webpack')

module.exports = {
  plugins: [
    new webpack.DefinePlugin({
      'process.env.API_BASE_URL': JSON.stringify('http://localhost:8080'),
    }),
  ],
}
```

## 七、常见问题

| 问题 | 原因 | 处理 |
| --- | --- | --- |
| `Cannot find module 'vite'` | 依赖未安装 | `npm install` 后再运行 |
| Vite 端口被占用 | 5173 已被占用 | `npm run dev -- --port 3000` |
| Webpack `Module not found` | 路径或 loader 缺失 | 检查 `resolve` 配置与 loader 规则 |
| 构建产物体积过大 | 未做代码分割 | Vite 用 `build.rollupOptions`，Webpack 用动态 `import()` |
| 热更新不生效 | HMR 配置问题 | Vite 检查 `server.hmr`，Webpack 检查 `devServer.hot` |
| `npm run build` 失败但无明细 | 日志截断 | Vite 加 `--debug`，Webpack 加 `--stats verbose` |

> Vite 的开发服务器不打包，启动快但只适合开发；生产构建仍走 Rollup 打包。Webpack 开发和生产都打包，配置更灵活但启动慢。
{: .prompt-tip }