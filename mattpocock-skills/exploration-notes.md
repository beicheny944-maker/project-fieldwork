# 探索笔记

## 项目与原仓库链接

- 项目：mattpocock/skills
- 原仓库：https://github.com/mattpocock/skills
- 本次克隆的提交：`main` 上的 `61703f8f71d668e40369940cc95e0d758d02e67b`（2026-12-17，wayfinder: a map isn't done until Not yet specified is empty）

用户写了所有者和仓库名。在 `user:mattpocock` 下按名字搜索，只有这一个 `skills` 仓库。2026-12-17 它显示 350129 个 star，描述是 “Skills for Real Engineers. Straight from my .agents directory.” `package.json` 的版本是 1.3.2，许可证 MIT。

## 为什么选它

这是一个程序员公开的日常技能，强调技能要小、可改、可组合，而不是把整套流程包成一个不能拆的系统。README 里点名的失败模式是：代理没理解要做什么、说话太长、写出来的代码不能用。

## 如何运行

README 的安装按代理分开。Claude Code 是 `claude plugin install mattpocock-skills@claude-plugins-official`。其他代理可以用 `npx skills@latest add mattpocock/skills`。装完后要在目标仓库里跑一次 `/setup-matt-pocock-skills`，选择问题跟踪方式和文档放哪。

仓库自己的检查脚本在 `package.json`：

```bash
npm install
npm run check-frontmatter
npm run check-plugin-version
```

`check-frontmatter` 用 `yaml` 解析每份 `SKILL.md` 的 frontmatter，要求有非空的 `name` 和 `description`。注释写着这和 skills 安装器使用的解析器一致。

## 阅读时看到的结构

`skills/` 下有 `deprecated`、`engineering`、`in-progress`、`misc`、`productivity`。带 `SKILL.md` 的数量是：engineering 20、in-progress 9、misc 3、productivity 7，一共 39。`deprecated` 这次没有 `SKILL.md`。

我读了三份：

- `skills/productivity/grill-me/SKILL.md` 只有一句正文：`Call the Skill tool with "grilling".` frontmatter 里有 `disable-model-invocation: true`。
- `skills/productivity/grilling/SKILL.md` 把一次追问写成设计树。每一轮只问当前已经能问的问题，每题带一个推荐答案，用户回答后再算下一轮。事实由代理自己查，决定留给用户。
- `skills/engineering/tdd/SKILL.md` 要求测公共边界（它叫 seam），先和用户确认测哪里。它把「先写完全部测试再写实现」标成反模式，要求一次一个失败测试、再写刚好通过的实现。重构不放在这个循环里，放到 `code-review`。

另外还有 `.agents/` 里的 ADR、`docs/engineering/` 下和技能同名的说明、`.changeset/`，以及 `.github/workflows/check.yml`。

## 我做的修改或实验

在克隆目录 `/tmp/explore/mattpocock-skills` 执行了 README 和 `package.json` 里的检查，没有改技能正文。

环境是 Node v22.24.0、npm 10.9.9。`npm install --no-audit --no-fund` 输出 `added 112 packages in 2s`。

`npm run check-frontmatter` 退出码 0，最后一行是 `All SKILL.md frontmatter parses.`

`npm run check-plugin-version` 退出码 0，输出：

```text
plugin.json version is 1.3.2 (already in sync)
marketplace.json version is 1.3.2 (already in sync)
```

我没有在代理会话里执行 `/setup-matt-pocock-skills` 或 `/grill-me`。前者会问这个仓库要用哪种 issue tracker，后者要和人一轮轮问答。这次只读了它们的说明，并跑了仓库自带的两个检查。

## 遇到的问题

这些技能的使用方式是装进 Claude Code、Codex、Cursor 或其他代理之后用斜杠命令调用。当前会话没有走 `npx skills add` 的交互安装，所以技能没有装进这个代理的技能目录。`npm install` 结束时 npm 提示有新的主版本 12.2.3，我没有升级。

`grill-me` 本身几乎没有步骤，真正的问法在 `grilling`。如果只打开前一个文件，会以为这个技能是空的。

## 收获

一份技能可以短到只负责把人指到另一份技能。frontmatter 被安装器当成入口，所以仓库用同一个 YAML 解析器先挡掉缺 `name` 或 `description` 的文件。TDD 技能和 obra/superpowers 的同名技能都要求先看失败测试，这份还额外要求先约定测哪条公共边界，并且把重构挪到代码评审技能里。
