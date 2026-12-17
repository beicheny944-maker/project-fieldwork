# 探索笔记

## 项目与原仓库链接

- 项目：taste-skill
- 原仓库：https://github.com/Leonxlnx/taste-skill
- 本次克隆的提交：`main` 上的 `952435f63acece7d2fcb4b4d3c1786c1c43603e0`（2026-11-27，Merge pull request #227）
- 2026-12-17 按仓库名搜索时，`Leonxlnx/taste-skill` 约 130144 个 star，描述是给编程代理品味：美术方向、参考图和浏览器检查，而不是通用的 AI 页面。作者账号类型是 User。

## 为什么选它

飙升榜把它放在网页设计，介绍是让它做网页，不是拼落地页。我想看技能目录里有没有能在本地跑的检查，而不是只看口号。

## 如何运行

README 把一次页面开工写成 `node scripts/start.mjs deal --page software` 这类命令，再用 `node scripts/consistency.mjs` 检查已经做好的页面。技能在 `skills/taste-skill/`。测试说明写在 `tests/` 每个文件的开头。

frontmatter 检查需要先装 `yaml@2.6.1`：

```bash
npm install --no-save --no-package-lock yaml@2.6.1
node tests/frontmatter.mjs
```

## 阅读时看到的结构

顶层有 `skills/`、`tests/`、`examples/`、`assets/`（在技能目录里）、`install.sh`。`skills/` 下这次只有 `taste-skill`。`tests/` 有三份：`frontmatter.mjs`、`kit-clean.mjs`、`text-encoding.mjs`。`kit-clean.mjs` 的注释说它会用无头 Chrome 按技能自己的一致性脚本检查随仓库附带的版式页。

## 我做的修改或实验

装了 `yaml@2.6.1` 之后跑了三份检查。

`node tests/frontmatter.mjs` 打印：`ok - 1 skills load: every frontmatter parses, names are unique, manifests point at real skills`，退出码 0。

`node tests/text-encoding.mjs` 打印：`ok - every text file reads as clean UTF-8`，退出码 0。

`node tests/kit-clean.mjs` 用无头 Chrome 逐页检查，14 页都打印了 clean：

- `hero-centred` 88s，`hero-collage` 62s，`hero-editorial` 63s，`hero-film` 63s
- `hero-photo` 63s，`hero-place` 66s，`hero-product` 62s，`hero-split` 63s
- `hero-statement` 61s，`hero-triptych` 64s，`hero-word` 62s，`starter.html` 71s
- `assets/moments/_demo/in-page-service.html` 81s，`assets/moments/_demo/in-page.html` 92s

全部打印完之后，脚本在删自己建的链接时退出码 1：

```text
Error: kit-clean: could not remove the link /tmp/taste-skill-kit-clean/starter-site/assets; remove it by hand
    at dropSite (file:///tmp/explore/taste-skill/tests/kit-clean.mjs:71:34)
```

## 遇到的问题

每一页都要单独起一次 Chrome，14 页加起来十多分钟。页面检查都标成 clean，但收尾删临时链接失败，所以整条 `kit-clean` 的退出码是 1。我没有用 `start.mjs` 另做一页新的网页。

## 收获

这个技能不只是一段提示词。仓库用 YAML 严格解析技能头，用编码检查防止文本被存坏，再用浏览器按它自己的版式规则看附带的页面。头和编码两份检查退出码是 0。浏览器那份把 14 页都标成 clean，然后在清理临时目录时失败。
