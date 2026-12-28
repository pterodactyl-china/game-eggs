# Puck（冰球游戏）
### 游戏简介

跳上你的冰鞋，跳进一款基于物理的冰球游戏。没有规则，没有暂停，只要把冰球送进球门。愿最强的队伍获胜！

### 有用链接

- Steam：https://steamcommunity.com/app/2994020

### 作者与撰稿人
|姓名 |GitHub 个人资料 |请我喝杯咖啡 |
| ------------- |-------------|-------------|
| Red-Banana-官方 |https://github.com/Red-Banana-Official |/ |
|Rai68 |https://github.com/rai68 |https://ko-fi.com/rai68 |

### 服务器端口

默认情况下，Puck需要两个端口。

|端口 |默认 |
|---------|---------------|
|游戏 |    7777 |
|查询 |    7778 |


## 配置

### **服务器配置存储在哪里？**
Puck专用服务器配置存储在`server_configuration.json`中。

与其手动编辑此文件，**你可以直接在 Pterodactyl 面板中使用环境变量**设置大部分关键值。

名称、游戏阶段、模组和管理员列表必须手动编辑。

---

### **默认配置文件(`server_configuration.json`)**
首次启动时，服务器将生成以下结构：

```json
{
  "port": 7777,
  "pingPort": 7778,
  "name": "Pterodactyl Puck Server",
  "maxPlayers": 10,
  "password": "",
  "voip": false,
  "isPublic": true,
  "adminSteamIds": [],
  "reloadBannedSteamIds": false,
  "usePuckBannedSteamIds": true,
  "printMetrics": true,
  "kickTimeout": 300,
  "sleepTimeout": 60,
  "joinMidMatchDelay": 10,
  "targetFrameRate": 120,
  "serverTickRate": 100,
  "clientTickRate": 200,
  "startPaused": false,
  "allowVoting": true,
  "phaseDurationMap": {
    "Warmup": 600,
    "FaceOff": 3,
    "Playing": 300,
    "BlueScore": 5,
    "RedScore": 5,
    "Replay": 10,
    "PeriodOver": 15,
    "GameOver": 15
  },
  "mods": [
    {
      "id": 3493628417,
      "enabled": false,
      "clientRequired": false
    }
  ]
}
```

### 安装/系统要求

|          |推荐 |额外信息 |
|-----------|--------------|-------------|
|处理器 |近期的x86/64（AMD/Intel）处理器。|服务器至少需要 1 个核心。|
|内存 |512 MB |
|存储 | 1 GB |
