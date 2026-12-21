# 黄昏之歌（たそがれのうた）简体中文补丁 V1.00

[下载 V1.00 安装包](https://github.com/bluephoenix-cloud/Tasogare-Chinese-Patch/releases/download/v1.00/Tasogare-zhCN-v1.00.zip)　·　[SHA-256 校验文件](https://github.com/bluephoenix-cloud/Tasogare-Chinese-Patch/releases/download/v1.00/Tasogare-zhCN-v1.00.zip.sha256)　·　[Steam 商店](https://store.steampowered.com/app/4160000/)

适用于《たそがれのうた》Steam Windows 日文原版（App ID 4160000，Build 21618743）。本补丁不包含游戏本体。

## 本版内容

- 汉化剧情对白、选项、日记、物品说明、菜单和存读档提示。克蕾的两张示意图使用手写中文。
- 使用霞鹜文楷 Light，调整部分对话框布局，为游戏指定独立的 NW.js 资料目录。
- 保留原作的剧情留白和部分刻意错乱的文字。姓名注音、部分背景标语和装饰小字保留原貌。未改动原版音频。

## 安装与恢复

1. 退出游戏，完整解压 ZIP。日文原版可直接安装，无需其他补丁。
2. 运行“黄昏之歌 简体中文V1.00.exe”。确认检测到的目录包含 Game.exe 和 www。若未识别，可点击“浏览…”或粘贴游戏根目录。
3. 点击“检查状态”，确认版本匹配后点击“安装 / 升级”。安装完成后再检查一次，确认文件校验通过，再从 Steam 启动游戏。
4. 保留游戏目录中的 .tasogare-P050 备份文件夹。需要恢复时，退出游戏，重新打开安装器并选择相同目录，点击“恢复原版”。

## 汉化范围与验证

覆盖剧情对话、物品栏、角色介绍、大部分包含文字内容的图片等，游戏使用GPT 6.3 Astra进行翻译和润色，本人与好友jackie36cn已对游戏进行了人工校对和实机测试。

## 实机截图

![柑蕗在卧室的独白](screenshots/20261221100246_1.jpg)

![柑蕗的角色资料](screenshots/20261221100314_1.jpg)

![酒吧里的对话](screenshots/20261221100401_1.jpg)

![与人偶的对话](screenshots/20261221100412_1.jpg)

![物品栏中的磁带说明](screenshots/20261221100614_1.jpg)

![克蕾讲解记忆世界与现实世界](screenshots/20261221101150_1.jpg)

## 文件校验

在下载目录打开 PowerShell，运行 `Get-FileHash ./Tasogare-zhCN-v1.00.zip -Algorithm SHA256`，将结果与校验文件中的值比对。

## 版权与免责声明

1. 本补丁仅供学习与交流使用，不得用于任何商业用途，请在已购买正版游戏的前提下使用。
2. 游戏文本及资源的版权归开发者/发行商所有；中文译文采用 CC BY-NC-SA 4.0（署名-非商业性使用-相同方式共享 4.0 国际）；字体使用霞鹜文楷 Light（LXGW WenKai Light），遵循 SIL Open Font License 1.1。如有侵权，请联系移除。
3. 本汉化包为非官方汉化程序，对于使用汉化包而造成的任何损失，本人不负任何责任。
4. 您肯定已经详细阅读并已理解本协议，并同意严格遵守免责声明的各条款和条件。如不同意，请勿使用。

[译文许可全文](https://creativecommons.org/licenses/by-nc-sa/4.0/)　·　字体许可见安装包内的 OFL.txt。
