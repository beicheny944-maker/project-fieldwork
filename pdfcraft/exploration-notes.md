# 探索笔记

## 项目与原仓库链接

- 项目：pdfcraft
- 原仓库：https://github.com/storytold/pdfcraft
- 本次克隆的提交：`main` 上的 `9744bd9cede1912687605f296463d94954346440`（2026-12-17，Print: keep Windows driver settings with the job）
- `Cargo.toml` 里的工作区版本是 0.23.1
- 2026-12-17 搜索时，`storytold/pdfcraft` 约 23712 个 star，描述是用纯 Rust 从零写的开源 PDF 阅读器和编辑器。所有者是 Organization。另一个 `PDFCraftTool/pdfcraft` 是浏览器里的工具箱，作者账号类型是 User，和榜单上的「开源团队」以及同榜的 filmcraft 对不上。filmcraft 也在 `storytold` 下。

## 为什么选它

新锐榜把它放在 PDF 编辑，并标成开源团队，介绍是看 PDF 不必再交订阅费。同一组织的 filmcraft 介绍是剪辑器也从零写了一遍，所以这两个仓库是一套。

## 如何运行

README 称它是 PDF 工作台，能读、整理、合并、拆分和保护 PDF，平台包括 macOS、Windows、Linux、FreeBSD 和网页。徽章写着不需要账号、没有遥测。网站是 getartcraft.com/apps/pdfcraft。工作区成员包括 `apps/pdfcraft` 和 `apps/pdfcraft-cli`。`rust-version` 是 1.95，edition 是 2024。

## 阅读时看到的结构

`crates/` 按 PDF 的活拆开，我看到的包括 `cos`、`content`、`edit`、`render`、`fonts`、`forms`、`annot`、`sign`、`crypt`、`organize`、`a11y`、`ocr`。另有 `apps/`、`docs/`、`assets/`。依赖里有指向 `storytold/craft-libs` 某个提交的 git 依赖。

## 我做的修改或实验

读了 README 开头和 `Cargo.toml` 的工作区头。没有运行应用，也没有编译。

## 遇到的问题

这台机器的 rustc 是 1.83.0（2024-11-26）。工作区要求 Rust 1.95 和 edition 2024。用当前编译器起 `cargo test` 对不上，我没有另装工具链。

## 收获

它是 ArtCraft 团队用 Rust 写的本地 PDF 工作台，和浏览器里那个同名工具箱不是一个仓库。命令行应用和库都在工作区里。这次因为 Rust 版本不够，没有打开一份 PDF。
