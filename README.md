# project-fieldwork

这个仓库记录我自己去探索、练习别人的开源项目：阅读代码、在本地运行、做修改，并把学到的东西写下来。

## 方法

一次探索按这个顺序进行：

1. 选一个项目
2. 阅读说明和代码
3. 在本地运行
4. 做一次小修改或实验
5. 记录过程和收获

## 已探索的项目

| 项目 | 原仓库 | 做了什么 | 记录 |
| --- | --- | --- | --- |
| build-your-own-x | [codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) | 读了教程目录，并按其中一篇用 Python 写了一个处理一次请求的 HTTP 服务器 | [笔记](build-your-own-x/exploration-notes.md) |
| awesome | [sindresorhus/awesome](https://github.com/sindresorhus/awesome) | 读了清单规范，并用 awesome-lint 检查了一份自己写的样例清单 | [笔记](awesome/exploration-notes.md) |
| public-apis | [public-apis/public-apis](https://github.com/public-apis/public-apis) | 读了分类表，调用了 Cat Facts 和 Open-Meteo，并跑了格式校验 | [笔记](public-apis/exploration-notes.md) |
| superpowers | [obra/superpowers](https://github.com/obra/superpowers) | 读了技能文件，跑了仓库自带的布局检查，并按 TDD 技能做了一次红绿循环 | [笔记](superpowers/exploration-notes.md) |
| mattpocock/skills | [mattpocock/skills](https://github.com/mattpocock/skills) | 读了技能目录，安装依赖后跑了 frontmatter 和插件版本检查 | [笔记](mattpocock-skills/exploration-notes.md) |
| Anthropic Skills | [anthropics/skills](https://github.com/anthropics/skills) | 读了技能说明，并用 docx 技能生成了一份 Word 文档、核对了里面的文字 | [笔记](anthropics-skills/exploration-notes.md) |

### GitHub 飙升榜（2026-11-01）

| 排名 | 项目 | 原仓库 | 做了什么 | 记录 |
| --- | --- | --- | --- | --- |
| 1 | rea | [morluto/rea](https://github.com/morluto/rea) | 读了 README 和免责声明，看了目录。没有做逆向 | [笔记](rea/exploration-notes.md) |
| 2 | impeccable | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 列出测试套件，并跑过 19 条技能引用测试 | [笔记](impeccable/exploration-notes.md) |
| 3 | cleanyourtv | [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv) | 用离线的 match.py 对照了两行软件包名单。没有连接电视 | [笔记](cleanyourtv/exploration-notes.md) |
| 4 | security-audit-skill | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | 跑了三份校验器测试，144 条通过。没有对目标做审计 | [笔记](security-audit-skill/exploration-notes.md) |
| 5 | VoiceStudio | [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 读了 README 和脚本。没有下载模型，也没有合成声音 | [笔记](voicestudio/exploration-notes.md) |
| 6 | skills | [mattpocock/skills](https://github.com/mattpocock/skills) | 上一轮已经读过并跑过检查。本轮重读 README，标题仍是 Skills For Real Engineers | [笔记](mattpocock-skills/exploration-notes.md) |
| 7 | Filee | [KnifeLemon/Filee](https://github.com/KnifeLemon/Filee) | 读了命令行和 .NET 10 的要求。这台机器没有 dotnet，没有做转换 | [笔记](filee/exploration-notes.md) |
| 8 | deepseek-harness | [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | 读了 README，看了 apps 和 packages。没有启动 Web 界面 | [笔记](deepseek-harness/exploration-notes.md) |
| 9 | taste-skill | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 跑了 frontmatter 和编码检查；浏览器检查 14 页都是 clean，清理临时链接时失败 | [笔记](taste-skill/exploration-notes.md) |
| 10 | magpie | [yetone/magpie](https://github.com/yetone/magpie) | 读了菜单栏和网关说明。本机 Go 1.22.2 低于 go.mod 要求的 1.26.8，测试没有编译 | [笔记](magpie/exploration-notes.md) |

### GitHub 新锐榜（2026-11-01）

| 排名 | 项目 | 原仓库 | 做了什么 | 记录 |
| --- | --- | --- | --- | --- |
| 1 | openGym | [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 安装 API 依赖后跑了 `node --test`，1177 条通过。没有启动 Docker | [笔记](opengym/exploration-notes.md) |
| 2 | vorssaint-utils | [vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils) | 读了 README 和 Swift 源码目录。这台机器没有 Swift，也不是 macOS | [笔记](vorssaint-utils/exploration-notes.md) |
| 3 | Strata | [Niko1221/Strata](https://github.com/Niko1221/Strata) | 读了安装说明和 engine 目录。没有下载模型 | [笔记](strata/exploration-notes.md) |
| 4 | anatomy | [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) | 用 Node 重建了 dial-indicator 页面，结果和已提交文件一致 | [笔记](anatomy/exploration-notes.md) |
| 5 | xerj | [xerj-org/xerj](https://github.com/xerj-org/xerj) | 读了 README 和 engine crate。没有编译，也没有索引目录 | [笔记](xerj/exploration-notes.md) |
| 6 | pdfcraft | [storytold/pdfcraft](https://github.com/storytold/pdfcraft) | 读了 README 和工作区。本机 Rust 1.83 低于要求的 1.95，没有编译 | [笔记](pdfcraft/exploration-notes.md) |
| 7 | filmcraft | [storytold/filmcraft](https://github.com/storytold/filmcraft) | 读了 README 和工作区。同样因为 Rust 版本不够，没有编译 | [笔记](filmcraft/exploration-notes.md) |
| 8 | brag | [latent-spaces/brag](https://github.com/latent-spaces/brag) | 跑了文档引用检查和 slim 技能对照。没有生成短片 | [笔记](brag/exploration-notes.md) |
| 9 | harness2 | [google-research/harness2](https://github.com/google-research/harness2) | 用 uv 安装后跑了 `harness2-demo --k 2`，2 个任务完成、0 个失败 | [笔记](harness2/exploration-notes.md) |
| 10 | OpenMontage | [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 列出了 5 个不需要密钥的 Remotion 演示。没有渲染 | [笔记](openmontage/exploration-notes.md) |

## 一次探索怎么记

每个项目单独一个文件夹，里面放笔记。开始一次新的探索时，把 `templates/exploration-notes.md` 复制到该文件夹，再按那次的实际情况填写。
