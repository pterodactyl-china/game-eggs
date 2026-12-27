# Modrinth 通用服务端

## 这是一个适用于 Modrinth modpack 的通用预设

你需要给它一个模组包项目ID。例如，[Extreme Optimization!](https://modrinth.com/modpack/extreme-optimization!) 的项目 ID 是 `1oIpaoJo`。
这可以在modpack页面左侧边栏的`Technical information`部分找到。

您也可以选择性地指定版本 ID。如果未指定版本 ID，将使用最新版本。例如，[Extreme Optimization!](https://modrinth.com/modpack/extreme-optimization!) 版本 1.12.2For2.0 的版本 ID 就是 `SyMW2FDv`。你可以在 modpack 页面点击 `Versions` 部分的版本号找到它。

脚本会自动根据模组包设置 Forge、Fabric 或 Quilt。

## 服务器端口

Minecraft 服务器需要一个端口才能访问（默认端口 25565），但插件可能需要额外的端口才能为服务器启用。

|端口 |默认 |
|-------|---------|
|游戏 |25565 |
