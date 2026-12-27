# 幸福工厂（Satisfactory）

### 作者 / 贡献者

<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
    <tr>
        <td align="center">
            <a href="https://github.com/lilkingjr1">
                <img src="https://avatars.githubusercontent.com/u/4533989" width="50px;" alt=""/><br /><sub><b>Red-Thirten</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=lilkingjr1" title="Codes">💻</a>
        </td>
        <td align="center">
            <a href="https://github.com/iamkubi">
                <img src="https://avatars.githubusercontent.com/u/6176191" width="50px;" alt=""/><br /><sub><b>Kubi</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=iamkubi" title="Codes">💻</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=iamkubi" title="Contributor">💡</a>
        </td>
        <td align="center">
            <a href="https://github.com/matthewpi">
                <img src="https://avatars.githubusercontent.com/u/26559841" width="50px;" alt=""/><br /><sub><b>matthewpi</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=matthewpi" title="Codes">💻</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=matthewpi" title="Contributor">💡</a>
        </td>
        <td align="center">
            <a href="https://github.com/Software-Noob">
                <img src="https://avatars.githubusercontent.com/u/10975908" width="50px;" alt=""/><br /><sub><b>Software-Noob</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=Software-Noob" title="Codes">💻</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=Software-Noob" title="Contributor">💡</a>
        </td>
        <td align="center">
            <a href="https://github.com/Zarklord">
                <img src="https://avatars.githubusercontent.com/u/1622280" width="50px;" alt=""/><br /><sub><b>Zarklord</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=Zarklord" title="Codes">💻</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=Zarklord" title="Contributor">💡</a>
        </td>
        <td align="center">
            <a href="https://github.com/AlienXAXS">
                <img src="https://avatars.githubusercontent.com/u/1773445" width="50px;" alt=""/><br /><sub><b>AlienXAXS</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=AlienXAXS" title="Contributor">💡</a>
        </td>
        <td align="center">
            <a href="https://github.com/gOOvER">
                <img src="https://avatars.githubusercontent.com/u/116325?v=4" width="50px;" alt=""/><br /><sub><b>gOOvER</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=gOOvER" title="Codes">💻</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=gOOvER" title="Contributor">💡</a>
        </td>
    </tr>
</table>
<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->

___

### 游戏简介

