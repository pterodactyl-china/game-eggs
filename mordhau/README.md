# Mordhau（中世纪战场）

Steam 描述
MORDHAU 是一款中世纪第一人称和第三人称多人杀人游戏。在一个虚构但真实的世界里，你将以雇佣兵身份进入一个最多可容纳64人的激烈战场，体验残酷而令人满足的近战战斗，让你一次又一次回来。

## 版本

### 原版

标准 linux mordhau 服务器

### Wine

运行在 Wine 中的服务器的 windows 版本。
这支持一些不适用于服务器 linux 版本的模组。
对服务器的资源消耗比 linux 版本更多。

## 服务器端口

Mordhau需要3个端口

|端口 |默认 |
|---------|---------------|
|游戏 |7777 |
|查询 |27015 |
|Beacon |15000 |

## 地图旋转 / 更改配置

这篇 [thread](https://mordhau.com/forum/topic/10348/dedicated-server-hosting-guide-linux/?page=1) 里有很多有用的信息
你需要先运行服务器一次，之后 Mordhau/Saved/Config/LinuxServer 文件夹才可用

## 默认映射变量

默认情况下，游戏始终以相同的地图和模式开始。 更改此变量以根据您选择的地图和模式启动服务器。例如，Grad/HRD_Grad 或 TaigaMap/FL_Taiga

地图类型
HRD = 囤积
SKM = 小规模战斗
FL = 前线
FFA = 死亡竞赛
BR = 大逃杀
TDM = 团队死亡竞赛

每个地图的有效类型

毕业/
HRD_Grad
BR_Grad
FFA_Grad
FL_Grad
SKM_Grad

违禁品/
FFA_Contraband
SKM_Contraband
TDM_Contraband

决斗营/
FFA_Camp
FL_Camp
HRD_Camp
SKM_Camp
TDM_Camp_64
TDM_Camp

MaxMap/
FFA_MountainPeak
FL_MountainPeak
HRD_MountainPeak
SKM_MountainPeak
TDM_MountainPeak
