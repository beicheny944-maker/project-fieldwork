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

## 一次探索怎么记

每个项目单独一个文件夹，里面放笔记。开始一次新的探索时，把 `templates/exploration-notes.md` 复制到该文件夹，再按那次的实际情况填写。
