# 探索笔记

## 项目与原仓库链接

- 项目：OpenMontage
- 原仓库：https://github.com/OpenMontageInc/OpenMontage
- 本次克隆的提交：`main` 上的 `ee02317c6c3e8eb63239dabbe304fecdfeed8987`（2026-12-16）
- 2026-12-17 搜索时，这是名字里带 OpenMontage 且 star 超过 500 的唯一仓库，约 89161 个 star。README 写着 “Turn your AI coding assistant into a full video production studio.” 所有者账号类型是 Organization（OpenMontageInc）。榜单写的是个人开发者。同名的个人仓库也有这句话，但 star 是 0 或 1，主页同样指向 openmontage.video。我按星数和这句话认定这份是榜上的项目，并记下账号类型和组织标签不一致。

## 为什么选它

新锐榜把它放在智能制片，介绍是把编码助手变成一整个制片间。README 的那句英文就是这个意思。

## 如何运行

README 说用 Claude Code、Cursor、Copilot、Windsurf 或 Codex 打开仓库，用自然语言说要做什么。不需要 API 密钥的演示在 `render_demo.py`，Makefile 的 `demo-list` 目标就是：

```bash
python3 render_demo.py --list
```

真正渲染会在 `remotion-composer/` 里 `npm install`，再用 npx 调 Remotion。`make test` 会先建虚拟环境再跑 pytest。

## 阅读时看到的结构

顶层有 `tools/`、`tests/`、`remotion-composer/`、`backlot/`、`docs/`，以及 `CLAUDE.md`、`CURSOR.md`、`CODEX.md`、`COPILOT.md`。README 写编排者不在代码里，编码助手自己就是编排者。`render_demo.py` 只负责 Remotion 演示，道具 JSON 在 `remotion-composer/public/demo-props/`。

## 我做的修改或实验

没有装 Remotion，也没有渲染视频。列出了零密钥演示：

```bash
python3 render_demo.py --list
```

输出：

```text
Available zero-key demos:
  animated-reel-20s    Checked-in Remotion demo
  code-to-screen       Developer workflow explainer with comparison and KPI cards
  focusflow-pitch      Startup-style pitch built only from Remotion components
  stop-procrastinating-with-this-1-hack Checked-in Remotion demo
  world-in-numbers     Global scale story with titles, stats, and charts
```

退出码 0。这条路径没有导入 `requirements.txt` 里的 numpy 或各家模型 SDK。

## 遇到的问题

出片要么交给编码助手，要么安装 Remotion 再渲染。我没有做这两件事。`make test` 还要 uv 或 venv 和整份依赖，也没有跑。榜单写个人开发者，GitHub 账号是组织，这是识别时留下的差别，不是运行时的错误。

## 收获

制片间是一套让编码助手去读的说明、工具和流水线，另加几份不调用付费模型的 Remotion 演示。我实际跑通的是列出这 5 个演示名字。
