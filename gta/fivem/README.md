# FiveM

## 支持的架构

FiveM**仅**支持**amd64**。**arm64** 不支持**（类似 Oracle 免费云）


## 关于 Pteroadactyl 对 FiveM 的支持说明

Pterodactyl 将不会为 FiveM 提供支持你可以自由运行 FiveM 服务器，但 Pterodactyl Discord 将不提供任何支持，详情请查看下方 Discord 公告。

如果你打算运行 FiveM 服务器，值得一读
[Pterodactyl Discord Announcement](https://discord.com/channels/122900397965705216/124919575534895105/869733533495746560)

## 来自 [FiveM](https://fivem.net/) 网站

FiveM是《侠盗猎车手V》的修改版，让你可以在自定义专用服务器上进行多人游戏。

## 通知

目前脚本可以从 builds 站点获取版本。

`FIVEM_VERSION` 变量。

* 默认为 `latest`，这是最新推荐的
* 可以设置为特定版本，例如 `2431-350dd7bd5c0176216c38625ad5b1108ead44674d`。

只有当他们开启DDoS防护时，`DOWNLOAD_URL`才需要使用。变量需要指向一个 `fx.tar.xz` 文件，因为我懒得更新整个脚本。

## txAdmin

txAdmin 现在默认支持并禁用。你把 `TXADMIN_ENABLED` 设置为 `1` 才能启用它。

对预设的最后一次更新会将服务器更改为使用 txadmin 来运行。第一次启动时，它会打印一个密钥，用于登录 txadmin 面板。
> [!警告]
> ### 你的服务器在通过 txadmin 启动之前不会上线

最新更新后，见 [txAdmin Github](https://github.com/citizenfx/txAdmin/blob/master/docs/env-config.md)，有些地方发生了变化。
目前补充如下：
- TXHOST_TXA_PORT（管理员可更改数值）
- TXHOST_GAME_NAME（管理员可更改数值）
- TXHOST_DATA_PATH（硬编码为 /home/container/txData）
> [!注]
> 这个预设也可以用于 REDM（Same Framework/Artifact build/TxAdmin）。
>  
> 在使用预设进行 REDM 时，将游戏名的值更改为 redm。
> [!警告]
> 需要重新安装以将正确的值写入文件以保证正常工作
> 
> （如果你更改游戏名称，第一次安装后请使用 fivem <-> redm！）

## 服务器端口

以表格格式运行服务器所需的端口。

|端口 |默认 |
|---------|---------|
|游戏 |30110 |
|游戏+1 |30120 |
|txAdmin |40120 |
