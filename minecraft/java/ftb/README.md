# FTB Modpack

一个通用服务，用来从 api.feed-the-beast.com 中提取 FTB 模组包。
通过该服务安装服务器有两种方式。
第一种方法只需要你知道模组包的名称和（可选）版本。
第二种方法需要你知道 modpack 的 ID，以及（可选）api 里的版本。

## 方法一（推荐）

- FTB_SEARCH_TERM：要查询的模组包名称必须至少为3个字符。
  例如：对于FTB：你会做“互动”。
- FTB_VERSION_STRING：您想安装的字符串版本。请留空以安装最新稳定版本。
  例如：对于FTB： Interactions 2.0.2，你就写“2.0.2”。

## 方法二

- FTB_MODPACK_ID：指向api中mod包的ID。
  例如：对于FTB：交互，ID 会是“5”。`https://api.feed-the-beast.com/v1/modpacks/public/modpack/5`
- FTB_MODPACK_VERSION_ID：api 里的版本 ID。请留空以安装最新稳定版本。
  例如：FTB： Interactions 2.0.2 的 id 是“86”。`https://api.feed-the-beast.com/v1/modpacks/public/modpack/5/86`

**注意**
**并非所有FTB包都附带server.properties文件，因此server.properties文件
首次启动时可能无法获得正确的IP地址和端口更新。
请在首次启动后重启服务器以修复此问题。**

## Neoforged
如果你在使用 neoforge 包时遇到困难，务必选择最新的 java。

## 服务器端口

Minecraft 服务器需要一个端口才能访问（默认端口 25565），但插件可能需要额外的端口才能为服务器启用。

|端口 |默认 |
|-------|---------|
|游戏 |25565 |
