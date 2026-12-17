# 探索笔记

## 项目与原仓库链接

- 项目：harness2
- 原仓库：https://github.com/google-research/harness2
- 本次克隆的提交：`main` 上的 `6868817518876de8fd170c6a8354daca273b6191`（2026-11-01）
- `pyproject.toml` 里的版本是 0.1.0，作者写着 Google LLC，许可证 Apache-2.0
- 2026-12-17 按仓库名搜索时，`google-research/harness2` 约 29193 个 star。搜索结果里的描述是空的。README 标题是 “Recursive Agent Harnessing for an Open World”。所有者是 Organization。同名的 `MassLab-SII/Harness2` 只有约 202 个 star，讲的是桌面 GUI 评测，不是这份论文代码。

## 为什么选它

新锐榜把它放在论文开源，并标成大厂官方，介绍是连「壳怎么改自己」都写成代码。README 把 harness 定义成模型外面的那一层，并把改进这个壳写成 Propose–Probe–Compose。

## 如何运行

README 要求 Linux、Python 3.12 和 uv。不需要模型密钥的本地演示是：

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e '.[render]'
harness2-demo --output runs/demo --k 2
```

带模型的基准（JobBench、LAB、WorkBuddy-Bench）要另配环境和凭证。README 写明这不是 Google 官方支持的产品。

## 阅读时看到的结构

顶层有 `harness2/`、`docs/`、`tests/`、`scripts/`、`assets/`、`third_party/`、`pyproject.toml`。入口脚本包括 `harness2`、`harness2-demo`、`harness2-judge`、`harness2-report`、`harness2-setup`。演示实现在 `harness2/cli/demo.py`，注释写它用本地的、确定的编辑器跑真正的递归和库流程。

## 我做的修改或实验

用 pip 装了 uv 0.13.17，然后按 README 做了本地演示，输出目录改到 `/tmp/explore-logs/harness2-demo`，`--k 2`。

安装打印 `Installed 8 packages`，其中有 `harness2==0.1.0`。演示打印：

```text
[accounting] 1/2 ok           ledger-1
[accounting] 2/2 ok           ledger-2
Local demo: 2 tasks completed; 0 failed.
```

退出码 0。`demo.json` 里 `domain` 是 `accounting`，`n_tasks` 是 2，`done` 是 2，`failed` 是 0，`execution_count` 是 28，`editor_calls` 是 32。第二个任务 `ledger-2` 的 `library_entries_before` 在 `agg` 和 `seq` 上都是 1，第一个任务开始时两边都是 0。输出目录里有改写过的 `systemprompt.md`、`guardrails.md`、`LongTermMEMORY.md` 和 `scripts/summarize.py`。

我没有跑 JobBench、LAB 或 WorkBuddy，也没有配置云端模型。

## 遇到的问题

本机一开始没有 uv，是这次用 pip 装上的。论文里的数字需要模型基准，演示不能代替那些数字。

## 收获

「壳改自己」在代码里是一次不连模型的演示：两个记账任务，并行和顺序两种递归都跑完，并把采用过的壳写进库。我看到的结果是 2 个任务完成、0 个失败。
