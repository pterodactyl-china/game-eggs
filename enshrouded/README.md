# 被包围

### 游戏简介

《Enshrouded》是一款以生存、制作和动作角色扮演为核心的战斗游戏，背景设定在一个广袤的体素大陆上。当你穿越开放世界的群山与沙漠时，你可以自由选择自己的道路，塑造你的命运。

点燃火焰的古老力量，拼凑出表面下展开的故事碎片。

### 有用链接

- 主页：https://enshrouded.com/
- Steam：https://store.steampowered.com/app/1203620/Enshrouded/
- 维基：https://enshrouded.wiki.gg/wiki/Enshrouded_Wiki
- Discord：https://discord.gg/enshrouded

### 作者与撰稿人
|姓名 |GitHub 个人资料 |请我喝杯咖啡 |
| ------------- |-------------|-------------|
| Red-Banana-官方 |https://github.com/Red-Banana-Official |/ |
|Vapok |https://github.com/Vapok |https://www.buymeacoffee.com/vapok |
|QuintenQVD0 |https://github.com/QuintenQVD0 |/ |
|gOOvER |https://github.com/gOOvER |https://ko-fi.com/B0B351D0Q |

### 服务器端口

默认情况下，Enshrouded 需要 1 个端口。

|端口 |默认 |
|---------|---------------|
|游戏/查询 |    15637 |

## 配置

### **服务器配置存储在哪里？**
封装专用服务器配置存储在 `enshrouded_server.json`，由该预设自动管理。

与其手动编辑此文件，**你可以直接在 Pterodactyl 面板中使用环境变量**设置大部分关键值。

---

### **如何配置服务器**
**大多数设置都可以通过 Pterodactyl 的环境变量进行修改。**
进入你的 **Pterodactyl 面板→服务器设置**，在那里你可以编辑：
- **服务器名称(`SRV_NAME`)** – 玩家将在服务器列表中看到的名称。
- **用户组密码**：
  - **管理员组 (`SRV_PW`)** – 授予管理员权限。
  - **好友组(`SRV_PW2`)** – 授予减少的管理员权限。
  - **访客组(`SRV_PW3`)** – 用户的一般访问权限。
  - **访客组(`SRV_PW4`)**——访客访问极限。
- **最大玩家人数(`MAX_PLAYERS`)** – 玩家名额数（1-16）。

其他设置，比如**游戏设置、IP绑定和日志位置**，仍然在`enshrouded_server.json`中管理

---

### **默认配置文件(`enshrouded_server.json`)**
首次启动时，服务器将生成以下结构：

```json
{
    "enableTextChat": false,
    "enableVoiceChat": false,
    "gameSettings": {
        "aggroPoolAmount": "Normal",
        "bossDamageFactor": 1,
        "bossHealthFactor": 1,
        "dayTimeDuration": 1800000000000,
        "enableDurability": true,
        "enableGliderTurbulences": true,
        "enableStarvingDebuff": false,
        "enemyDamageFactor": 1,
        "enemyHealthFactor": 1,
        "enemyPerceptionRangeFactor": 1,
        "enemyStaminaFactor": 1,
        "experienceCombatFactor": 1,
        "experienceExplorationQuestsFactor": 1,
        "experienceMiningFactor": 1,
        "factoryProductionSpeedFactor": 1,
        "foodBuffDurationFactor": 1,
        "fromHungerToStarving": 600000000000,
        "miningDamageFactor": 1,
        "nightTimeDuration": 720000000000,
        "pacifyAllEnemies": false,
        "perkCostFactor": 1,
        "perkUpgradeRecyclingFactor": 0.5,
        "plantGrowthSpeedFactor": 1,
        "playerBodyHeatFactor": 1,
        "playerHealthFactor": 1,
        "playerManaFactor": 1,
        "playerStaminaFactor": 1,
        "randomSpawnerAmount": "Normal",
        "resourceDropStackAmountFactor": 1,
        "shroudTimeFactor": 1,
        "tamingStartleRepercussion": "LoseSomeProgress",
        "threatBonus": 1,
        "tombstoneMode": "AddBackpackMaterials",
        "weatherFrequency": "Normal",
        "playerDivingTimeFactor": 1,
        "fishingDifficulty": "Normal",
        "curseModifier": "Normal"
    },
    "gameSettingsPreset": "Default",
    "ip": "0.0.0.0",
    "logDirectory": "./logs",
    "name": "My Enshrouded Server",
    "queryPort": 15637,
    "saveDirectory": "./savegame",
    "slotCount": 16,
    "tags": [],
    "userGroups": [
        {
            "canAccessInventories": true,
            "canEditBase": true,
            "canExtendBase": true,
            "canKickBan": true,
            "canEditWorld": true,
            "name": "Admin",
            "password": "ChangeMe1",
            "reservedSlots": 0
        },
        {
            "canAccessInventories": true,
            "canEditBase": true,
            "canExtendBase": true,
            "canKickBan": false,
            "canEditWorld": true,
            "name": "Friend",
            "password": "ChangeMe2",
            "reservedSlots": 1
        },
        {
            "canAccessInventories": false,
            "canEditBase": false,
            "canExtendBase": false,
            "canKickBan": false,
            "canEditWorld": false,
            "name": "Guest",
            "password": "ChangeMe3",
            "reservedSlots": 3
        },
        {
            "canAccessInventories": false,
            "canEditBase": false,
            "canExtendBase": false,
            "canKickBan": false,
            "canEditWorld": false,
            "name": "Visitor",
            "password": "ChangeMe4",
            "reservedSlots": 0
        }
    ],
    "bannedAccounts": [],
    "voiceChatMode": "Proximity"
}
```

### 安装/系统要求

|          |推荐 |额外信息 |
|-----------|--------------|-------------|
|处理器 |近期的x86/64（AMD/Intel）处理器。|服务器至少需要4个核心。|
|内存 |4-6 GB |
|存储 | 30 GB（或更多，视存档大小或频率而定）|

### 服务器在服务器列表中没有显示？

服务器未显示在服务器列表中这一事实是一个已知问题。

作为一个变通方法，你可以在 Steam 服务器浏览器里通过 IP：queryport 把服务器添加为收藏。
这样服务器应该会在游戏内服务器列表的最前面
