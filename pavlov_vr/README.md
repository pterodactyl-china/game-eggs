# 巴甫洛夫虚拟现实

Pavlov VR 是一款以 VR 形式进行的多人射击游戏，重点关注社区功能。真实的换弹功能和快节奏的战斗是核心体验的一部分。

## 推荐服务器设置

### 最小内存

这台服务器运行大约需要 2048M 才能运行。3.2 GHz 核心将支持大约 24 名玩家。由于 Pavlov VR 采用单线程，更高的时钟频率意味着更高的性能。

### 同一主机上的多台服务器

如果你运行多台服务器并设置了额外端口（参见 [Running multiple servers](http://wiki.pavlov-vr.com/index.php?title=Dedicated_server#Running_multiple_servers_on_one_host)），那么你需要允许访问定义端口以及更高 400 端口的访问。所以如果你用 7000 作为端口，那么 UDP 7000 和 7400 也必须开启。

### API 密钥

为了让你的服务器出现在服务器列表中，现在要求 vankrupt 必须有 ApiKey 发放。这是为了防止针对主服务器的 DOS 攻击

通过登录 [here](https://pavlov-ms.vankrupt.com/servers/v1/key) 并使用手机号码获取密钥来获取短信（注意，该系统曾被报告为非美国手机发送过故障。在这种情况下，私信你的手机并索要密钥）。


### Steam 研讨会

从 Steam 工作坊下载大地图时，确保你的节点分配了足够的内存，以存储地图文件到它的 tmpfs 里！这需要您修改 wings 配置，以提高 tmpfs_size 值。

此外，由于Pavlov将工作坊地图存储在临时目录中的方式，唯一能持久保存工作坊地图的方法就是为/tmp/workshop创建一个坐骑。如需坐骑方面的帮助，请访问以下链接 - [Using Mounts Pterodactyl](https://pterodactyl.io/guides/mounts.html)

如需更多帮助，请参见以下内容 - [Dedicated Server Wiki](http://wiki.pavlov-vr.com/index.php?title=Dedicated_server)

## 服务器端口

|端口 |默认 |
|-------|---------|
|游戏 | 7777 |
|游戏 | 8177 |
|RCON |8188 |
