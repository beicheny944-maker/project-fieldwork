# 探索笔记

## 项目与原仓库链接

- 项目：brag
- 原仓库：https://github.com/latent-spaces/brag
- 本次克隆的提交：`main` 上的 `9768adf0ed262f6459ef9e824b56534385733a5f`（2026-12-16，Clarify model detection for brag-slim dispatch）
- 2026-12-17 搜索时，`latent-spaces/brag` 约 24370 个 star，描述是 “You built it. Now brag.” 把刚做完的项目变成一条可以分享的上线短片，一条命令。所有者是 Organization。

## 为什么选它

新锐榜把它放在宣传片，并标成开源团队，介绍是做完东西，一条命令出上线短片。仓库描述和这句话几乎一样。

## 如何运行

README 的用法是在代理里说 `/brag`，也可以 `/brag --tone` 或 `/brag --voice`。安装示例是：

```bash
npx skills add https://github.com/latent-spaces/brag --skill brag
```

另有一个更短的 `/brag-slim`。当代理能认出某些模型时，README 说 `/brag` 会自动改走 slim。仓库自带两份检查脚本：`scripts/check-docs.mjs` 和 `scripts/check-brag-slim.mjs`。

## 阅读时看到的结构

顶层有 `skills/`、`docs/`、`examples/`、`scripts/` 和给多个代理的插件目录。`skills/` 下是 `brag` 和 `brag-slim`。`docs/index.html` 是检查脚本要读的发布页。

## 我做的修改或实验

没有在代理里生成短片，也没有跑渲染。跑了两份仓库自带的检查：

```bash
node scripts/check-docs.mjs
node scripts/check-brag-slim.mjs
```

第一份打印：`Docs sanity check passed: 6 gallery videos and all local references exist.`，退出码 0。

第二份打印：`skills/brag/slim.md matches skills/brag-slim/SKILL.md.`，退出码 0。

## 遇到的问题

真正出片要在代理里走技能，并可能用到 Hyperframes 或配音。我只核对了文档引用和两份技能文本是否一致。

## 收获

「一条命令」在这里是代理里的 `/brag`。仓库自己用脚本保证发布页上的 6 段样片都还在，并保证 slim 技能和另一份副本相同。这两项在这次克隆上是通过的。
