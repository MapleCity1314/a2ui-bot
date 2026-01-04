# a2ui-bot

一个基于谷歌 A2UI 协议的概念 AI 机器人项目，采用 Monorepo 架构，使用 Turborepo 进行构建和任务管理。

## 项目简介

a2ui-bot 是一个遵循谷歌 A2UI (Agent-to-User Interface) 协议的概念 AI 机器人。该项目旨在探索和研究动态用户界面生成技术，通过 AI 能力实现智能化的界面构建和交互体验优化。

### 核心理念

- **A2UI 协议**: 遵循谷歌提出的 A2UI 协议标准，实现 Agent 到用户界面的无缝交互
- **AI 驱动**: 利用 AI 技术动态生成和优化用户界面
- **现代架构**: 采用 Monorepo 架构，使用 Turborepo 进行高效的构建和开发流程管理

## 技术栈

- **包管理器**: pnpm (workspace)
- **构建工具**: Turborepo
- **前端应用**: Vue 3 + Vite + TailwindCSS
- **后端 API**: Hono + TypeScript
- **语言**: TypeScript

## 项目结构

```
a2ui-bot/
├── apps/
│   ├── api/          # 后端 API 服务 (Hono)
│   └── web/          # 前端 Web 应用 (Vue 3)
├── packages/         # 共享包 (未来扩展)
├── turbo.json        # Turborepo 配置
├── pnpm-workspace.yaml # pnpm 工作区配置
└── package.json      # 根 package.json
```

## 快速开始

### 前置要求

- Node.js >= 18.0.0
- pnpm >= 8.0.0

### 安装依赖

```bash
pnpm install
```

### 开发

启动所有应用的开发服务器：

```bash
pnpm dev
```

或者启动特定应用：

```bash
# 启动前端应用
pnpm --filter web dev

# 启动后端 API
pnpm --filter api dev
```

### 构建

构建所有应用：

```bash
pnpm build
```

构建特定应用：

```bash
pnpm --filter web build
pnpm --filter api build
```

### 代码检查

运行所有应用的 lint 检查：

```bash
pnpm lint
```

## 应用说明

### apps/web

前端 Web 应用，基于 Vue 3 + Vite 构建。

- **开发服务器**: http://localhost:3000
- **技术栈**: Vue 3, Vue Router, Pinia, TailwindCSS

### apps/api

后端 API 服务，基于 Hono 框架构建。

- **开发服务器**: http://localhost:8000
- **技术栈**: Hono, TypeScript

## 开发规范

- 使用 TypeScript 进行类型安全开发
- 遵循 ESLint 和 Prettier 代码规范
- 提交代码前确保通过 lint 检查

## 贡献

欢迎贡献代码！请确保：

1. 代码符合项目的编码规范
2. 提交前运行 `pnpm lint` 检查
3. 提交前运行 `pnpm build` 确保构建成功

## 许可证

MIT


