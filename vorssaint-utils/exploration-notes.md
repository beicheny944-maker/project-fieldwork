# 探索笔记

## 项目与原仓库链接

- 项目：vorssaint-utils
- 原仓库：https://github.com/vorssaint/vorssaint-utils
- 本次克隆的提交：`main` 上的 `72f0b57494a87af5ddb699ee44ff2af1a16697eb`（2026-12-15，Document compact capture labels in Dynamic Island）
- 2026-12-17 搜索时，`vorssaint/vorssaint-utils` 约 39043 个 star，描述是免费开源的 macOS 菜单栏工具包。作者账号类型是 User。同名的移植和镜像星数是个位数。

## 为什么选它

新锐榜的介绍是一个图标，顶掉一排付费小工具。我想看它是不是一个菜单栏应用，以及能不能在这台 Linux 上编译。

## 如何运行

README 的标题是 Vorssaint，第一句是一个菜单栏图标做十几个付费 Mac 应用的事，并且只安装自己用到的部分。徽章写的是 macOS 14 及以上、Apple Silicon。许可证是 GPL-3.0。网站是 vorssaint.com。构建文件是 `Package.swift` 和 `build.sh`。

## 阅读时看到的结构

`Sources/` 里有 `Vorssaint`，以及 `CoreAudioTapCompat`、`FanControlHelper`、`FinderNewFileExtension`、`HIDEventSystem`、`NowPlayingAdapter`、`RecorderGIFCodec`、`VMStatisticsCompat`。另外有 `Tests/`、`Tools/`、`Resources/` 和 `docs/`。

## 我做的修改或实验

读了 README 开头和 `Sources/` 目录。没有运行 `build.sh`，也没有跑测试。

## 遇到的问题

这台机器没有 `swift`，也不是 macOS。菜单栏、Dynamic Island 和风扇控制都依赖苹果的框架。这里编译不了。

## 收获

「一个图标顶掉一排小工具」和 README 的第一句是同一件事，而且它写明只装要用的部分。源码按功能分成多个 Swift 目标。这次只能读到这个结构。
