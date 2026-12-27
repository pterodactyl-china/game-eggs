# CurseForge 模组包通用服务端

## 这是一个适用于 CurseForge 模组包的通用预设

你需要给它一个模组包项目ID。例如，[All the Mods 8 - ATM8](https://www.curseforge.com/minecraft/modpacks/all-the-mods-8) 的项目 ID 是 `520914`。
这可以在modpack页面右侧边栏的`About Project`部分找到。

您也可以选择性地指定文件 ID。如果未指定文件 ID，将使用最新版本。
例如，[All the Mods 8 - ATM8](https://www.curseforge.com/minecraft/modpacks/all-the-mods-8) 版本 `1.0.17` 的服务器包文件 ID 就是 `4504876`。
你可以在模组包页面上找到，只需点击想要的文件，复制URL末尾的id（`/files/`后的编号）。

脚本会自动根据模组包设置 Forge、NeoForge、Fabric 或 Quilt 等。

你*必须*指定一个 CurseForge API 密钥。
你可以拿到一个 API 密钥 [here](https://console.curseforge.com/)

## 服务器端口

Minecraft 服务器需要一个端口才能访问（默认端口 25565），但插件可能需要额外的端口才能为服务器启用。

|端口 |默认 |
|-------|---------|
|游戏 |25565 |