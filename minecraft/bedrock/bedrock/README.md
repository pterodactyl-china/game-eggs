# Minecraft 基岩

官方的 Minecraft Bedrock（前身为 Minecraft Pocket Edition）服务器。

这是 mojang 团队发布的 alpha 版本服务器。

### 服务器端口

Bedrock 需要单端口（默认 19132）

|端口 |默认 |
|---------|----------|
|游戏 |19132 |

### 已知问题
另见 [Mojang Issue tracker](https://bugs.mojang.com/projects/BDS/issues/)

* 启动时，服务器会报告正在监听端口19132，但监听的是正确的端口
* 控制台中每条日志行前持续显示 `NO LOG FILE`。
* 服务器聊天未打印到控制台。
* 当你在游戏里设置行动者时，他们不会被保存。

### arm64
* 由于 AMD64 用于 Arm Emulaton，arm64 可能表现不如预期。
