# tModLoader

## 来自他们的 [GitHub](https://github.com/tModLoader/tModLoader)

tModLoader 本质上是一个模组，提供一种无需直接操作 Terraria 源代码即可加载自己模组的方式。这意味着你可以轻松制作与他人模组兼容的模组，省去反编译和重编译Terraria.exe的麻烦，也免于去理解《泰拉瑞亚》源代码中那些晦涩“复杂”的细节。它专为 Terraria 1.3+ 设计。

## 安装说明

由于速率限制，面板上的主机无法跟上游戏主机的进度，构建完成后面板控制台可能还没显示。重新加载控制台会加载到日志的最新部分。

## 最低内存警告

你可能需要给服务器分配至少768 MB的内存，因为它第一次启动时生成世界大约会占用650 MB。

## 服务器端口

tModloader 和 Terraria 一样，只需要一个端口就能运行。默认值为 7777

|端口 |默认 |
|---------|---------|
|游戏 |7777 |

### 插件可能需要向服务器添加端口。

## 额外信息

如果你想在控制台下载模组，必须更改启动命令。

新创业公司：
`./tModLoaderServer -ip 0.0.0.0 -port ${SERVER_PORT} -maxplayers ${MAX_PLAYERS} -savedirectory ~/ -tmlsavedirectory ~/saves -modpath ~/mods`

这样会移除自动创建功能，从而允许你下载模组并生成世界。
之后，你可以用正确的世界名把它改回来，这样就能自动启动。Word 名称在配置面板中设置。