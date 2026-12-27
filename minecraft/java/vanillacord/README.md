# VanillaCord

一个为原版服务器提供与 BungeeCord ip_forward设置兼容的补丁。

它使用了已经更新为现代 Minecraft 更新的 VanillaCord 的 [ME1312's fork](https://github.com/ME1312/VanillaCord)。

## 注释

如果你设置了 Spigot、Paper 或其他带有 BungeeCord IP 转发功能的服务器，你可能知道必须将 online-mode 设置为 false。由于 VanillaCord 的工作方式，这对这个预设来说没必要，你可以（而且应该）保持在线模式为真。

## 服务器端口

Minecraft 服务器需要一个端口才能访问（默认端口 25565），但插件可能需要额外的端口才能为服务器启用。

|端口 |默认 |
|-------|---------|
|游戏 |25565 |
