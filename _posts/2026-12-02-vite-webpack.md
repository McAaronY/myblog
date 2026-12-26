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

## 五、JS 包与静态资源解析

### 1. `package.json` 的关键字段

`package.json` 是 npm 的入口描述文件，构建工具和打包器都从这里读配置：

| 字段 | 作用 | 示例 |
| --- | --- | --- |
| `name` | 包名 | `"name": "my-app"` |
| `version` | 版本号 | `"version": "1.0.0"` |
| `type` | 模块类型 | `"type": "module"`（ESM）/ `"commonjs"` |
| `main` | CommonJS 入口 | `"main": "index.js"` |
| `module` | ESM 入口 | `"module": "index.mjs"` |
| `exports` | 导出映射 | 控制外部如何引用子路径 |
| `scripts` | 自定义命令 | `dev`、`build`、`preview` |
| `dependencies` | 生产依赖 | 运行时必需 |
| `devDependencies` | 开发依赖 | 构建、测试、检查 |
| `peerDependencies` | 对端依赖 | 框架类库声明，不自动安装 |

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "vue": "^3.4.0"
  },
  "devDependencies": {
    "vite": "^5.0.0",
    "@vitejs/plugin-vue": "^5.0.0"
  }
}
```

### 2. 依赖安装与锁文件

```bash
# 安装全部依赖
npm install

# 只装生产依赖（部署用）
npm install --omit=dev

# 添加依赖
npm install vue                    # 生产依赖
npm install --save-dev vite        # 开发依赖
npm install --global serve         # 全局工具

# 卸载
npm uninstall vue
```

锁文件保证团队装到同一版本：

| 包管理器 | 锁文件 | 说明 |
| --- | --- | --- |
| npm | `package-lock.json` | 默认生成，提交到仓库 |
| pnpm | `pnpm-lock.yaml` | 磁盘占用少，严格依赖隔离 |
| yarn | `yarn.lock` | 经典方案 |

> `node_modules` 不要提交进仓库，提交锁文件即可。`npm install` 会按锁文件装出一致的版本树，`npm ci` 则严格按锁文件安装（CI 用，速度更快）。
{: .prompt-tip }

### 3. 静态资源打包

静态资源（图片、字体、CSS、视频）按大小走不同路径：

```mermaid
flowchart LR
  A["资源文件"] --> B{"小于阈值？"}
  B -->|"是"| C["转 Base64 内联进 JS/CSS"]
  B -->|"否"| D["复制到 dist/assets，生成 hash 文件名"]
```

| 配置 | Vite | Webpack |
| --- | --- | --- |
| 内联阈值 | `build.assetsInlineLimit`（默认 4096 字节） | `asset/resource` 与 `asset/inline` 的 `maxSize` |
| 文件命名 | `[name]-[hash].[ext]` | `output.assetModuleFilename` |
| 公共资源目录 | `public/`（不打包，原样拷贝） | `CopyWebpackPlugin` |

```javascript
// Vite：把 public/ 下的 favicon.ico 原样拷贝到 dist/
// 访问路径：/favicon.ico（不带 hash）
```

```javascript
// Webpack：资源规则（asset 模块）
module.exports = {
  module: {
    rules: [
      {
        test: /\.(png|jpg|jpeg|gif|svg)$/,
        type: 'asset',                    // 自动决定内联或发文件
        parser: {
          dataUrlCondition: {
            maxSize: 8 * 1024,            // 小于 8 KB 内联
          },
        },
      },
    ],
  },
}
```

## 六、ESLint 配置

ESLint 是 JavaScript/TypeScript 的代码检查工具：检查语法错误、未使用变量、风格不一致。Vite 和 Webpack 都需要单独安装并配置。

### 1. 安装

```bash
# ESLint 9+（扁平配置 flat config）
npm install --save-dev eslint

# 初始化向导（交互式生成配置）
npx eslint --init
```

### 2. 扁平配置 `eslint.config.js`

ESLint 9 起默认用扁平配置（旧的 `.eslintrc.*` 已废弃）：

```javascript
// eslint.config.js
import js from '@eslint/js'
import globals from 'globals'

export default [
  {
    files: ['**/*.js', '**/*.ts', '**/*.vue'],
    languageOptions: {
      ecmaVersion: 2022,
      sourceType: 'module',
      globals: {
        ...globals.browser,
        ...globals.node,
      },
    },
    rules: {
      'no-unused-vars': 'warn',     // 未使用变量警告
      'no-console': 'warn',         // 禁止 console.log
      'semi': ['error', 'never'],   // 不用分号
    },
  },
  js.configs.recommended,            // ESLint 官方推荐规则集
]
```

### 3. Vue 与 React 的 ESLint 配置

#### Vue 3

```bash
npm install --save-dev eslint-plugin-vue
```

```javascript
// eslint.config.js
import pluginVue from 'eslint-plugin-vue'

