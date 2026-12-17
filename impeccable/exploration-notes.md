# 探索笔记

## 项目与原仓库链接

- 项目：impeccable
- 原仓库：https://github.com/pbakaus/impeccable
- 本次克隆的提交：`main` 上的 `476a2f7f355f3787f9239d553344305d546c070d`（2026-12-16，Merge pull request #2240）
- `package.json` 里的版本是 4.13.16
- 2026-12-17 按仓库名搜索时，`pbakaus/impeccable` 约 127505 个 star，描述是给编程代理用的设计词汇，在东西发出去之前抓住 AI 的俗气。作者账号类型是 User。同名的电路和精简技能包星数少很多，对不上这个介绍。

## 为什么选它

飙升榜把它放在界面设计，介绍是教 AI 什么叫好看，别一眼假。我想看技能是怎么装进代理的，以及仓库自己用什么检查这些文件。

## 如何运行

README 的安装是在项目根目录执行：

```bash
npx impeccable install
```

然后重新加载编程工具，在代理里运行 `/impeccable init`（Codex 上是 `$impeccable init`）。README 列出的代理包括 Claude Code、Grok Build、Codex CLI、GitHub Copilot、Devin、Gemini CLI、OpenCode 等。文档站是 impeccable.style/docs。

仓库测试由 `node scripts/run-tests.mjs` 分套件跑。`core` 里一部分用 bun，一部分用 node。

## 阅读时看到的结构

顶层同时放了给许多代理的插件目录（`.claude`、`.cursor`、`.codex`、`.gemini`、`.opencode` 等）、`package.json`、`Cargo.toml` 和 `tests/`。`node scripts/run-tests.mjs --list` 打印出的套件有 `core`（构建、provider 变换、钩子清单、插件校验和正文门禁）、`oracle`（对着引擎二进制重放，没有二进制就跳过）、`detector`（扩展打包和报告）和 `live`。

## 我做的修改或实验

没有执行 `npx impeccable install`，也没有把技能装进这个会话。跑了两件仓库里就能做的事。

第一，列出测试套件：

```bash
node scripts/run-tests.mjs --list
```

退出码 0。

第二，跑 node 自带测试跑器里的一份技能引用测试：

```bash
node --test tests/skill-reference.test.mjs
```

输出：`# tests 19`，`# suites 3`，`# pass 19`，`# fail 0`，退出码 0。其中一组的名字是 `mode rule files`。

## 遇到的问题

`core` 套件的前半要求 bun，这台机器没有 bun。`oracle` 需要引擎二进制，我没有去下载。所以没有跑完整的 `npm test`。

## 收获

它不是一份调色板，而是装进代理的技能：安装、初始化，再用 critique 和 audit 看结果。仓库把「技能文件还在不在、规则文件还对不对」做成了 node 测试。我跑过的那 19 条是通过的。
