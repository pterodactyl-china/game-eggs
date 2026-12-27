# 僵尸计划

《僵尸计划》是僵尸生存的终极选择。单人或多人模式：你在抢劫、建造、制作、战斗、耕作和捕鱼，拼命求生。硬核RPG技能、广阔地图、高度可自定义的沙盒以及可爱的教程浣熊，等待着不小心的玩家。那你会怎么死？

## 配置

Project Zomboid 通过将 SaveData 复制到 Temp 文件夹并压缩为 Zip 来创建服务器启动备份，几天后这些文件会变得非常大，以至于你的服务器在启动时会因错误 `java.util.concurrent.ExecutionException: java.io.IOException: No space left on device` 而失败。

通过 `BackupsOnStart=false` 在 Project Zomboid 服务器设置中禁用备份，或者在 wings config.yml配置文件中增加 `tmpfs_size`。

## 服务器端口

Project Zomboid 需要一个 端口 用于游戏数据，一个 端口 用于 Steam。

```log
> *** SERVER STARTED ****.
> *** Steam is enabled.
> Server is listening on port 16261 (for Steam connection) and port 16262 (for UDPRakNet connection).
> Clients should use 16261 port for connections.
```

|端口 |默认 |
|-------------|---------|
|默认端口 |16261 |
|UDPPort |16262 |
