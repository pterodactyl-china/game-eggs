# 钚 T6

Plutonium 是《使命召唤：黑色行动 II》社区的一项修改版，提供专用服务器支持、模组开发以及增强的多人游戏体验。

参见 https://plutonium.pw/docs/server/t6/setting-up-a-server/

## 服务器 端口

钚T6需要1 端口。

|端口 |默认 |
|------|---------|
|游戏 |4976 |

这可以更改为任何可用的 端口。端口 必须在 Pterodactyl 面板中分配并作为 **UDP** 转发。

## 先决条件

> [!重要]
>
> 在安装之前，你需要获取一份正版 [Call of Duty: Black Ops II on Steam](https://store.steampowered.com/app/202970/Call_of_Duty_Black_Ops_II/)。
>
> - 游戏文件通过 SteamCMD 使用你所选模式的应用 ID 下载：
>   - **多人游戏（t6mp）**：`202990`
>   - **僵尸（t6zm）**： `212910`
> - 安装前设置**游戏模式**——安装程序会下载匹配的组件。
> - 若要稍后切换模式，请更改**游戏模式** / **配置文件**并**重新安装**服务器。
> - 你的 Steam 账户凭据必须在预设变量中设置。不支持匿名登录。

> [!注意]
> 目前只支持 Steam。游戏必须在用于安装的 Steam 账户上拥有。

### 服务器密钥

在 https://platform.plutonium.pw/serverkeys 创建一个服务器密钥，并将其设置到 **Server Key**预设变量中。

## 安装说明

- 建议至少 **2 GB 内存** 和 **20 GB 存储**
- 游戏文件是通过 SteamCMD 用你的 Steam 账号下载的（Wine 的 Windows 仓库）。
- Plutonium 客户端文件在安装过程中通过 [plutonium-updater](https://github.com/mxve/plutonium-updater.rs) 自动下载
- 服务器在 Wine 下运行，使用 `ghcr.io/pterodactyl/yolks:wine_*` 镜像
- 启用**自动更新**以保持每次服务器启动时 Plutonium 客户端文件的最新
- 重新安装服务器以重新下载或验证 Steam 中的游戏文件

### 游戏文件布局

安装后，游戏文件位于 `game/`：

```
game/
├── main/
│   ├── dedicated.cfg      (created by installer if missing)
│   └── dedicated_zm.cfg   (created by installer if missing)
├── zone/
└── ...
```

Plutonium 客户端文件安装在 `plutonium/` 中。

## 游戏模式

|模式 |GAME_MODE |CONFIG_FILE |
|--------|-----------|------------------|
|多人游戏 |`t6mp` |`dedicated.cfg` |
|僵尸 |`t6zm` |`dedicated_zm.cfg` |

切换模式时，请同时更新**游戏模式**和**配置文件**变量以匹配。

## 设定

服务器设置可在 `game/main/dedicated.cfg`（多人模式）或 `game/main/dedicated_zm.cfg`（僵尸模式）中配置。

**服务器名称**预设变量在服务器启动时会自动更新两个配置文件中的 `sv_hostname`。

在配置文件中需要编辑的常见设置：

- `rcon_password` — 适用于 RCON 及 IW4MAdmin 等管理工具
- `g_password` — 可选服务器加入密码
- `sv_maxclients` — 玩家限制（1–18）
- `sv_maprotation` — 地图与游戏类型轮换

有关地图旋转语法和游戏类型配置，请参见 [Plutonium T6 server documentation](https://plutonium.pw/docs/server/t6/setting-up-a-server/)。

## 模组与自定义地图

|类型 |位置 |
|--------------|---------------------------------------|
|Mods |`plutonium/storage/t6/mods/` |
|MP 地图 |`game/usermaps/` |
|ZM地图 |`game/usermaps/` |
|日志 |`plutonium/storage/t6/logs/` |
|统计数据 |`plutonium/storage/t6/stats/` |

设置**Mod目录**变量（例如`mods/my_mod`）通过`fs_game`加载模组。

## 故障排除

- **Steam 安装失败**：请确认账户拥有 Black Ops II 并且凭据是否正确。如果启用了双重认证，请使用您的登录码设置 **Steam 认证**。
- **服务器不在浏览器中**：确认 UDP 端口 已打开并转发。首次启动后，它可能需要几分钟才能出现在服务器列表中。
- **Wine 显示错误**：这些无害；专用服务器作为控制台应用程序运行。
- **binkw32.dll 错误**：重新安装服务器以重新下载游戏文件，或确认 `game/` 目录包含完整的 Steam 安装。
- **启动检测**：如果面板保持在“开始”状态，可能需要在检查控制台输出是否显示心跳消息后调整 `done` 检测字符串。
