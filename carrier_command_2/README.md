# 航母指挥2

### Steam 描述
《航母指挥2》是一款即时战略游戏，你将指挥
航空母舰及其陆、海、空部队中队横跨
群岛。征服岛屿，管理后勤，并与敌方航母作战
无论是单人还是多人游戏。

### 作者 / 贡献者
<table>
    <tr>
        <td align="center">
            <a href="https://github.com/norto22">
                <img src="https://avatars.githubusercontent.com/u/88603725" width="50px;" alt=""/><br /><sub><b>norto22</b></sub>
            </a>
            <br />
            <a href="https://github.com/pterodactyl/game-eggs/issues/299" title="Egg Author">💻</a>
        </td>
        <td align="center">
            <a href="https://github.com/Medx-a99">
                <img src="https://avatars.githubusercontent.com/u/13230838" width="50px;" alt=""/><br /><sub><b>Medx-a99</b></sub>
            </a>
            <br />
            <a href="https://github.com/pterodactyl/game-eggs/issues/299" title="Egg Request">🤔</a>
        </td>
        <td align="center">
            <a href="https://github.com/ActiumDev">
                <img src="https://avatars.githubusercontent.com/u/178988117" width="50px;" alt=""/><br /><sub><b>ActiumDev</b></sub>
            </a>
            <br />
            <a href="https://github.com/ActiumDev/cc2-server-wine" title="Linux/Wine Research">🔬</a>
        </td>
    </tr>
</table>

## 需要 Steam 所有权
Carrier Command 2专用服务器不支持匿名SteamCMD
下载。您必须提供 Steam 凭证（`STEAM_USER` / `STEAM_PASS`）以
一个拥有这款游戏的Steam 账号。

**Steam Guard 2FA：** 如果您的账户启用了 Steam Guard，您必须输入
首次创建服务器时 `STEAM_AUTH` 中的当前代码。Steam Guard
代码每30秒轮换一次;点击前立即取一个新的
安装后，SteamCMD 登录将超时。

**建议使用一次性账号：**因为密码字段存储在
面板变量（静态时加密，但对拥有编辑权限的人可见
服务器），考虑使用一个专用的替代 Steam 账户，该账户只拥有
CC2，而不是你的主账号。

## 推荐服务器设置

### RAM
至少 4 GB。CC2 的专用服务器在空闲时已观察到占用 2-3 GB 内存
在小世界中;更大的世界和激烈的战斗需要更多。

### CPU
至少需要 2 个 vCPU 核心。CC2 的服务器对线程同步非常敏感
在 Wine 下;虚拟机虚拟化核心的性能可能逊于裸机。

### 存储
至少 5 GB。游戏安装包是 ~1.3 GB，加上 SteamCMD、Wine 前缀，以及
Steamworks SDK 可再分发文件。

## 服务器端口
Carrier Command 2 需要 **4 个连续的 UDP 端口**，且从该处开始
初级分配。服务器监听基础端口及其后三个端口
为Steam通讯公司。

|端口 |目的 |
|------|---------|
|`<base>`（默认 25565）|主游戏流量 |
|`<base+1>` |Steam 扩展服务器信息 |
|`<base+2>` |已预订 |
|`<base+3>` |Steam 服务器查询 |

在 Pterodactyl 中为服务器分配全部连续的四个 UDP 端口
在创造它之前。服务器将无法向 Steam Master 注册
如果四个服务器中任何一个都未打开。

## 变量

|变量 |描述 |默认 |
|----------|-------------|---------|
|`SERVER_NAME` |在服务器浏览器中显示名称 |Pterodactyl托管服务器 |
|`SERVER_PASSWORD` |可选加入密码 |（无）|
|`MAX_PLAYERS` |最多同时玩家人数（1-16人）|4 |
|`SAVE_NAME` |启动时加载的 `saved_games/` 下文件夹 |（无）|
|`ISLAND_COUNT` |岛屿数量（4-32） |16 |
|`TEAM_COUNT_AI` |AI控制的敌方队伍（0-4）|1 |
|`TEAM_COUNT_HUMAN` |人类控制团队（1-4）|1 |
|`CARRIER_COUNT_PER_TEAM` |每队承运人数（1-4人）|1 |
|`ISLAND_COUNT_PER_TEAM` |每队起始岛屿数量（1-8） |1 |
|`BASE_DIFFICULTY` |基地占领难度（0=简单，1=普通，2=困难）|1 |
|`LOADOUT_TYPE` |初始航母配置（0=标准，1=轻型，2=重型）|0 |
|`BLUEPRINTS` |蓝图解锁（0=需要研究，1=全部解锁）|0 |
|`STEAM_USER` |Steam 用户名（拥有 CC2 账户）| |
|`STEAM_PASS` |Steam 密码 | |
|`STEAM_AUTH` |Steam Guard 代码（仅首次安装）| |
|`SRCDS_APPID` |Steam 应用 ID（只读）|1489630 |
|`AUTO_UPDATE` |每次服务器启动时重新运行 SteamCMD |0 |

