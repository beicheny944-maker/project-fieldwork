# 探索笔记

## 项目与原仓库链接

- 项目：superpowers
- 原仓库：https://github.com/obra/superpowers
- 本次克隆的提交：`main` 上的 `522986dabe61efd8bee711a6ffe30df679cf6195`（2026-12-11，Release v7.1.0）
- `package.json` 里的版本是 7.1.0，描述是 “Superpowers skills and runtime bootstrap for coding agents”

「superpowers」有歧义。2026-12-17 按仓库名搜索时，`obra/superpowers` 显示 339397 个 star，描述是 “An agentic skills framework & software development methodology that works.” 同页还有中文增强版 `jnMetaCode/superpowers-zh`（8736），以及 `superpowers/superpowers-core`（2208），后者的描述是可扩展的 HTML5 实时协作应用，不是给编程代理用的技能包。用户要的是「让 AI 编程更守纪律的技能包」，对应的是 `obra/superpowers`。作者页写的是 Jesse Vincent 和 Prime Radiant。

## 为什么选它

它不是零散的提示词，而是一套规定代理先做什么的流程：先问清楚要做什么，再写计划，再用红绿测试实现，做完要验证。我想看技能文件长什么样，并按其中一条自己做一遍。

## 如何运行

README 按代理分别写了安装方式。Cursor 是在 Agent 聊天里执行 `/add-plugin superpowers`，或在插件市场搜索 superpowers。Claude Code、Codex、Gemini CLI、Copilot CLI 等各有自己的命令。装上之后，README 说技能会在对应场景自动触发，基本流程是：

1. brainstorming
2. writing-plans
3. using-git-worktrees
4. subagent-driven-development 或 executing-plans
5. test-driven-development
6. requesting-code-review
7. finishing-a-development-branch

仓库里的基础设施测试在 `tests/`，用对应的 `run-*.sh` 或 `npm test`。技能行为测试依赖另一份 [superpowers-evals](https://github.com/prime-radiant-inc/superpowers-evals/)，这次没有克隆它。

## 阅读时看到的结构

顶层有 `skills/`、`tests/`、`hooks/`、`docs/`、`scripts/`、`package.json`，以及给不同代理的插件清单（`.agents`、`.muse-plugin`、`.devin-plugin`、`.kimi-plugin`、`.antigravity-plugin`）。

`skills/` 下有 15 个技能，每个目录一份 `SKILL.md`：

- 测试：`test-driven-development`
- 调试：`systematic-debugging`、`verification-before-completion`、`diagnosing-superpowers`
- 协作：`brainstorming`、`writing-plans`、`executing-plans`、`dispatching-parallel-agents`、`requesting-code-review`、`receiving-code-review`、`using-git-worktrees`、`finishing-a-development-branch`、`subagent-driven-development`
- 元技能：`writing-skills`、`using-superpowers`

`using-superpowers` 的 frontmatter 写着对话一开始就要用它。正文要求在任何行动之前先找相关技能，并列出一串「这只是个小问题」之类的借口，要求停下来。

`brainstorming` 把任务分成三类：要求里已经写全的小事直接做；能放进一个文件、缺省值很明显的也直接做；缺了关键信息就先问。非平凡的工作要先摆方案、写设计、得到同意，再调用 writing-plans。

`test-driven-development` 的规则写成一行：`NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST`。顺序是写一个失败测试、亲眼看到它因该失败的原因失败、写刚好能通过的实现、再整理。

## 我做的修改或实验

我没有把插件装进 Cursor 或 Claude Code。这个会话里没有执行 README 里的 `/add-plugin`。做了两件仓库里就能完成的事。

第一，跑布局测试：

```bash
bash tests/skill-layout/test-no-dev-files-in-skills.sh
```

输出：`PASS: no skill ships pressure scenarios or creation logs`。脚本禁止 `skills/` 里出现 `CREATION-LOG.md` 或 `test-*.md`，理由写在脚本注释里：这些目录会装到代理旁边，压力测试场景如果被代理读到，可能被当成当前指令。

第二，按 TDD 技能在 `/tmp/explore/tdd-lab` 做了一个三次重试函数。测试先写好：操作前两次抛 `RuntimeError`，第三次返回 `"success"`，并断言调用了 3 次。

- 只有测试、没有 `retry.py` 时，`python3 -m unittest test_retry.py` 退出码 1，错误是 `ModuleNotFoundError: No module named 'retry'`。这是导入失败，不是断言失败。
- 接着放了一个什么都不捕获的桩 `return operation()`。同一条测试退出码 1，这次是桩把第一次的 `RuntimeError: fail` 漏了出去，关于「成功」和「3 次」的断言没有执行到。
- 然后写成捕获异常、最多试 3 次、成功就返回。`python3 -m unittest test_retry.py` 退出码 0，`Ran 1 test`，`OK`。

## 遇到的问题

技能要在对应的编程代理里才会被自动塞进上下文。这里只能读文件并手工照做。`tests/explicit-skill-requests` 和 Claude Code 集成测试需要那些代理，没有跑。brainstorming 要求先和人确认设计再写计划；这次实验是技能文档里已经写明的重试例子，我没有另开一轮设计问答。

第一次红灯是模块不存在，按技能里的「确认失败原因正确」来说，那一次还不算测到了重试行为。第二次红灯才看到「只调用一次就会把异常抛出」。

## 收获

纪律写在 `SKILL.md` 的正文里，靠代理在会话开始时读到它。`using-superpowers` 管「先找技能」，`brainstorming` 管「先问清楚」，`test-driven-development` 管「先看到失败」。仓库自己也用测试看技能目录里有没有不该装给代理的文件。我跑过的那条是通过的。
