# 朗文特
Longvinter 是一款多人、第三人称沙盒游戏，包含制作、农耕、建造、交易和 PVP 等功能。
___

### 服务器端口

- 默认服务器端口如下所示，但这三个端口都可以自由更改。
- **注意：** 查询端口目前似乎完全没有被使用（至少在 linux 服务器上是这样）。

|端口 |默认 |
|---------|---------|
|**游戏（Pterodactyl主端口）** |7777 （UDP） |
|查询 |27015（UDP/TCP）|
|查询 +1 |27016（UDP/TCP）|

___

### 安装/系统要求

| |最低 |
|---------|---------|
|RAM |2048 MiB |
|存储 |2 GB |

___

### 已知错误/警告

您在控制台中看到的以下错误或警告可以安全忽略：

```log
[2022.05.15-00.07.35:353][508]LogEOS: Error: UpdateSession: 
Successfully updated session 'Test' with ID '18exxxxxxxxxxxxxxxxxxxxxxxxxxxxx'
```

↑ 此错误会定期显示，但不会影响服务器功能。开发者仓库中已经存在一个 [open issue](https://github.com/Uuvana-Studios/longvinter-linux-server/issues/40)。