export default [
  ...pluginVue.configs['flat/essential'],   // Vue 基础规则
  {
    files: ['**/*.vue'],
    rules: {
      'vue/multi-word-component-names': 'off',  // 关闭组件名多词限制
    },
  },
]
```

#### React

```bash
npm install --save-dev eslint-plugin-react eslint-plugin-react-hooks
```

```javascript
// eslint.config.js
import react from 'eslint-plugin-react'
import reactHooks from 'eslint-plugin-react-hooks'

export default [
  react.configs.flat.recommended,
  reactHooks.configs['recommended-latest'],
  {
    settings: {
      react: { version: 'detect' },   // 自动检测 React 版本
    },
  },
]
```

### 4. TypeScript 支持

```bash
npm install --save-dev typescript-eslint
```

```javascript
// eslint.config.js
import tseslint from 'typescript-eslint'

export default [
  ...tseslint.configs.recommended,      // TS 推荐规则集
  {
    files: ['**/*.ts', '**/*.tsx'],
    rules: {
      '@typescript-eslint/no-explicit-any': 'warn',  // 禁止 any
    },
  },
]
```

### 5. 运行与集成

```bash
# 检查全部文件
npx eslint .

# 自动修复可修复的问题（未用变量、引号、分号等）
npx eslint . --fix

# 只检查 src 目录
npx eslint src/
```

```json
// package.json：把 lint 集成到 npm scripts
{
  "scripts": {
    "lint": "eslint .",
    "lint:fix": "eslint . --fix"
  }
}
```

```mermaid
flowchart LR
  A["保存文件"] --> B["ESLint 检查"]
  B -->|"有问题"| C["编辑器提示 / --fix 自动修复"]
  B -->|"通过"| D["提交代码"]
```

> ESLint 只检查语法与风格，不做类型检查。TypeScript 项目仍需单独跑 `npx tsc --noEmit`。
{: .prompt-tip }

## 七、插件使用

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

### 3. 插件的执行时机

| 阶段 | Vite | Webpack |
| --- | --- | --- |
| 解析模块 | `resolveId` | `resolve` 阶段 |
| 转换内容 | `transform` | Loader 链 |
| 生成产物 | `generateBundle` | `emit` 钩子 |
| 开发服务器 | `configureServer` | `devServer` 配置 |

## 八、代码分包（Code Splitting）

分包 = 把代码拆成多个文件，按需加载，避免首屏加载全部代码。

### 1. 路由级分包（最常用）

```javascript
// Vue Router：动态 import 拆出路由页
const routes = [
  { path: '/', component: () => import('./views/Home.vue') },
  { path: '/about', component: () => import('./views/About.vue') },
]

// React Router：React.lazy + Suspense
const About = lazy(() => import('./pages/About'))
```

### 2. 手动分包

```javascript
// Vite：命名 chunk，方便缓存
build: {
  rollupOptions: {
    output: {
      manualChunks: {
        vendor: ['vue', 'vue-router'],
        utils: ['./src/utils/index.js'],
      },
    },
  },
}
```

```javascript
// Webpack：splitChunks 自动拆公共依赖
optimization: {
  splitChunks: {
    chunks: 'all',
    cacheGroups: {
      vendor: {
        test: /[\\/]node_modules[\\/]/,
        name: 'vendors',
        chunks: 'all',
      },
    },
  },
}
```

### 3. 分包策略

| 策略 | 适用 | 说明 |
| --- | --- | --- |
| 路由级 | 页面多 | 首屏只加载当前路由 |
| 依赖级 | 第三方库大 | 把 React/Vue 单独成包，浏览器可缓存 |
| 组件级 | 大组件按需 | 图表、编辑器等重组件懒加载 |

## 九、优化 JS 执行性能

### 1. Tree Shaking

删除未用到的导出代码。要求：模块必须用 ESM（`import` / `export`），不能用 `require`：

```javascript
// utils.js：只导出用到的函数
import { debounce } from './utils'   // 只打包 debounce
```

```bash
# Vite：生产构建自动开启 Tree Shaking
npm run build

# Webpack：production 模式自动开启
npx webpack --mode production
```

### 2. 压缩与代码分割

| 手段 | Vite | Webpack |
| --- | --- | --- |
| JS 压缩 | `build.minify`（默认 esbuild） | `optimization.minimizer`（默认 Terser） |
| CSS 压缩 | `css.minify` | `CssMinimizerPlugin` |
| 代码分割 | `build.rollupOptions.output.manualChunks` | `optimization.splitChunks` |

### 3. 性能检查清单

1. **首屏只加载必要代码**：路由懒加载、大组件按需引入。
2. **第三方库按需引入**：`import { debounce } from 'lodash-es'`，不要 `import _ from 'lodash'`。
3. **图片压缩**：WebP/AVIF 格式，`vite-plugin-image-optimizer` 压缩。
4. **开启缓存**：`[name]-[hash]` 文件名让浏览器长期缓存静态资源。
5. **分析打包结果**：`vite-bundle-visualizer` 或 `webpack-bundle-analyzer` 看体积分布。

## 十、多入口（Multi-Page）

多入口 = 一个项目生成多个 HTML 页面，各自有独立的 JS 入口。

### 1. Vite：多 HTML 入口

```javascript
// vite.config.js
import { resolve } from 'path'

