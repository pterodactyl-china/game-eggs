# 逃离塔科夫

# 单人塔科夫服务器

## 服务器安装后

运行一次服务器，生成合作模组所需的配置文件，然后用外部 IPv4 在 `/home/container/user/mods/SITCoop/config` 里编辑 `coopConfig.json`。

## 用于连接服务器的客户端

[Stay in Tarkov](https://github.com/stayintarkov/StayInTarkov.Client)

一个为配合SIT使用而设计的逃离塔科夫BepInEx模块。Aki服务器模组，最终目标是“离线”合作

安装 SIT 客户端的方法如下：
- 从官方启动器安装在线版《逃离塔科夫》游戏。
- 从仓库安装 [SIT Manager](https://github.com/stayintarkov/SIT.Manager.avalonia)。
- 之后，按照这里的说明操作 [`SIT Manager Method`](https://docs.stayintarkov.com/en/install.html#)。


## 服务器端口

以表格格式运行服务器所需的端口。

|端口 |默认 |
|----------------------|---------|
|游戏 |6969 |
|SIT Mod Websocket |6970 |
|Nat Helper WebSocket |6971 |

## 服务器组件

基于 [SIT.Docker](https://github.com/stayintarkov/SIT.Docker) 的安装脚本。

[SPT-AKI Server](https://dev.sp-tarkov.com/SPT-AKI/Server) 

SPT 是《逃离塔科夫》的一个模组框架。

[SIT.Aki-Server-Mod](https://github.com/stayintarkov/SIT.Aki-Server-Mod)

一个与 SPT-Aki 服务器配合使用、允许合作模块与 SPT-Aki 服务器通信的 SPT-Aki 模组。
