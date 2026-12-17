# 探索笔记

## 项目与原仓库链接

- 项目：deepseek-harness
- 原仓库：https://github.com/deepseek-ai/deepseek-harness
- 本次克隆的提交：`main` 上的 `d87fa15ef2c744cab21b4684eb7bd3d882c36a39`（2026-12-16，Merge pull request #10654）
- 根目录 `package.json` 的名字是 `@deepseek-ai/dsh-root`，版本 `0.3.0-rc.3`
- 2026-12-17 搜索时，`deepseek-ai/deepseek-harness` 约 296397 个 star，描述是 “DeepSeek Harness: Everything is a Plugin.” 所有者是 Organization。

## 为什么选它

飙升榜把它放在底座框架，并标成大厂官方，介绍是什么都是插件，包括界面。我想看 README 是不是用同一句话定义自己，以及源码是不是按插件拆开。

## 如何运行

README 写从 npm 启动：

```sh
npx @deepseek-ai/dsh web
```

默认把 Web 界面开在 `http://127.0.0.1:3080`。从源码则是 `pnpm install`、`pnpm run build`、`pnpm dsh web`。它标明自己还在开发者预览，会有不兼容改动，并要求先读 `SAFETY.md`。

## 阅读时看到的结构

`apps/` 里有 `cli`、`desktop`、`desktop-host`、`desktop-publisher`、`plugin-market-generator`、`web`。`packages/` 里是按职责切开的包，我看到的包括 `core`、`llm`、`mcp`、`sandbox`、`host`、`client`。根上有 `pnpm-workspace.yaml`、`Makefile` 和 `docs/`。README 的引用标题就是 “DeepSeek Harness: Everything is a Plugin”，并指向 Cordis。

## 我做的修改或实验

读了 README 和这两层目录。没有执行 `pnpm install`，没有执行 `npx @deepseek-ai/dsh web`，也没有打开 3080 端口。

## 遇到的问题

这是一个 pnpm 工作区，锁文件和包很多。浅克隆里没有 `node_modules`。把整份预览构建起来再开界面，超出了这次想确认的范围，所以停在源码布局。

## 收获

官方 README 用 “everything is a plugin” 定义这个底座，源码也分成 `apps/` 里的界面和 `packages/` 里的能力块。我核对了这句话和目录，没有把界面跑起来。
