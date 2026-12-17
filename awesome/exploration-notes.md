# 探索笔记

## 项目与原仓库链接

- 项目：awesome
- 原仓库：https://github.com/sindresorhus/awesome
- 本次克隆的提交：`main` 上的 `bc98e517ddca672f55f9857d714fc3ea3c3540b2`（2026-09-02，提交说明是 Meta tweaks）

「awesome」这个名字会命中成千上万个 `awesome-*` 清单。用户点名的是 Sindre Sorhus 那份总目录。2026-12-17 在该用户名下按 star 搜索时，`sindresorhus/awesome` 显示 553972 个 star，仓库描述是一份关于各种主题的 awesome 清单，并注明 pull request 暂时关闭，等维护者处理积压。我探索的就是这个仓库。

## 为什么选它

它定义了什么叫一份 awesome list：怎么写条目、怎么放徽章、怎样才可以被收进总目录。后面要自己做资源清单时，这份规范比某一份具体清单更有用。

## 如何运行

仓库没有应用入口。和运行对应的东西是 [`awesome-lint`](https://github.com/sindresorhus/awesome-lint)。`.github/workflows/main.yml` 在 `readme.md` 发生 pull request 时调用 `.github/workflows/repo_linter.sh`。那个脚本从相对 `origin/main` 的 diff 里找出新增的、以 `#readme` 结尾的链接，把该仓库克隆下来，再执行 `npx awesome-lint`。

本地阅读不需要安装任何东西。要检查一份清单，在清单目录里运行 `npx awesome-lint`。

## 阅读时看到的结构

- `readme.md`：866 行，是总目录。开头有赞助和 `awesome.re` 的说明，Contents 分成 Platforms、Programming Languages、Front-End Development 等。条目形如 `- [Node.js](https://github.com/sindresorhus/awesome-nodejs#readme) - 一句说明。` 链接以 `#readme` 结尾。
- `awesome.md`：宣言。要求只收录自己或贡献者确实推荐的东西，说明为什么它好，描述要短，许可证推荐 CC0，并规定 Awesome 徽章不能改。
- `contributing.md`：怎么给某份清单提 pull request。
- `create-list.md`：先读宣言和 `pull_request_template.md`，先搜索是否已有同类清单，创建至少 30 天后再提交。
- `pull_request_template.md`：标题必须是 `Add Name of List`，条目描述首字母大写并以句号结尾，清单仓库名用小写 slug，标题用 title case，要跑 awesome-lint，默认分支叫 `main`。
- `media/`：徽章和 logo 的 svg、png。
- `license`：CC0。

## 我做的修改或实验

我在 `/tmp/explore` 里写了一份不准备提交的样例清单，用 `npx awesome-lint` 检查。npx 装到的版本是 2.3.0（读的是它的 `package.json`）。

第一次，目录里只有一份不合格的 `readme.md`（标题下没有徽章，描述首字母小写，没有 `contributing.md`，也没有 git remote）。命令退出码是 1，报告 3 个错误：

- `remark-lint:awesome-badge`：主标题旁缺少 Awesome 徽章
- `remark-lint:awesome-contributing`：缺少 `contributing.md`
- `remark-lint:awesome-github`：必须放在一个有效的 git 仓库里

我读了 `awesome-lint` 的 `rules/github.js`：它要能从当前分支读到 remote URL，再用 GitHub API 检查描述、`awesome` 与 `awesome-list` topic，以及许可证。

第二次我补上了徽章、`contributing.md`、Contents，以及一条大写开头并以句号结尾的 Curl 条目，提交到本地 `main`，并把 `origin` 设为 `https://github.com/sindresorhus/awesome.git`，让 GitHub 那条规则有一个真实仓库可查。再次运行 `npx awesome-lint`，输出是 `✔ Linting`，退出码 0。Markdown 规则查的是我这份本地 `readme.md`；仓库描述、topic、许可证和「至少 30 天」查的是 `sindresorhus/awesome` 本身。我没有把这份样例推上去，也没有给上游开 pull request。

## 遇到的问题

`npx` 安装 awesome-lint 时打印了 `sliced`、`glob`、`rimraf`、`inflight` 已废弃的警告。lint 本身仍然跑完了。

只在本地 `git init`、不设置 remote 时，GitHub 规则直接报「必须放在有效的 git 仓库里」。贡献模板里还有「先存在 30 天」「先审 4 个别人的 pull request」「不要交完全由 AI 生成的 PR」等要求，这次只跑了 linter，没有走提交流程。

## 收获

总目录和单份清单是两层。`sindresorhus/awesome` 负责收录，真正的格式约束在 `awesome.md`、pull request 模板和 awesome-lint 里。lint 把「Markdown 长什么样」和「GitHub 仓库元数据是否合格」放在同一次检查里。徽章必须链到 `https://awesome.re` 或这个仓库，图片地址必须是规定的那几个 svg。
