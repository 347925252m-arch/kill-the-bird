# Windows 安装与使用

[中文主页](../README.md) · [English setup](../README.en.md#windows) · [版本说明](https://github.com/347925252m-arch/kill-the-bird/releases/tag/windows-v0.2.7)

**[下载 v0.2.7 离线安装包](https://github.com/347925252m-arch/kill-the-bird/releases/download/windows-v0.2.7/Kill-the-Bird-Windows-x64-v0.2.7-Setup.exe)**（Windows 10 / 11 x64，约 172 MiB）

安装包包含运行环境、离线词库和识别引擎。测试版安装器未签名，请从本项目的 GitHub Releases 下载。[核对安装包 SHA-256](#sha-256)

## 第一次使用

1. 如果旧版还在运行，先从系统托盘退出。运行下载的 `Kill-the-Bird-Windows-x64-v0.2.7-Setup.exe`，选择是否创建桌面快捷方式，点击「开始安装」。
2. 点击「立即打开」。应用窗口显示 **字幕英语学习**。进入「内置影院 / SRT」→「试用内置样片」，就能看到第一句 *Can you pick me up at eight?*。
3. 切换到「控制中心」→「屏幕识别」，选择「常用词汇」。播放自己的视频，字幕出现时按 **Ctrl + Alt + S**。框住整行英文或中英双语字幕，上下留一点空白。

想把 *pick me up* 当作一个短语来学，可以留意 *pick* 和 *up* 的下划线。它们隔着 *me*，却用同一种颜色，对应中文的「接」。

## 快捷键

| 想做什么 | 默认操作 |
| --- | --- |
| 框选或重新框选字幕区 | Ctrl + Alt + S |
| 暂停或继续识别 | Ctrl + Alt + P |
| 保留选区，重置识别状态 | Ctrl + Alt + R |
| 暂时显示原译 | 按住 H，松开恢复 |
| 打开单词本 | Ctrl + Alt + W |

可在「设置」→「全局快捷键」中修改组合键。

## 选择词库和提示方式

| 学习目标 | 推荐选择 |
| --- | --- |
| 跟着剧情学表达 | 常用词汇、影视语块 |
| 准备考试 | 四级核心、六级核心、雅思核心、托福核心 |
| 练习会议和工作用语 | 职场商务 |
| 扩大标注范围 | 综合增强 |
| 只练自己选的词 | 仅我的生词本 |

要导入个人词库，请在「设置」中选择「导入个人词库」。支持 TXT、CSV、TSV 和 JSON。随字幕自动收录的词不会扩大当前标注范围。

刚开始可以选「仅画线」。改成「逐渐遮挡」后，默认第 4 次遮住中文，第 6 次同时遮住中英文。可以在[设置](../assets/windows-settings.png)里调整轮次、颜色和线宽。

单词本可按熟悉度筛选，按最近遇到或命中次数排序。点击「模糊」「熟悉」或「完全理解」可手动标记，再点同一选项恢复自动判断。到「复习与进度」查看复习卡片和学习报告。

![单词本显示词义、原句、命中次数和熟悉度](../assets/windows-wordbook.png)

## 常见问题

**预览黑屏或识别不全怎么办？** 确认选对了显示器和简繁体语言，切换到「兼容截图」，再按 Ctrl + Alt + S 重新框选。如果本地视频有单独的字幕文件，可以在内置影院导入 SRT 或 VTT。

**识别出了句子，为什么没有画线？** 先看实时预览的文字是否正确。如果文字完整，试着把词库切换到「综合增强」。双语字幕需要能定位对应译文，一句话最多标注两个目标。遇到漏标可[提交一个例句](https://github.com/347925252m-arch/kill-the-bird/issues/new?template=subtitle-report.md)。

**更新或卸载会影响记录吗？** 本版沿用 Windows v0.2.4 至 v0.2.6 的本机学习数据库。程序安装在 `%LOCALAPPDATA%\Programs\Kill the Bird\0.2.7`。安装器不会覆盖已存在的同名目录。卸载时，先从托盘退出，再删除这个版本目录和对应的桌面快捷方式。学习记录另存于用户数据目录。

## SHA-256

在下载目录中打开 PowerShell，运行以下命令，将结果与下方校验值对照。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Kill-the-Bird-Windows-x64-v0.2.7-Setup.exe"
```

```text
740e8f42b105bb707fab99739a1ac675762e45a46ff1637d1eca80a17d14f434
```
