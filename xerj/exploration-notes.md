# 探索笔记

## 项目与原仓库链接

- 项目：xerj
- 原仓库：https://github.com/xerj-org/xerj
- 本次克隆的提交：`main` 上的 `4206aa77642eb823dd0dcada40050191ffd403b6`（2026-12-13）
- 2026-12-17 按仓库名搜索时，`xerj-org/xerj` 约 27540 个 star，描述是给机器人和代理用的搜索引擎和 MCP 服务：一个 Rust 二进制索引代码、文档、日志和 PDF，做全文、向量和混合搜索。GitHub 把所有者 `xerj-org` 标成 User，不是 Organization。

## 为什么选它

新锐榜把它放在本地搜索，介绍是给智能体一台摆在自己机器上的搜索。描述和这个介绍对得上。

## 如何运行

README 的用法是先在本机启动服务，再索引一个目录：

```text
xerj --insecure --data-dir ~/xerj-data &
xerj init
xerj autoindex ~/my-project
xerj search "how do we rotate the WAL segment"
```

也写了 `nix run github:xerj-org/xerj -- --version`。引擎在 `engine/`，是一个 Cargo 工作区，edition 2021。

## 阅读时看到的结构

顶层有 `engine/`、`docs/`、`demo/`、`benchmarks/`、`deploy/`、`content/` 和多语言 README。`engine/crates/` 里我看到 `xerj-fts`、`xerj-vector`、`xerj-mcp`、`xerj-server`、`xerj-query`、`xerj-autoindex`、`xerj-common` 等。`xerj-common` 的说明是共享类型、配置和错误。

## 我做的修改或实验

读了 README 的启动示例和 `engine/` 的 crate 列表。没有编译，没有执行 `xerj search`，也没有索引任何目录。

## 遇到的问题

这台机器的 rustc 是 1.83.0。工作区依赖很多，我没有开始 `cargo test`。没有现成的 `xerj` 二进制，所以搜索命令跑不了。

## 收获

它把给代理用的搜索收成一个本机进程：先索引目录，再按句子检索，并带 MCP。代码按全文、向量、查询和 MCP 拆成 crate。这次只读到这个结构，没有索引出一条结果。
