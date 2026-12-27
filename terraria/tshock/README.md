# TShock

TShock 为 Terraria 服务器提供服务器端角色、防作弊和社区管理工具。<https://tshock.co/>

## 来自他们的GitHub

TShock 是一个为 Terraria 服务器和社区打造的工具箱。这个工具箱里塞满了反作弊工具、服务器端角色、群组、权限、物品禁用、大量命令和无限潜力。它是独一无二的。

## 服务器端口

TShock 和 Terraria 一样，只需要一个端口就能运行。默认值为 7777

|端口 |默认 |
|---------|---------|
|游戏 |7777 |

### 插件可能需要向服务器添加端口。

## 额外信息

如果你想在控制台下载模组，必须更改启动命令。

新创业公司：
`mono TerrariaServer.exe -ip 0.0.0.0 -port {{SERVER_PORT}} -maxplayers {{MAX_PLAYERS}}`

这样会移除自动创建功能，从而允许你下载模组并生成世界。
之后，你可以用正确的世界名把它改回来，这样就能自动启动。Word 名称在配置面板中设置。

任何早于 TShock v5 的版本都需要使用旧版预设，而更新版本或 v5 则必须使用普通的 TShock 版本。

## 从 v4 迁移到 v5

If you're upgrading from TShock 4, you swith to the new egg copying the tshock configuration folder over (containing the sqlitedb file as well as the json configuration files, etc) to the new server, and starting the new server that way.