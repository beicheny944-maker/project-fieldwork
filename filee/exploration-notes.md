# 探索笔记

## 项目与原仓库链接

- 项目：Filee
- 原仓库：https://github.com/KnifeLemon/Filee
- 本次克隆的提交：`main` 上的 `093931388e2d526159cb57d65381b09280fe2222`（2026-12-17，Merge pull request #2356）
- 2026-12-17 搜索时，`KnifeLemon/Filee` 约 37157 个 star，描述是离线拖放转换 300 多种格式，不上传、也不需要安装 Office。作者账号类型是 User。其他叫 FileExplorer 的仓库不是这个转换器。

## 为什么选它

飙升榜的介绍是按住 Ctrl 拖一下，格式就换了。我想核对 README 是不是这样写的，以及命令行能不能在这台 Linux 上跑一次转换。

## 如何运行

README 的演示说明是按住 Ctrl（macOS 上是 Option），把文件拖到光标处弹出的格式环上。命令行示例是：

```text
filee convert photo.heic --to jpg
filee convert *.png --to webp --quality 80 -o converted
```

开发要求 .NET 10 SDK。`global.json` 把 SDK 钉在 `10.0.100`，并允许在同一功能带里向前滚动。README 写从源码运行是 `dotnet run --project src/Filee.App` 和 `dotnet test`。作者页写的是 Myeonggu Kim（KnifeLemon）。

## 阅读时看到的结构

解决方案是 `Filee.slnx`。`src/` 放应用，`tests/` 里有 `Filee.App.Tests`、`Filee.Cli.Tests`、`Filee.Core.Tests`、`Filee.Engines.Tests`、`Filee.Platform.Tests`、`Filee.Setup.Tests`。还有 `installer/`、`build/`、`docs/` 和 `skills/`。README 说未标注的格式不需要 Office；标注过的才要 Ghostscript、LibreOffice、Pandoc、calibre 或 FFmpeg。

## 我做的修改或实验

读了 README 的安装、命令行和开发三节，以及 `global.json`。没有转换任何文件。

## 遇到的问题

这台机器没有 `dotnet`。`global.json` 要的是 .NET 10，我没有安装这个 SDK，所以 `dotnet test` 和 `filee convert` 都没有跑。

## 收获

「按住 Ctrl 拖一下」写在 README 的操作说明里，不是我猜的。同一套引擎也有命令行。要在源码里验证一次转换，得先有 .NET 10。这次环境不满足，所以没有假装转换成功。