摘自 Coffee Stain 的 [Website](https://www.satisfactorygame.com/)：
> Satisfactory 是一款第一人称开放世界工厂建造游戏，融合了一点探索和战斗元素。单人或与朋友一起游玩，探索外星球，打造多层工厂，进入传送带天堂！

___

### 预设功能

- 通过 SteamCMD 在启动时自动进行更新检查，并可选择用于修复文件。
- 可配置的最大玩家人数、轮换自动存档次数和客户端连接超时——这些值写入Game.ini / Engine.ini，游戏内服务器管理器不会**公开**。
- Steam 分支 + 分支密码支持，用于切换到实验性或私有构建。
- 可编辑且可靠的消息端口，以避免同一主机上运行的 Satisfactory 服务器之间发生碰撞。启动命令将相同的值连接到 `-ReliablePort`（绑定）和 `-ExternalReliablePort`（在 TLS 握手中公告的）。

> [!注]
> 从 Satisfactory 1.0 开始，大多数影响游戏玩法的设置通过**游戏内服务器管理器**来管理，而不是预设。
> 具体看 [Settings Worth Changing In-Game](#settings-worth-changing-in-game) 了解真正重要的内容，看看 [Server Initialization](#server-initialization) 了解如何认领你的服务器。

___

### 服务器端口

满意的 1.1 和 1.2 需要 **2** 端口。1.0之前的旧信标（15000）和查询（15777）端口已经不再使用——如果指南让你转发这些端口，说明指南已经过时了。

|端口 |默认 |协议 |必填 |注释 |
|------------------------|---------|-----------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------|
|**Primary** |7777 |UDP 和 TCP |**是的** |客户端通过此端口进行连接。UDP承载游戏流量;TCP 携带 TLS 加密的服务器管理器 / HTTPS API。                              |
|**可靠的消息传递** |8888 |TCP |**是的** |可靠的消息端口。Satisfactory 1.1 和 1.2 所必需。                                                                                   |

> [!提示]
> 您的内部端口**必须与外部端口匹配** — Satisfactory 不支持端口转换（例如，您无法转发外部 7778 →内部 7777）。如果您在同一台主机上运行多个 Satisfactory 服务器，请为每个服务器分配其独特的配对，并将两对服务器均不更改转发。

___

### 安装/系统要求

根据[official wiki](https://satisfactory.wiki.gg/wiki/Dedicated_servers#Requirements)：

| |最低限度 |推荐 |
|---------|---------|---------|
|处理器 |x86-64 英特尔（i5-3570 或更高）或 AMD（Ryzen 5 3600 或更高）。不支持 32 位或 ARM。单线程额定 2000+([cpubenchmark.net](https://www.cpubenchmark.net/singleThread.html))。|它明显偏向单核性能而非多核。**如果在Proxmox VE下运行Wings，虚拟机CPU类型必须为`host`——`kvm64`在创建世界或存档时会导致服务器崩溃。** |
|RAM |8 GB |16 GB（尤其适用于4+玩家或大型存档）|
|存储 |8 GB（游戏文件 ~4 GB 外加存档、日志和崩溃转储的余量）|如果你经常自动保存或保留多个旋转插槽，12-15 GB 或更多 |
|网络 |宽带连接。在家托管需要端口转发或VPN。|1-5 Mbit/s 舒适。游戏内的网络*质量*设置对感知延迟的影响比原始带宽更大([details below](#settings-worth-changing-in-game))。|
|主机操作系统 |Debian、Ubuntu 或其他当前主要的 Linux 发行版。|适用于你发行版的最新稳定内核。|
|游戏所有权 |启动服务器时不需要。|为认领并完全初始化服务器所必需（参见 [Server Initialization](#server-initialization)）。|

___

### 服务器初始化

> [!警告]
> 不要使用“加入游戏→直接加入游戏......”为了第一次连接。服务器使用了客户端尚未信任的自签名 TLS 证书;直接连接会触发**“加密令牌丢失”**网络错误。相反：打开**服务器管理器→添加服务器**，输入服务器的IP和端口（默认7777），系统会提示您信任该证书并认领服务器。

要**认领**服务器，拥有游戏的客户端必须通过服务器管理器连接并设置管理员密码。之后可以在游戏内创建新游戏，或者上传已有存档（参见 [Save Files](#save-files)）。

一旦认领，**游戏内服务器管理器**是唯一可以配置以下设置的地方——这些设置*不是*通过预设设置的：

**专用服务器标签页：**
- 服务器名称
- 管理员密码
- 玩家密码保护
- 自动加载会话名称
- 自动暂停（当没有玩家连接时）
- 玩家断开连接时自动保存

**游戏模式标签页：**
- 服务器重启间隔 — *一天中的一个小时*，用于每日自动重启（尽管名称如此;例如将 `06` 设置为每天 06：00 重启）。不是滚动间隔。
- 自动保存间隔（分钟）
- 发送游戏数据（遥测/崩溃报告）给 Coffee Stain
- 网络质量

**天气（1.2+）:** Satisfactory 1.2 在服务器管理器中新增了天气控制。具体菜单仍在1.2.x的热修复中迭代中（其中一个修正了*“专用服务器设置中天气菜单显示错误”*），所以官方列表就是你运行的服务器显示的——更新后首次启动时再检查一次。

> [!注]
> 游戏内服务器管理器界面中有几个设置**不**，必须在其他地方设置：
> - **旋转自动保存数量** — 通过此预设的 `NUM_AUTOSAVES` 变量设置（写入 `Engine.ini`）。
> - **Max Players** — 通过此预设的 `MAX_PLAYERS` 变量设置（写入 `Game.ini`）。服务器管理器不会显示玩家上限控制。
> - **禁用季节性事件** — 仅限CLI启动ARG(`-DisableSeasonalEvents`)。但未被此预设揭露;如果需要，请将标志附加到服务器的启动命令后。

> [!注]
> **在专用服务器上，Tier 0（入门）和Tier 1会被跳过**——玩家直接生成到Tier 2功能中。这是根据 Coffee Stain 的 [1.0 known issues post](https://steamcommunity.com/app/526870/discussions/0/4755326933232852983/) 设计的故意设计。如果你想玩入门教程，先玩本地游戏直到退出第一层，然后把存档上传到专用服务器。

> [!注意]
> 据报道，某些服务器管理器设置（自动保存间隔、服务器重启间隔、发送游戏数据）在服务器重启时会被恢复。这看起来是游戏上游的问题([game-eggs #443](https://github.com/pterodactyl/game-eggs/issues/443))，而不是预设的漏洞——预设不会写入任何游戏内的服务器管理器状态。在游戏内更改设置后，确认下次重启后它们依然存在。

___

### 游戏模式（1.2+）

Satisfactory 1.2 新增了**游戏模式**——每个世界可切换成本倍数（太空电梯交付物、配方零件、能量消耗）、世界随机化（资源节点位置、节点纯度），以及可共享的世界种子。专用服务器完全支持它们。

使用它们前需要了解两件事：

- **仅在新世界创建时设置。** 游戏模式是在*客户端*通过服务器管理器创建新游戏时选择的→新游戏。它们不能在现有存档上启用，也无法在激活后关闭——在该世界里，这些选择是永久的。
- **此预设不暴露。**面板上无需设置`GAME_MODE_*`变量。如果你想要非默认的游戏模式，就在服务器上通过游戏内的UI创建世界。

___

### 值得在游戏内更改的设置

服务器初始化后，打开游戏内的服务器管理器并查看这些内容。它们是唯一真正影响性能或游戏体验的服务器管理器设置：

|设定 |哪里 |推荐 |为什么 |
|--------------------------|-----------|----------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**网络质量** |游戏玩法标签页 |Ultra（服务器上**及**所有客户端）|默认设置为低档，这是导致“服务器延迟”的最大原因——腰带卡顿、车辆瞬移、建筑卡顿。每个玩家也必须将自己的*自己的*客户端设置为极致;Low 上有一名玩家仍然自给自足。|
|**自动暂停** |专用服务器选项卡 |如果你想要隔夜生产，就关机 |当无人连接时暂停生产。预定时段游戏时可继续开启;如果你想在所有人都离线时熔炉继续运转，就把它关掉。                                                                                            |
|**自动保存间隔** |游戏玩法标签页 |5分钟违约;大批量扑救时将时间提高到 10–15 分钟 |服务器会短暂停机以写入存档。节省超过~150 MB的内存会在每个间隔都会出现明显的卡顿。不要低于默认的5分钟——频繁保存并不能显著减少数据丢失，反而会放大卡顿。                 |
|**服务器重启间隔** |游戏玩法标签页 |在长期运行的服务器上设置为非时间段（例如 `06` 用于每日 06：00 |有助于缓解长时间运行时的内存膨胀。注意：该字段是*一天中的一个小时*，而不是滚动间隔，尽管名称如此。                                                                                                                         |
|**旋转自动保存次数** |这个预设的 `NUM_AUTOSAVES` 变量 |3–5 |要保留多少个自动存档槽才会被覆盖。*游戏内UI里不行* ——通过面板更改。                                                                                                                         |

其他服务器管理器设置（管理员密码、玩家密码、服务器名称、断开时自动保存等）主要关乎访问控制和身份识别，不是性能。第一次申请时设定一次，然后继续。

___

### 保存文件

> [!注意]
> 停止服务器并不会**触发你游戏世界的全新存档。根据 [official wiki](https://satisfactory.wiki.gg/wiki/Dedicated_servers) 的说明，预设使用的 `SIGINT` 关机允许服务器刷新配置和日志文件，但不会强制新存世界存档——只保留最新的自动存档。如果玩家在上次自动存档之后建造了东西，请确保游戏已经保存（通过游戏内服务器管理器→存档），然后才停止。

此服务器的世界存档文件位于：

```md
/home/container/.config/Epic/FactoryGame/Saved/SaveGames/server
```

服务器管理器的“管理存档”标签（仅限管理员）是下载、上传和加载存档的最简单方式——既有的单人存档也可以上传并加载，就像服务器上创建的会话一样。

游戏内实时创建的蓝图与存档并存：

```md
/home/container/.config/Epic/FactoryGame/Saved/SaveGames/blueprints
```

如果您忘记管理员密码或想将服务器重置为未认领状态，请删除 ServerSettings 文件（将 `<your_server_port>` 替换为您设置的 `SERVER_PORT` 默认为 `7777`）：

```md
/home/container/.config/Epic/FactoryGame/Saved/SaveGames/ServerSettings.<your_server_port>.sav
```

删除此文件不会影响您的世界存档。

___

### 更新至 1.2 版本

1.1存档在1.2中可以正常打开，但**1.2存档在1.1中无法打开**——一旦你的服务器运行了1.2存档，你就不能用同样的存档回滚到1.1。在首次打开 `AUTO_UPDATE` 之前，备份上面的 `SaveGames/server/` 目录，尤其是在版本出现重大升级之后。

车辆路径自动化在1.2版本中从头重建。根据 Coffee Stain，1.1 下记录的路线*应*继续有效，但实验周期的多份报告显示，复杂的多站路线有时需要在新系统下重新记录。如果你的玩家依赖卡车/拖拉机自动化，建议先在存档副本上核实路线。

___

### 控制台命令

游戏内服务器管理器中的“控制台”标签是执行命令的唯一途径。通过面板输入命令不会有任何作用。

[List of known commands can be found via the Wiki.](https://satisfactory.wiki.gg/wiki/Dedicated_servers#Console_commands)

___

### 已知错误/警告

您在控制台中看到的以下错误或警告可以安全忽略：

```log
steamclient.so: cannot open shared object file: No such file or directory
[S_API] SteamAPI_Init(): Loaded '/home/container/.steam/sdk64/steamclient.so' OK.  (First tried local 'steamclient.so')
LogSteamShared: Warning: Steam Dedicated Server API failed to initialize.
```

↑ 尝试加载本地文件“steamclient.so”，但由于不存在而无法加载，导致出现警告信息。不过，备份 `/home/container/.steam/sdk64/steamclient.so` 已成功加载（根据 [Wiki](https://satisfactory.wiki.gg/wiki/Dedicated_servers#SteamAPI_Init()：_Sys_LoadModule_failed_to_load：_/path/to/.Steam/sdk64/steamclient.so 显示这是正确的行为）。

```log
Warning: failed to init SDL thread priority manager: SDL not found
```

↑ 这是Linux上Steam相关软件常见的错误，但可以放心忽略。

```log
Exiting abnormally (error code: 130)
```

↑ 此误导性信息出现在停止服务器时。它是由虚幻引擎打印的，因为它不知道为什么会被中断（尽管我们早就预料到了）。如果你看到上面正常的发动机关闭日志，这个问题可以放心忽略。

```log
...Error: Couldn't find file for package...
```

```log
...Error: Navmesh bounds are too large!...
```

```log
...Warning: NiagaraSystem...
```

```log
LogStreaming: Warning: Failed to read file '../../../FactoryGame/Saved/SaveGames/GameAnalytics.sav' error.
```

↑ 这些似乎是当前实验版本游戏中常见的错误信息。