export default {
  build: {
    rollupOptions: {
      input: {
        main: resolve(__dirname, 'index.html'),
        admin: resolve(__dirname, 'admin/index.html'),
        help: resolve(__dirname, 'help/index.html'),
      },
    },
  },
}
```

目录结构：

```text
├── index.html            # 主页入口
├── admin/index.html      # 管理后台入口
├── help/index.html       # 帮助中心入口
└── src/
    ├── main.js
    ├── admin.js
    └── help.js
```

### 2. Webpack：entry 对象

```javascript
module.exports = {
  entry: {
    main: './src/main.js',
    admin: './src/admin.js',
    help: './src/help.js',
  },
  plugins: [
    new HtmlWebpackPlugin({ template: './src/index.html', chunks: ['main'] }),
    new HtmlWebpackPlugin({ filename: 'admin.html', template: './src/admin.html', chunks: ['admin'] }),
  ],
}
```

## 十一、Vue 与 React 现代开发

### 1. Vue 3 + Vite

```bash
npm create vite@latest my-vue-app --template vue-ts
cd my-vue-app && npm install
```

核心写法（组合式 API）：

```javascript
// App.vue
<script setup>
import { ref } from 'vue'
const count = ref(0)
</script>

<template>
  <button @click="count++">点了 {{ count }} 次</button>
</template>
```

### 2. React + Vite

```bash
npm create vite@latest my-react-app --template react-ts
cd my-react-app && npm install
```

核心写法（Hooks）：

```javascript
// App.jsx
import { useState } from 'react'

export default function App() {
  const [count, setCount] = useState(0)
  return <button onClick={() => setCount(count + 1)}>点了 {count} 次</button>
}
```

### 3. 框架选型对照

| 维度 | Vue 3 | React |
| --- | --- | --- |
| 模板 | `<template>` 语法 | JSX |
| 状态 | `ref` / `reactive` | `useState` / `useReducer` |
| 副作用 | `watch` / `watchEffect` | `useEffect` |
| 生态 | Vue Router、Pinia | React Router、Redux |

## 十二、TypeScript 支持

### 1. Vite：`--template xxx-ts`

```bash
npm create vite@latest my-app --template react-ts
# 生成 tsconfig.json、src/main.ts
```

### 2. Webpack：`ts-loader` 或 `esbuild-loader`

```bash
npm install --save-dev typescript ts-loader
```

```javascript
// webpack.config.js
module.exports = {
  module: {
    rules: [
      {
        test: /\.tsx?$/,
        use: 'ts-loader',
        exclude: /node_modules/,
      },
    ],
  },
  resolve: {
    extensions: ['.ts', '.tsx', '.js'],
  },
}
```

### 3. 类型检查

```bash
# Vite：构建时不做类型检查，需单独跑
npx tsc --noEmit

# Webpack：ts-loader 可开启 transpileOnly 跳过类型检查（构建更快）
```

## 十三、开发环境与生产环境的区别

| 维度 | 开发环境（dev） | 生产环境（production） |
| --- | --- | --- |
| 启动方式 | `npm run dev` / `webpack serve` | `npm run build` 后部署静态文件 |
| 打包 | Vite 不打包，Webpack 打包到内存 | 完整打包、压缩、Tree Shaking |
| 热更新 | HMR，改代码立即刷新 | 无热更新 |
| Source Map | 保留，方便调试 | 通常关闭或单独存放 |
| 环境变量 | `.env.development` | `.env.production` |
| 错误提示 | 详细堆栈 | 压缩后报错，需 Source Map 还原 |
| 性能 | 优先开发体验 | 优先加载速度与体积 |

```bash
# Vite：通过 --mode 指定环境
npm run dev -- --mode development
npm run build -- --mode production
```

```javascript
// 代码里区分环境（Vite）
if (import.meta.env.DEV) {
  console.log('开发环境')
}
if (import.meta.env.PROD) {
  // 生产逻辑
}
```

## 十四、常见问题

| 问题 | 原因 | 处理 |
| --- | --- | --- |
| `Cannot find module 'vite'` | 依赖未安装 | `npm install` 后再运行 |
| Vite 端口被占用 | 5173 已被占用 | `npm run dev -- --port 3000` |
| Webpack `Module not found` | 路径或 loader 缺失 | 检查 `resolve` 配置与 loader 规则 |
| 构建产物体积过大 | 未做代码分割 | 路由懒加载 + `manualChunks` / `splitChunks` |
| 热更新不生效 | HMR 配置问题 | Vite 检查 `server.hmr`，Webpack 检查 `devServer.hot` |
| `npm run build` 失败但无明细 | 日志截断 | Vite 加 `--debug`，Webpack 加 `--stats verbose` |
| TypeScript 类型错误但能构建 | Vite 只转译不做类型检查 | 单独跑 `npx tsc --noEmit` |

> Vite 的开发服务器不打包，启动快但只适合开发；生产构建仍走 Rollup 打包。Webpack 开发和生产都打包，配置更灵活但启动慢。
{: .prompt-tip }