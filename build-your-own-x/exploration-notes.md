# 探索笔记

## 项目与原仓库链接

- 项目：build-your-own-x
- 原仓库：https://github.com/codecrafters-io/build-your-own-x
- 本次克隆的提交：`master` 上的 `94e4be4102452119008fe47199f3cb915abe0c50`（2026-11-19，提交说明是 Merge pull request #2074）

同名仓库很多。2026-12-17 用 GitHub 按仓库名搜索并按 star 排序时，`codecrafters-io/build-your-own-x` 排第一，显示 569665 个 star。后面几名是机器学习专题、Rust 专题和中文译本，star 数都在几百到一千上下。仓库自己的 README 写着：这份清单由 Daniel Stefanovic 开始，现在由 CodeCrafters, Inc. 维护，并声明采用 CC0。我按这份原清单来记。

## 为什么选它

它把「从零做一个你每天在用的东西」收成一份按技术分类的教程目录。分类从 3D 渲染、数据库、Git、操作系统、正则引擎，一直到 Web 服务器。我想看的是：这个仓库自己能不能运行，以及顺着它给出的一篇教程，最小能做出什么。

## 如何运行

这个仓库本身没有可执行程序。浅克隆之后，工作区里是 `README.md`、`ISSUE_TEMPLATE.md`、`codecrafters-banner.png` 和 `.gitattributes`。README 有 531 行，其中 30 个 `#### Build your own ...` 小节，每条是语言、教程名和外部链接。

要「运行」它，只能离开这个仓库，打开某一条链接，按那篇教程做。

## 阅读时看到的结构

README 开头是 CodeCrafters 的横幅，然后是一句 Feynman 的话，接着是分类目录。每个分类下面是若干条 `**语言**: _教程名_` 加链接。文件末尾是贡献说明，以及来源和许可证：清单由多人贡献，Daniel Stefanovic 开始，CodeCrafters 维护，CC0。

我选了 Web Server 分类里的 Python 教程：[Let’s Build A Web Server. Part 1](https://ruslanspivak.com/lsbaws-part1/)。文章先讲浏览器和服务器用套接字建立 TCP 连接，再给出一个 Python 3.7+ 的例子：监听 8888 端口，读到请求就回一段固定的 `HTTP/1.1 200 OK`，正文是 `Hello, World!`。这个例子不解析请求路径，任何内容都会得到同一段响应。

## 我做的修改或实验

我把文章里的 `webserver1.py` 抄到 `/tmp/explore/webserver1.py`。相对原文只改了一处：原文是 `while True` 一直接受连接，我改成接受一次连接就关闭套接字并退出，这样这次实验能自己结束。

然后执行：

```bash
python3 /tmp/explore/webserver1.py
curl -sS -D - --max-time 5 http://127.0.0.1:8888/hello
```

服务器打印：

```text
Serving HTTP on port 8888 ...
GET /hello HTTP/1.1
Host: 127.0.0.1:8888
User-Agent: curl/8.5.0
Accept: */*
```

curl 收到：

```text
HTTP/1.1 200 OK

Hello, World!
```

状态行和正文之间有一个空行，和教程里的响应字节一致。curl 的版本是 8.5.0。

## 遇到的问题

教程后半段让人用浏览器打开 `http://localhost:8888/hello`，再用 telnet 手打 `GET /hello HTTP/1.1`。这次没有开浏览器，也没有用 telnet，只使用了 curl。服务器按教程忽略了请求内容，所以 curl 和文章里的 telnet 看到的正文相同。

仓库自己没有测试、没有依赖、也没有「运行示例」的命令。后面的教程（数据库、操作系统、容器）都在别的网站或仓库里，这一次没有继续做。

## 收获

build-your-own-x 是一份目录，学习发生在它链出去的教程里。Part 1 让我实际看到的模型很短：监听套接字、接受连接、读一段字节、回一段写死的 HTTP 响应、关掉连接。请求行被打印出来，但没有参与生成响应。
