# 灵魂面具

### 游戏简介

 在逃离一场致命的祭祀仪式时，你在旅途中发现了一个古老的神秘面具。这面具蕴含着强大的知识，正在改变你所熟悉的世界。直面大自然的严酷挑战，生存下来，号召追随者，建立属于你的部落。探索并揭开这张神秘面具背后的真相。

### 有用链接

Steam：https://store.steampowered.com/app/2646460/Soulmask/

### 作者与撰稿人
|姓名 |GitHub 个人资料 |请我喝杯咖啡 |
| ------------- |-------------|-------------|
|QuintenQVD0 |https://github.com/QuintenQVD0 |[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/J3J2HGECS) |


### 服务器端口

Soulmask 需要最多 4 个接口。你可以选择所有你想要的端口。

|端口 |默认 |
|--------- |---------------|
|游戏 |    7777 |
|查询 |    27015 |
|EchoPort |  18888 |
|ClusterPort|2000 |

## 重要服务器文件位置
|文件 |路径 |
|--------------|-----------|
|世界救援 |WS\Saved\Worlds\Dedicated\（selectedmap）\world.db|
|服务器配置 |WS\Saved\Config\LinuxServer\ |
|游戏设置|WS\Saved\Gameplaysettings\GameXishu.json|
|服务器日志 |WS\已保存\日志|
|备份 |WS\Saved\Worlds\Dedicated\（selectedmap\backup|

## 特别说明

- 单个游戏进程至少需要 16GB 内存和 2-4 个 CPU 核心。
- 带宽需求：每个游戏服务器的进出带宽大约是每名玩家 100kbps。
- 游戏包大小约为 1-2GB，运行需要约 20GB 的可用磁盘空间。
- 集群端口：客户端服务器将连接的 TCP 广播端口。此参数的存在将指定该服务器作为集群的主服务器。该端口不应对公众开放，但需要对集群内的服务器开放。任何有该端口访问权限的服务器都可以注册为客户端服务器。

## 模组
- 当你想加入你的模组服务器时，在加入服务器之前，先在主菜单里激活游戏内的模组。
- 添加模组时，请确保没有空格，例如：MODID1、MODID2、MODID3

## 补充信息
更多信息可在 [saraserenity.net](https://saraserenity.net/soulmask/server_cluster_guide.php) 上找到
