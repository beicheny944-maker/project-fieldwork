# 探索笔记

## 项目与原仓库链接

- 项目：openGym
- 原仓库：https://github.com/DuarteSantos8/openGym
- 本次克隆的提交：`main` 上的 `1160bc003c7f568482331a089dcba18e6a472036`（2026-12-13，Kubernetes example: images 1.4.7）
- `api/package.json` 的名字是 `gym-api`，版本 1.4.7
- 2026-12-17 搜索时，`DuarteSantos8/openGym` 约 26886 个 star，描述是开源的健身和体重记录，已经上了 App Store（iPhone 和 Apple Watch），也提供 Android APK。作者账号类型是 User。同名的更早仓库星数只有几十。

## 为什么选它

新锐榜把它放在健身记录，介绍是记录自己架，也上了应用商店。我想看自建入口和测试是不是都在仓库里。

## 如何运行

README 写数据放在自己的机器上，一条 `docker compose up` 就能跑，也提供 App Store 和 Android APK。网站是 opengym.ch，另有一个 live demo。API 的测试脚本是：

```bash
npm test
```

它实际执行 `node --test test/*.test.js`。依赖里有 `undici`、`web-push` 和 `@simplewebauthn/server`。

## 阅读时看到的结构

顶层有 `api/`、`frontend/`、`mcp/`、`watch-zepp/`、`docker-compose.yml`、`helm/`、`kubernetes/`、`docs/`。`frontend`、`mcp`、`watch-zepp` 和 `api` 各自有 `package.json`，而且都写了 `test` 脚本。

## 我做的修改或实验

没有启动 Docker，也没有打开网页。在 `api/` 里先安装依赖再跑它自己的测试：

```bash
npm install --no-save --no-package-lock --omit=optional
node --test test/*.test.js
```

`npm install` 退出码 0，装了 41 个包。测试输出：`# tests 1177`，`# pass 1177`，`# fail 0`，`# duration_ms 92679.339726`，退出码 0。

在装依赖之前我先跑过一次同一条测试。那次 `# tests 1097`，`# pass 762`，`# fail 335`。失败信息是 `Cannot find package 'undici'` 和 `Cannot find package '@simplewebauthn/server'`。装上 `package.json` 里的依赖之后，1177 条全部通过。

## 遇到的问题

浅克隆没有 `node_modules`。不安装就跑，会把「缺包」算成失败。前端、手表和 Docker 自建我没有跑。

## 收获

自建的 API 测试可以在不启动整站的情况下跑完。缺两个依赖时会大面积失败；按 `package.json` 装上之后，这次是 1177 条通过。应用商店和 `docker compose` 是 README 里的另外两条入口，我没有走。
