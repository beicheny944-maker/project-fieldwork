# 探索笔记

## 项目与原仓库链接

- 项目：filmcraft
- 原仓库：https://github.com/storytold/filmcraft
- 本次克隆的提交：`main` 上的 `a676024525421beda7794b15645054c7bf0c62fc`（2026-12-17，Merge pull request #5584）
- `Cargo.toml` 里的工作区版本是 0.21.1
- 2026-12-17 搜索时，`storytold/filmcraft` 约 20021 个 star，描述是用纯 Rust 从零写的开源非线性视频编辑器。所有者是 Organization，README 写 By the ArtCraft team。

## 为什么选它

新锐榜把它放在视频剪辑，介绍是剪辑器也从零写了一遍。它和 pdfcraft 在同一个组织下，都写着 from scratch。

## 如何运行

README 说它是专业的非线性编辑，包含调色和声音，原生跑在 macOS、Windows 和 Linux，也能通过 WebAssembly 进浏览器。状态徽章写着还年轻、变得很快。网站和 pdfcraft 一样挂在 getartcraft.com。工作区要求 Rust 1.95、edition 2024。

## 阅读时看到的结构

`crates/` 目录一次列出来的名字里有 `edit`、`engine`、`media`、`codecs`、`color`、`audio-dsp`、`time`、`frame`、`render`、`export`、`project`、`ui-egui`、`matroska`、`isobmff`。顶层还有 `apps/`、`docs/`、`assets/`。依赖同样指向 `storytold/craft-libs` 的一个固定提交，和 pdfcraft 用的提交不同。

## 我做的修改或实验

读了 README 开头和 `Cargo.toml`。没有编译，没有打开时间线。

## 遇到的问题

rustc 1.83.0 低于工作区要求的 1.95。我没有升级工具链，也没有拉 craft-libs。

## 收获

剪辑器的源码按媒体、编解码、时间和界面拆开，和 PDF 那个仓库共用 ArtCraft 的组织，但 Rust 依赖的 craft-libs 提交并不相同。这次两个都停在读工作区，没有构建。
