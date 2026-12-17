# 探索笔记

## 项目与原仓库链接

- 项目：cleanyourtv
- 原仓库：https://github.com/Gathin23/cleanyourtv
- 本次克隆的提交：`main` 上的 `2dddc26058c59f5b308a4064d20b17be1346b105`（2026-12-17）
- 2026-12-17 搜索时，`Gathin23/cleanyourtv` 约 65188 个 star，描述是通过 Wi-Fi 给 Android 或 Google TV 去掉臃肿、换成更干净的主屏。作者账号类型是 User。旁边有手机端和 webOS 的衍生仓库，星数低一个数量级。

## 为什么选它

飙升榜把它放在电视清理，介绍是一条命令把电视里的广告关掉。我想看它是不是真有一条离线也能读的工具，而不是只在 README 里许诺。

## 如何运行

README 把手工路径写成：在电脑上准备 Python 虚拟环境，再让工具连到自己已经能到达的电视。连上之后可以查看型号，也可以对照 `examples/` 里为某款电视准备的清单。

我没有电视，也没有运行会连接设备或改动设备的命令。

离线的一条是 `tools/match.py`。文件头写着它只读一个事先保存的软件包名单和 `examples/` 里的清单，不连接电视，不写任何东西，也不推荐该用哪一份清单。

## 阅读时看到的结构

顶层是多语言 README、`tools/`、`examples/` 和 `tests/`。`examples/` 按电视型号放清单。`tests/` 里是大量 `test_*.py`。`tools/match.py` 会去读同目录的 `recovery` 模块，用来认出它拒绝动的核心软件包。

## 我做的修改或实验

写了一个两行的假名单，跑离线计数：

```bash
python3 -I tools/match.py /tmp/explore-logs/packages.txt
```

名单内容是 `package:com.example.notes` 和 `package:com.google.android.youtube.tv`。

输出：

```text
2 packages, counted over 581 lists in /tmp/explore/cleanyourtv/examples
package                        disabled  commented  note
com.example.notes                     0          0
com.google.android.youtube.tv        22         44  YouTube
```

退出码 0。`com.example.notes` 在这些清单里没有出现。`com.google.android.youtube.tv` 被 22 份清单标成关掉、44 份标成注释保留，最常见的注释是 YouTube。这只是清单里的计数，不是我连上电视之后的结果。

## 遇到的问题

真正改电视需要一台开了调试的电视，以及 README 里写的 JDK 和 Android SDK 才能编启动器。这些我都没有。`tests/` 也没有跑。

## 收获

「一条命令」的后面是按型号准备的清单，加上一个明确写成只读的对照脚本。我跑通的是对照，不是清理。581 是这次 `match.py` 数到的清单数量。