## 已知的局限性

### CC2专用服务器可以加载存档，但无法写入存档
这是**CC2服务器的bug**，不是预设的bug。所有游戏进度都会丢失
当服务器停止时。服务器可以通过设置从现有存档启动
`SAVE_NAME`，但正在进行的状态从未被持久化回磁盘。

参考文献：
- [Geometa Support #2227](https://geometa.co.uk/support/carriercommand/2227)
- [Geometa Support #13520](https://geometa.co.uk/support/carriercommand/13520)
- [Geometa Support #26425](https://geometa.co.uk/support/carriercommand/26425)

### 游戏内局域网/本地服务器浏览器可能找不到该服务器
当从同一主机或局域网连接时，游戏内浏览器有时会
未能发现服务器。使用 `carrier_command.exe +connect <ip>:<port>`
通过 Windows 快捷方式加入，或通过公共服务器列表加入。公众
通过 Steam Master Server 进行发现时工作正常。

### `AUTO_UPDATE=1` 每次启动可添加 ~50 MB Linux Steam 运行时文件
When `AUTO_UPDATE` is enabled, the runtime container logs into Steam on
每台服务器启动。Steam 的后端随后推送 Linux 变体
Steamworks SDK Redistributable（应用 1007）安装到安装目录中，
同时添加 `steam-runtime/`、`libsteamwebrtc.so` 及其他文件
我们需要的Windows DLL。

这**不会破坏服务器**——我们放置的Windows DLL也没问题
安装 Survive，CC2 依然能正常启动。但它增加了 ~330 MB
每次重启都需要下载几秒，而且还会烧毁Steam Guard
如果你的会话已过期，请提出挑战。

默认设置是 `AUTO_UPDATE=0`，我们建议保持这个设置。如果你
需要自动补丁更新，权衡取决于每个服务器。

## 实施说明

### 是 Wine，不是 Proton
这款预设使用标准的Pterodactyl Wine 镜像（yolk）
(`ghcr.io/pterodactyl/yolks:wine_latest`) 而不是 Proton。有两个原因：

1. **Steam DLL 可用性。** CC2 的 `dedicated_server.exe` 要求
   `steamclient.dll`、`tier0_s.dll` 和 `vstdlib_s.dll` — Windows DLL
   Geometa 并未随专用服务器一起出厂。这些数据由
   安装时 anonymously from Steamworks SDK Redistributables （app `1007`）
   时间，并放在 `dedicated_server.exe` 旁边。
2. **CC2 标准输出到达面板。** 在 Proton 下，CC2 的控制台消息
   永远不要达到Pterodactyl的标准值。在 Wine 下他们确实做到了，从而实现了准确性
   通过 `connected to Steam` 消息进行“完成”检测，并且正确
   面板中的“运行”状态。

这种方法与AMP CC2模块使用的相同配方相匹配（参见
`CubeCoders/AMPTemplates/carrier-command2.kvp` 供参考）。

### 应用 1007 已安装到临时目录中
安装脚本会将 Steamworks SDK Redistributable 安装到
`/tmp/sdk_redist`，复制出三个必需的 DLL，然后删除
临时目录。这确保了 `appmanifest_1007.acf` 在
`/home/container/steamapps/`，防止运行时映像的
重新拉取应用 1007 时自动更新，可能重新定位或
覆盖 DLL。

### 服务器配置由内联 `sed` 模板化
每次服务器启动时，启动命令执行 13 次 `sed` 替换
针对 `server_config.xml` 注入 `SERVER_PORT` 当前值，
`SERVER_NAME`、`MAX_PLAYERS` 以及游戏性调校变量。

**注意：** 替换使用`%`作为sed分隔符。服务器名称
包含字面的 `%` 字符会破坏替换。这是一个
已知局限;选择一个对分隔符安全的名称。
