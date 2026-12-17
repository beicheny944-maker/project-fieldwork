# 探索笔记

## 项目与原仓库链接

- 项目：public-apis
- 原仓库：https://github.com/public-apis/public-apis
- 本次克隆的提交：`master` 上的 `b1ac4b9bf2c238d90c75fd59a1967a019d92ea65`（2026-12-14，Merge pull request #10002）

同名清单不止一份。2026-12-17 按仓库名搜索时，`public-apis/public-apis` 显示 505224 个 star，描述是 “A collective list of free APIs”。同一页里还有 `n0shake/Public-APIs`（24200）和 `marcelscruz/public-apis`（9850）。我记的是 star 数最高、组织名和仓库名都是 public-apis 的那一份。

## 为什么选它

它把不需要自己先造数据的 HTTP API 按主题列成表，并标出要不要认证、是否 HTTPS、CORS 情况。我想核对表的格式，并真的调用其中一条不需要 key 的 API。

## 如何运行

列表在 `README.md`，没有服务要启动。仓库自带的可运行部分在 `scripts/`：

```bash
python scripts/validate/format.py README.md
python scripts/validate/links.py README.md
cd scripts && python -m unittest discover tests/ --verbose
```

`scripts/README.md` 写着格式检查不访问网络；链接检查会请求每个链接，也可以加 `-odlc` 只查重复链接。依赖列在 `scripts/requirements.txt`，其中有 `requests`。

## 阅读时看到的结构

`README.md` 有 3307 行。开头是 APILayer 赞助，然后是 `## MCP Servers`，表格列是 Name、Description、Auth、Transport、Install。大约从第 180 行起是分类索引，`### Animals` 到 `### Weather`。我用 `grep '^### '` 数到 52 个三级标题：第一个是 `### APILayer APIs`，其余 51 个是分类。

分类表的列是 API、Description、Auth、HTTPS、CORS。Animals 里能看到：

| API | 链接 | Auth | HTTPS | CORS |
| --- | --- | --- | --- | --- |
| Cat Facts | https://catfact.ninja/ | No | Yes | Yes |
| Dogs | https://dog.ceo/dog-api/ | No | Yes | Yes |

以 `| [` 开头的表格行有 2809 行。这里面同时有分类表和前面的 MCP 表，所以不能把 2809 当成 API 条数。

`scripts/validate/format.py` 规定 Auth 只能是 `apiKey`、`OAuth`、`X-Mashape-Key`、`User-Agent`、`No`，HTTPS 只能是 Yes/No，CORS 只能是 Yes/No/Unknown，描述最长 100 个字符，每个分类至少 3 条，分类内按标题字母序。它跳过以 `|---` 开头的行。

## 我做的修改或实验

我没有改上游文件。做了三件事。

1. 调用 Cat Facts。README 里的链接是文档站 https://catfact.ninja/ 。我先请求它的 OpenAPI（`https://catfact.ninja/docs?api-docs.json`），文档标题是 “Cat Fact API 1.0.0”，路径有 `/breeds`、`/fact`、`/facts`、`/mcp`。然后：

```bash
curl -sS -D - --max-time 20 https://catfact.ninja/fact
```

返回 HTTP/2 200，`content-type: application/json`，`access-control-allow-origin: *`，`x-ratelimit-limit: 100`，`x-ratelimit-remaining: 99`。正文是：

```json
{"fact":"A cat has the ability to rotate their ears 180 degrees,with the help of 32 muscles that they use to control them.","length":113}
```

2. 调用 Open-Meteo。Environment 分类里有一条 [Open-Meteo](https://open-meteo.com/)，Auth 是 No，HTTPS 是 Yes，CORS 是 Yes。README 只链到官网。我打开 https://open-meteo.com/en/docs （页面 623633 字节），页面里有 `api.open-meteo.com/v1/forecast`、`52.52` 和 `current_weather`。按这个示例请求了柏林附近的坐标：

```bash
curl -sS -D - --max-time 20 'https://api.open-meteo.com/v1/forecast?latitude=52.52&longitude=13.41&current_weather=true'
```

返回 HTTP/1.1 200。`X-RateLimit-Limit: 600.0`，`X-RateLimit-Remaining: 599.0`。正文里的坐标被服务端收成 latitude 52.512604、longitude 13.419517，`current_weather` 的时间是 `2026-12-17T09:30`，温度 5.2°C，风速 11.1 km/h，`weathercode` 是 3。

3. 跑格式检查。在仓库根目录执行 `python3 scripts/validate/format.py README.md`，进程以非 0 结束，打出 778 行 `(L...)` 错误。数量最多的几类：

- 234 行：每个字段前后必须各有一个空格
- 62 行：`` `HTTP` is not a valid HTTPS option ``
- 48 行：标题不是 `[TITLE](LINK)`
- 46 行：`:---` 被当成 Auth、HTTPS、CORS
- 30 行：分类不是字母序
- 13 行：只有 3 列，校验器要求 5 列

`:---` 这些错误对得上代码：当前 README 的分隔行是 `|:---|:---|...`，不以 `|---` 开头，所以没有被跳过。`HTTP`、`stdio`、`Transport`、`Install` 来自开头的 MCP 表，那张表的列不是 Auth/HTTPS/CORS。

接着跑格式单元测试。第一次在 `scripts/` 里执行 `python3 -m unittest discover tests/ --pattern test_validate_format.py`，失败：`validate/__init__.py` 会 `import links`，而 `links.py` 依赖 `requests`，环境里没有这个包。执行 `python3 -m pip install --user 'requests>=2.32.4'` 之后再跑，24 个测试全部 OK，耗时 0.001 秒。

我没有对整份 README 跑 `links.py`。那会请求清单里的大量链接。

## 遇到的问题

Python 3.12 跑 `format.py` 时，对文件第 27–29 行的正则字符串给出 `SyntaxWarning: invalid escape sequence`。检查仍然继续，并因 778 条格式问题退出。

同一份 README 里，Open-Meteo 在 Environment 和 Weather 各出现一次；JSONPlaceholder 也有 https 和 http 两条。格式检查报了 30 个分类不按字母序，说明校验脚本和现在的 README 已经对不上，尤其是后加的 MCP 表。

`python3 -m venv` 失败，系统没有 `python3-venv`。我改用 `pip install --user` 装了 requests。

## 收获

这是一份带校验脚本的 Markdown 数据库。表上的 “No” 只表示清单作者标了不需要 key；真正的路径还得打开那个链接。Cat Facts 的文档站和 `/fact` 是分开的，Open-Meteo 的预报 URL 也不在表格单元格里。格式校验器仍按五列 API 表来读整个文件，所以 MCP 段落会被成批报错。
