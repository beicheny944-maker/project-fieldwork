# 探索笔记

## 项目与原仓库链接

- 项目：anatomy
- 原仓库：https://github.com/wheresryan22/anatomy
- 本次克隆的提交：`main` 上的 `1482e8469b0a9e0d8cc18ea2740a01423d29ae80`（2026-10-18，Printable sheets: A4 and Letter PDFs from any figure）
- 2026-12-17 按仓库名搜索时，`wheresryan22/anatomy` 约 31694 个 star。README 的第一句是用一个能工作的实物把概念讲清楚。作者账号类型是 User，署名 Ryan。人体解剖浏览器 `thebuggeddev/anatomy` 星数少很多，讲的是人体，不是概念。

## 为什么选它

新锐榜把它放在图解概念，介绍是讲不清的概念，做成能拆的实物。README 的例子就是这样：缓存键变成一把只有针都对齐才转动的锁。

## 如何运行

它是一个 Agent Skill，`SKILL.md` 在仓库根上。README 的安装是 `npx skills add wheresryan22/anatomy -g`。不装代理也能构建例子。最小的一个不需要 `npm install`：

```bash
node examples/dial-indicator/build.mjs
```

README 写 Node.js 20.10 以上，只用内置模块。这台机器的 node 是 v22.24.0。

## 阅读时看到的结构

根上是 `SKILL.md`、`kit/`、`references/`、`scripts/`、`examples/`、`evals/`、`tests/`。`examples/` 里有 `dial-indicator`、`desk-computer`、`arcade-cabinet`、`raptor-engine`、`ripple-tank`、`test-rig`、`spot-plate`、`turning-dial`、`push-button`。`kit/` 是等距绘图库。README 说浏览器检查用无头 Chrome，几何审计用 `node build.mjs --audit`。

## 我做的修改或实验

跑了最小例子：

```bash
node examples/dial-indicator/build.mjs
```

输出：`wrote dial-indicator.html`，退出码 0。接着在这个目录里看工作区：

```bash
git status --short examples/dial-indicator
git diff --stat examples/dial-indicator
```

两条都没有输出。生成的页面和仓库里已经提交的 `dial-indicator.html` 一致。我没有加 `--light`，也没有跑 `--audit` 或无头 Chrome。

## 遇到的问题

Raptor 的构建 README 写要几分钟，3D 轨道审计更久。我只构建了最小的表盘。没有把技能装进代理，所以没有让它新发明一个实物。

## 收获

概念被收成一套等距零件和一份会动的 HTML，构建脚本只靠 Node。我重建的那一页和作者提交的文件一致，说明这条构建在这台机器上是可重复的。
