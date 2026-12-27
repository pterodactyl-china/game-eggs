# 沉没之地


### 作者与撰稿人
|姓名 |GitHub 个人资料 |
| ------------- |-------------|
|Brainshead |https://github.com/brainshead |

## [Documentation](https://www.sunkenlandgame.com/post/dedicated-server-user-manual)
> [!注]
> 最新文档也可以在安装服务器时在您的容器根目录中找到。

《沉没之地》是一款以水世界为主题的生存游戏。探索沉没的城市，建造基地，制作物品，进行贸易，并与海盗作战，在这个饱受饥饿与暴力折磨的水生末日世界中艰难求生。

## 安装说明

要正确启动 Sunkenland 专用服务器软件，需要地图。然而，该软件本身并不生成地图。

这个预设包含了通过游戏创建的默认地图。如果用户想要不同的地图，必须通过 Sunkenland 创建地图，然后手动导入服务器。

要在 Windows 上找到你的存档文件，请前往以下目录：
`%USERPROFILE%\AppData\LocalLow\Vector3 Studio\Sunkenland\Worlds`

在服务器上，你可以在这里找到这张地图：
`/.wine/drive_c/users/container/AppData/LocalLow/Vector3 Studio/Sunkenland/Worlds`

在这里你还能找到AdminSteamIDs.txt和BanSteamIDs.txt

在Steam里逐行输入用户ID，要么是管理员，要么是封禁用户。


> [!注意]
> **记得**如果你上传新世界到服务器，一定要更改 `WORLD_GUID` 变量！否则启动时服务器会崩溃。

## 安装/系统要求
<!--Make changes to reflect the server minimum/recommended hardware specs-->
| |最低限度 |推荐 |
|---------|---------|---------|
|游戏所有权 |*服务器可在不使用的情况下启动* |*游戏需要用于创建自定义地图* |
|RAM |4 GB+ |8 GB+ |
|存储 |5 GB+ |20 GB+ |
|CPU |双核，单核性能优（≥3.0 GHz，现代架构）|4核，具备高 IPC 和加速频率（≥3.5–4.5 GHz;优先采用现代架构）|

> [!重要]
>  Sunkenland 专用服务器基于 Unity 构建，主要采用单线程，而 wine 也有开销。
> CPU 时钟频率和 IPC 远比总核心数重要得多。
> 服务器模拟（世界、物理、人工智能）主要运行在一个主线程上
> 额外的核心带来的效益有限
## 服务器端口

以表格格式运行服务器所需的端口。

|端口 |默认 |
|---------|---------|
|游戏移植版 |25000 |


 ### 注释
 > [!注]
> - 没有严格的“服务器名称”变量。它和世界/地图名称有关。安装脚本会被修改，将文件夹重命名为用户设置的 `SERVER_NAME`。
> - 当你想更改服务器名称时，需要重新安装，才能让脚本执行世界名称的重命名。
