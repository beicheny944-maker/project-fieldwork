# 探索笔记

## 项目与原仓库链接

- 项目：security-audit-skill
- 原仓库：https://github.com/cloudflare/security-audit-skill
- 本次克隆的提交：`main` 上的 `0f8d276b99c3d6ad50bd37c919d8ee76f92c5ba9`（2026-12-16）
- 2026-12-17 按仓库名搜索时，`cloudflare/security-audit-skill` 约 88398 个 star，描述是给编程代理做多阶段安全审计，并留下可以独立校验的机器可读结果。所有者是 Organization。同名的个人或小团队仓库星数在几十上下。

## 为什么选它

飙升榜把它放在安全审计，并标成大厂官方，介绍是让智能体自己去找问题，还留证据。我想看证据是怎么被校验的，而不是把审计跑在某个目标上。

## 如何运行

README 说这个技能在代理里按请求进入不同模式：整库审计、diff 审查、单元审查，或只回答安全问题。它建议在一次性容器里跑，仓库只读挂载，并且不要挂上家目录。报告和基线应保持私有。

技能目录里有零依赖的校验脚本，用 Node 自带的测试跑器执行。

## 阅读时看到的结构

`skills/security-audit/` 放着 `SKILL.md`、报告用的 `report-schema.json`，以及 `validate-findings.cjs`、`validate-coverage-ledger.cjs`、`safe-open.cjs` 和各自的 `*.test.cjs`。旁边还有分模式的说明和 `unit-review/`、`diff-review/`。README 的文件表把校验器写成：检查 `findings.json` 和 `coverage-ledger.json`，并用 `safe-open` 打开输入文件时不跟随链接。

## 我做的修改或实验

没有把技能装进代理，没有对任何代码库做审计，也没有阅读或记录寻找漏洞的步骤。

只跑了仓库自己的三份校验器测试：

```bash
node --test skills/security-audit/validate-findings.test.cjs \
  skills/security-audit/validate-coverage-ledger.test.cjs \
  skills/security-audit/safe-open.test.cjs
```

输出：`# tests 144`，`# pass 144`，`# fail 0`，`# duration_ms 3945.413268`，退出码 0。

## 遇到的问题

完整审计需要一个能跑命令的代理，以及 README 要求的沙箱。这里没有。测试通过只说明校验器自己的检查在这台机器上跑完了，不说明任何项目被审计过。

## 收获

这个官方技能把「找完之后留下可校验的记录」做成了仓库里的 schema 和零依赖校验器。我实际跑通的是这三份测试，不是一次审计。
