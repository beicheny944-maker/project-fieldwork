# 探索笔记

## 项目与原仓库链接

- 项目：magpie
- 原仓库：https://github.com/yetone/magpie
- 本次克隆的提交：`main` 上的 `1761287116d874353088dd8be01410218b099fd8`（2026-12-17）
- 2026-12-17 搜索时，`yetone/magpie` 约 49742 个 star，描述是把已经付费的 Claude、ChatGPT、Copilot、GLM、Kimi 等计划放进一个池子，任何代理都能用，一个用完就换下一个。作者账号类型是 User。主页是 https://usemagpie.ai 。同名的窗口放大器 `Blinue/Magpie` 是另一个项目。

## 为什么选它

飙升榜的介绍是在菜单栏里换模型，各家都能用。我想核对 README 是不是真有菜单栏，以及这台机器能不能编译它。

## 如何运行

README 写它可以作为 macOS、Windows、Linux 上的菜单栏应用、窗口、TUI、网页和命令行。安装可以是：

```sh
curl -fsSL https://usemagpie.ai/install.sh | sh
```

或 `go install github.com/yetone/magpie@latest`。本地网关写在 `127.0.0.1:3425`，同时说 OpenAI、Anthropic 和 Gemini 这几种接口。给某个代理指定模型的例子是 `magpie claude deepseek/deepseek-v4-pro`。

`go.mod` 第一行要求 `go 1.26.8`。

## 阅读时看到的结构

顶层是 `main.go`、`main_test.go`、`lean_test.go`、`internal/`、`plugins/`、`native/`、`docs/`、`site/` 和 `Makefile`。`Makefile` 里有 `build`、`cli`、`test`、`test-ui`。README 有一张菜单栏面板的图，说明是 “The menu bar panel”。

## 我做的修改或实验

没有安装发布包，也没有加任何供应商密钥。试着用本机的 Go 跑测试，并禁止它自己下载新工具链：

```bash
GOTOOLCHAIN=local go test -count=1 -timeout 20s -run TestDoesNotExist .
```

输出：`go: go.mod requires go >= 1.26.8 (running go 1.22.2; GOTOOLCHAIN=local)`，退出码 1。

## 遇到的问题

这台机器的 Go 是 1.22.2。模块要求 1.26.8。我没有放行工具链下载，所以测试一个都没编译。菜单栏界面在这台没有图形会话的 Linux 上也跑不起来。

## 收获

「菜单栏里换模型」写在 README 的运行方式和配图说明里，网关把各家接口收成一个本机地址。源码是 Go。这次卡在语言版本，没有看到二进制。
