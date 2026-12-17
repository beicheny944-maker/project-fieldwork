# 探索笔记

## 项目与原仓库链接

- 项目：VoiceStudio
- 原仓库：https://github.com/debpalash/VoiceStudio
- 本次克隆的提交：`main` 上的 `a9855fc026b9344b87f33d2ed39dc3a520329451`（2026-12-13，Merge pull request #4826）
- 根目录 `package.json` 的名字是 `omnivoice-studio-monorepo`，版本 0.6.1
- 2026-12-17 搜索时，`debpalash/VoiceStudio` 约 129238 个 star，描述是开源、完全本地的配音和语音工作室：克隆、设计、视频配音、听写、转写和有声书，646 种语言。作者账号类型是 User。中文镜像和其他同名仓库星数低很多。

## 为什么选它

飙升榜把它放在配音工具，介绍是配音不用出门上传。我想看它是不是真把工作室放在本机，以及这台机器能不能做一次最小运行。

## 如何运行

README 的标题是 “AI voice studio. On your device.”，获取方式是网站下载或 GitHub Releases。仓库开发脚本用 bun 和 uv：`package.json` 里有 `dev`、`dev:api`、`test:frontend`。根目录 `Makefile` 写明自己只是维护者的发布快捷方式，产品开发直接用 bun 和 uv。`.python-version` 写的是 3.11。

## 阅读时看到的结构

顶层有 `backend/`、`cli/`、`electron/`（从脚本路径看出）、`tests/`、`config/`、`docs/`、`pyproject.toml`、`package.json` 和 `Makefile`。`tests/` 里既有 Python 也有 `tests/frontend`。脚本目录里有演示和模型相关的构建脚本。

## 我做的修改或实验

克隆之后读了 README 开头、`package.json` 的脚本和 `Makefile`。没有下载模型，没有启动桌面或 API，没有跑前端测试。这台机器没有 bun，也没有 uv 直到后来为另一个项目用 pip 装了一份；我没有用它来启动 VoiceStudio。

## 遇到的问题

本地配音依赖模型和桌面运行时。只克隆源码看不到一次合成结果。`.python-version` 要 3.11，这台机器的 `python3` 是 3.12.3，我没有为了这个项目再装一个 3.11。

## 收获

仓库把自己定义成跑在自己设备上的语音工作室，而不是一个上传接口。真正合成要下载发布包或按 bun 脚本把后端拉起来。这次只确认了源码布局和版本号，没有做出声音。
