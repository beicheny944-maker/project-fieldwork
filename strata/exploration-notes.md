# 探索笔记

## 项目与原仓库链接

- 项目：Strata
- 原仓库：https://github.com/Niko1221/Strata
- 本次克隆的提交：`main` 上的 `4f07a6b1821ddb9f367ed113d68341d7761b1ceb`（2026-12-16）
- 2026-12-17 按 `repo:Niko1221/Strata` 查到约 65150 个 star，描述是在普通电脑上跑大模型，Windows、Linux、Mac 一键安装。作者账号类型是 User。

## 为什么选它

新锐榜把它放在本地模型，介绍是自家电脑装大模型，一键就行。我想看「一键」在 README 里具体是哪一条命令，以及仓库里引擎和应用是不是分开的。

## 如何运行

README 的桌面路径是下载安装包，选一个模型，第一次启动再下载对应显卡的引擎。终端路径是先执行它给的安装脚本，再运行：

```sh
strata launch
```

Linux 和 Mac 的安装脚本从 GitHub Releases 的 `install.sh` 下载。README 写的当前安装包文件名是 `Strata-0.2.33-linux-x86_64.AppImage` 这一组。`strata connect` 用来看怎么接到 Claude Code、Codex 等工具。

我没有下载安装包，也没有下载模型。

## 阅读时看到的结构

顶层是 `app/`、`engine/`、`terminal/`、`docs/`、`tools/`、`setup.sh`、`START-HERE.bat`。`engine/` 有 `CMakeLists.txt`、`src/`、`include/`、`tests/`，以及 `metal/`、`sycl/`。`docs/` 按硬件分开，我看到 `AMD_HIP.md`、`DOCKER.md`、`HOW_IT_WORKS.md`、`DGX_SPARK_LINUX.md`。

## 我做的修改或实验

读了 README 的安装和硬件表，并列了 `engine/` 和 `docs/`。没有运行 `setup.sh`，没有编译 CMake 工程，没有执行 `strata launch`。

## 遇到的问题

一键安装会下载引擎和模型。这台环境没有为它准备显卡驱动，我也不打算为了看一眼界面拉下一个大模型。`engine/tests` 在没配置好的 CMake 工程上我没有开始编。

## 收获

「一键」在文档里是安装包或 `install.sh` 加 `strata launch`，模型在第一次使用时再下。源码把桌面、终端和 C++ 引擎拆开。这次确认了这个分法，没有把模型跑起来。
