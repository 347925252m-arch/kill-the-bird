# Kill the Bird Windows 版

[下载 v0.2.7 离线安装包](https://github.com/347925252m-arch/kill-the-bird/releases/download/windows-v0.2.7/Kill-the-Bird-Windows-x64-v0.2.7-Setup.exe) · [返回项目主页](../README.md)

适用于 **Windows 10 / 11 x64**。测试版安装器未做代码签名。请从本项目的 GitHub Releases 下载，安装前可核对文件校验值。

## 安装

1. 如果正在使用旧版，先从系统托盘退出。
2. 运行 `Kill-the-Bird-Windows-x64-v0.2.7-Setup.exe`，选择是否创建桌面快捷方式，再点击「开始安装」。
3. 点击「立即打开」。程序名为「字幕英语学习」，安装在 `%LOCALAPPDATA%\Programs\Kill the Bird\0.2.7`。同一目录已存在时，安装器不会覆盖它。
4. 第一次使用可在「内置影院 / SRT」里播放样片。英语定级测试在「设置」中，随时可以做。

本版沿用 Windows v0.2.4 至 v0.2.6 的本机学习数据库。卸载时，请先退出托盘程序，再删除上述版本目录和对应的桌面快捷方式。学习记录另存于用户数据目录，移除程序后仍会保留。

## 识别字幕

| 默认操作 | 快捷键 |
| --- | --- |
| 框选字幕区 | Ctrl + Alt + S |
| 暂停或继续 | Ctrl + Alt + P |
| 重框字幕 | Ctrl + Alt + R |
| 临时显示原译 | 按住 H |
| 打开单词本 | Ctrl + Alt + W |

框选时请给字幕上下留一点空白。遇到黑屏可在控制中心切换「兼容截图」，也可以在内置影院播放本地视频并导入 SRT 或 VTT。

## 选择词库

日常看剧可以先选「常用词汇」，备考时可切换四级、六级、雅思或托福。想同时覆盖影视和商务表达，可以选「综合增强」。也可以在「设置」中导入 TXT、CSV、TSV 或 JSON 个人词库。

单词本可按熟悉度筛选，按最近遇到或命中次数排序。点击「模糊」「熟悉」或「完全理解」可手动标记，再点同一选项恢复自动判断。复习卡片和学习报告在「复习与进度」中。

![Windows 单词本示例](../assets/windows-wordbook.png)

## 文件校验

在下载目录中打开 PowerShell，运行以下命令，将结果与下方 SHA-256 对照。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Kill-the-Bird-Windows-x64-v0.2.7-Setup.exe"
```

```text
740e8f42b105bb707fab99739a1ac675762e45a46ff1637d1eca80a17d14f434
```
