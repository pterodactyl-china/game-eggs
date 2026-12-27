# FotressCraft Evolved

《FortressCraft Evolved》融合了体素地形、塔防、制作、物流、探索、战斗和流水线等元素，独具特色。玩家一开始会在一个奇异的外星世界坠落，只剩下寥寥几台起始机器。

[Steam Page](https://store.steampowered.com/app/254200/FortressCraft_Evolved/)

 ### 作者与撰稿人
|姓名 |GitHub 个人资料 |
| ------------- |-------------|
|  脑头 |https://github.com/brainshead |

## 服务器端口

FotressCraft Evolved 最多需要 2 个端口

|端口 |默认 |
|---------|---------------|
|游戏 |27000 |
|RCON |27001 |

这可以更改为任何端口。

## 安装说明

|要求 |内存|存储 |CPU |网络|
|---------------------|-------|---------|-------|-----------|
|极简 |8 GB |10GB |不错的四核CPU（3.2GHz+）|每个客户端1-2Mbit/s是一个大致参考|
|推荐 |8+ GB |20GB+（SSD）|  | |

## 设定

大多数设置可以通过面板变量设置完成。

世界保存在以下位置：.config/unity3d/ProjectorGames/FortressCraft/Worlds

## 模组制作

从[Steam Source](https://steamcommunity.com/sharedfiles/filedetails/?id=788739671)复制

一如既往，在你开始玩弄游戏文件之前，先把服务器干净地关掉。

以下几行是从“FortressCraft Evolved Modding API.pdf”中复制（略作删减），该模块可在FortressCraft安装目录的“...\SteamApps\common\FortressCraft\64\Default”中找到（或..\32\..当你在32位模式下玩的时候）。
（参见第3-4章（专注4.1））

首先把你的模组送到电脑上。
在创意工坊里订阅它/他们，然后等待下载完成。

你会在“...\Steam\steamapps\workshop\content\254200\WorkshopID”目录中找到这些模组。

前往存放世界等内容的Directroy树。
（摘自ModAPI.pdf）
前往

Linux：`/home/<user_name>/.config/unity3d/ProjectorGames/FortressCraft/`

Windows：`C:\Users\USERNAME\AppData\Local\ProjectorGames\FortressCraft\`

并创建一个名为 WorkshopMods 的新目录。

然后用你最喜欢的方法1：1复制文件到那边（我建议先压缩，用FTP传输，然后在这个文件夹里重新解压）。

现在在FCE里打开你世界的本地版本，配置你想使用的模组。从你的世界安全目录获取“modsettings.xml”，然后上传到服务器上的世界（和本地一样的位置）。
确保你在服务器上也下载了 modsettings.crc、modsettings.bak 和 modsettings.bak.crc。FCE 会尝试修复被更改的文件（它使用了 CRC 来进行修复）。或者，删除服务器上刚提到的文件，这样你只剩下modsettings.xml。


启动你的服务器，选择你在世界中激活的模组，加入并尽情享受你的新内容。
