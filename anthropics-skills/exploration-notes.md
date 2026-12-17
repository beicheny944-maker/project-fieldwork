# 探索笔记

## 项目与原仓库链接

- 项目：Anthropic Skills
- 原仓库：https://github.com/anthropics/skills
- 本次克隆的提交：`main` 上的 `c82f95bc9d46711013adb11f692bcd915f559ce0`（2026-12-04，Update claude-api skill）

在 `org:anthropics` 下按名字搜索 `skills`，有两个仓库。`anthropics/skills` 显示 208876 个 star，描述是 “Public repository for Agent Skills”。另一个是 `anthropics/k12-teacher-skills`，显示 699 个 star，描述是给中小学老师的技能。用户要的是包含办公文档处理的官方技能包，对应 `anthropics/skills`：README 写明 `skills/docx`、`skills/pdf`、`skills/pptx`、`skills/xlsx` 是文档技能，许可证 Apache 2.0。

## 为什么选它

它是 Anthropic 公开的 Agent Skills 示例，并且把 Claude 用来生成 Office 文档的那套技能也放出来了。我想看一个技能目录里除了 `SKILL.md` 还有没有可执行脚本，并按 docx 技能实际生成一个文件。

## 如何运行

README 说这是给 Claude 的技能实现；技能标准本身在 https://agentskills.io 。在 Claude Code 里可以：

```text
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
```

每个技能是一个目录，入口是带 YAML frontmatter 的 `SKILL.md`。frontmatter 至少要有 `name` 和 `description`。`template/SKILL.md` 就是这个最小形状。

docx 技能的创建方式是写一段 Node 脚本，`require("docx")` 或 `import` 它，再用 `Packer` 写成 `.docx`。技能写着：docx 应该已经装好，只有 `require` 失败时才 `npm install docx`。生成后它要求用 LibreOffice 转成 PDF，再用 `pdftoppm` 导出图片来看版式。

## 阅读时看到的结构

- `skills/`：17 个技能目录，包括 `docx`、`pdf`、`pptx`、`xlsx`、`skill-creator`、`mcp-builder`、`frontend-design`、`webapp-testing`、`claude-api` 等。
- `skills/docx/`：`SKILL.md`、`LICENSE.txt`，以及 `scripts/`。Python 脚本有 `merge_runs.py`、`comment.py`、`accept_changes.py`，还有 `scripts/office/validate.py` 和一套 OOXML 的 xsd。
- `spec/agent-skills-spec.md`：正文只有一句，标准已经挪到 https://agentskills.io/specification 。
- `.claude-plugin/marketplace.json`：给 Claude Code 插件市场用。
- `template/SKILL.md`：name 是 `template-skill`，下面一行 “Insert instructions below”。

docx 的 `SKILL.md` 把 `.docx` 定义成一组 XML 的 ZIP。新建用 docx-js；改已有文件则解压、改 `word/document.xml`、再打包。里面记了几条具体限制：默认页面是 A4；表格列宽要同时写在表和单元格上；不要用字面量的项目符号；不要用 `\n` 换行，要另起一个 `Paragraph`；标题样式要自己设字体、前后间距和 `keepNext`。

## 我做的修改或实验

在 `/tmp/explore/docx-lab` 先按技能说的直接加载库：

```bash
node -e "require('docx')"
```

退出码 1，`Error: Cannot find module 'docx'`，Node 是 v22.24.0。这个环境没有预装它。

然后 `npm install --no-audit --no-fund docx`，输出 `added 5 packages in 983ms`。装到的 `node_modules/docx/package.json` 版本是 9.17.0。

我写了 `create.mjs`，用 `Document`、`Paragraph`、`TextRun`、`HeadingLevel.HEADING_1` 和 `Packer.toBuffer` 生成 `note.docx`。按技能里的说明，给 `heading1` 设了 Arial、字号 32、粗体，以及 `before: 240`、`after: 120`、`keepNext: true`。两段文字分别是 “Fieldwork note” 和 “Created while trying the docx skill from anthropics/skills.” `node create.mjs` 退出码 0，打印 `bytes 9583`。

再用 Python 的 `zipfile` 打开这个文件：17 个条目，没有以 `/` 结尾的目录条目。技能里提到 Word 曾拒绝带目录条目的 docx，这次生成的包没有那种条目。`word/document.xml` 里的文本节点是：

```text
Fieldwork note | Created while trying the docx skill from anthropics/skills.
```

## 遇到的问题

技能要求生成后执行：

```bash
python scripts/office/soffice.py --headless --convert-to pdf output.docx
pdftoppm -jpeg -r 100 output.pdf page
```

并建议用 pandoc 读内容。这台机器上 `pandoc`、`soffice`、`pdftoppm` 都不在 PATH 里，所以我没有把文档渲染成 PDF 或图片，也没有用技能自带的 `validate.py` 做 XSD 校验（那一步通常跟着 LibreOffice 转换）。核对手段是直接读 ZIP 里的 `word/document.xml`。

我也没有在 Claude Code 里执行 `/plugin install`。文档技能的脚本很多依赖本机的 LibreOffice，只读 `SKILL.md` 看不出版式是否正确。

## 收获

Anthropic 这份仓库把「给模型的说明」和「真正改文件的脚本」放在同一个技能目录里。docx 技能的说明本身就是一份坑列表：页面尺寸、表格宽度、列表、换行、标题样式。在没有预装 `docx` 和 LibreOffice 的环境里，生成文件这一步可以做完，技能要求的目视检查做不了；XML 里的文字和我写进去的两句话一致。
