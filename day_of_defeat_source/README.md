# 失败之日：来源

《Day of Defeat： Source》是Valve基于Source引擎打造的团队式二战多人射击游戏。

## 安装

原生的 Linux 专用服务器以 Steam 应用 ID `232290` 的形式分发，并通过匿名 SteamCMD 安装。预设使用了 Debian 安装程序和源代码运行时镜像的 Ptero-预设版本。

## 配置

主要服务器配置为 `dod/cfg/server.cfg`。预设在首次安装时会创建此文件，并让 Pterodactyl 管理服务器名称、加入密码和 RCON 密码。重新安装时现有配置会被保留。

默认启动映射为 `dod_anzio`。SourceTV 通过启动命令被禁用，因此不需要第二次分配。

## 服务器 端口

失败之日：源需要一个Pterodactyl分配。主监听端口通过UDP传输游戏流量和A2S查询;源 RCON 在相同的 端口 号上使用 TCP。

|目的 |默认 |协议 |分配 |
|---------|---------|----------|------------|
|游戏 / A2S 查询 |27015 |UDP |主学 |
|RCON |27015 |TCP |主学 |

无需单独的 query-端口 变量或分配。

## 链接

- [Steam store page](https://store.steampowered.com/app/300/Day_of_Defeat_Source/)
- [Valve dedicated server list](https://developer.valvesoftware.com/wiki/Dedicated_Servers_List)
- [Valve Source server query protocol](https://developer.valvesoftware.com/wiki/Source_Server_Queries)
