# 钚 T5

Plutonium 是《使命召唤：黑色行动》社区的一项修改版，提供专用服务器支持、模组开发以及增强的多人游戏体验。

参见 https://plutonium.pw/docs/server/t5/setting-up-a-server/

## 服务器 端口

钚T5需要1 端口。

|端口 |默认 |
|------|---------|
|游戏 |28961 |

这可以更改为任何可用的 端口。端口 必须在 Pterodactyl 面板中分配并作为 **UDP** 转发。

## 先决条件

> [!重要]
>
> 在安装之前，你需要获取一份正版 [Call of Duty: Black Ops on Steam](https://store.steampowered.com/app/42700/Call_of_Duty_Black_Ops/)。
>
> - 游戏文件通过 SteamCMD 使用你所选模式的应用 ID 下载：
>   - **多人模式（t5mp）**：`42710`
>   - **僵尸（t5sp）**：`42700`
> - 安装前设置**游戏模式**——安装程序会下载匹配的组件。
> - 若要稍后切换模式，请更改**游戏模式** / **配置文件**并**重新安装**服务器。
> - 你的 Steam 账户凭据必须在预设变量中设置。不支持匿名登录。

> [!注意]
> 目前只支持 Steam。游戏必须在用于安装的 Steam 账户上拥有。

### 服务器密钥

在 https://platform.plutonium.pw/serverkeys 创建一个服务器密钥，并将其设置到 **Server Key**预设变量中。

## 安装说明

- 建议最低 **2 GB 内存** 和 **15 GB 存储**
- 游戏文件是通过 SteamCMD 用你的 Steam 账号下载的（Wine 的 Windows 仓库）。
- Plutonium 客户端文件在安装过程中通过 [plutonium-updater](https://github.com/mxve/plutonium-updater.rs) 自动下载
- 服务器在 Wine 下运行，使用 `ghcr.io/pterodactyl/yolks:wine_*` 镜像
- 启用**自动更新**以保持每次服务器启动时 Plutonium 客户端文件的最新
- 重新安装服务器以重新下载或验证 Steam 中的游戏文件

### 文件布局

安装后：

```
game/                              # Steam game files
plutonium/                         # Plutonium client (from plutonium-updater)
plutonium/storage/t5/
├── dedicated.cfg                  # Multiplayer config (created if missing)
└── dedicated_sp.cfg               # Zombies config (created if missing)
```

## 游戏模式

|模式 |GAME_MODE |CONFIG_FILE |
|-------------|-----------|------------------|
|多人游戏 |`t5mp` |`dedicated.cfg` |
|僵尸 |`t5sp` |`dedicated_sp.cfg` |

切换模式时，更新**游戏模式**、**配置文件**和**最大客户端**（僵尸模式通常需要1–4名玩家），如果需要其他模式的游戏文件，则重新安装。

## 设定

服务器设置可在 `plutonium/storage/t5/dedicated.cfg`（多人模式）或 `plutonium/storage/t5/dedicated_sp.cfg`（僵尸模式）中配置。

**服务器名称**预设变量在服务器启动时会自动更新两个配置文件中的 `sv_hostname`。

在配置文件中需要编辑的常见设置：

- `rcon_password` — 适用于 RCON 及 IW4MAdmin 等管理工具
- `g_password` — 可选服务器加入密码（多人游戏）
- `sv_maxclients` / **Max Clients** 变量 — 玩家限制
- `sv_maprotation` — 地图与游戏类型轮换
- `playlist_enabled 0` — 自定义地图旋转（多人游戏）所需

有关高级配置示例，请参见 [Plutonium T5 server documentation](https://plutonium.pw/docs/server/t5/setting-up-a-server/) 和 [T5ServerConfig](https://github.com/xerxes-at/T5ServerConfig)。

## 模组与自定义地图

|类型 |位置 |
|---------|----------------------------------|
|Mods |`plutonium/storage/t5/mods/` |
|脚本 |`plutonium/storage/t5/scripts/` |
|日志 |在 `logs/` 下编写，按配置 |

设置**Mod目录**变量（例如`mods/my_mod`）通过`fs_game`加载模组。

## 故障排除

- **Steam 安装失败**：请确认账户是否拥有 Black Ops，并且凭据是否正确。如果启用了双重认证，请使用您的登录码设置 **Steam 认证**。
- **服务器不在浏览器中**：确认 UDP 端口 已打开并转发。首次启动后，它可能需要几分钟才能出现在服务器列表中。
- **Wine 显示错误**：这些无害；专用服务器作为控制台应用程序运行。
- **binkw32.dll 错误**：重新安装服务器以重新下载游戏文件，或确认 `game/` 目录包含完整的 Steam 安装。
- **地图轮换被忽略**：在你的多人游戏配置中设置 `playlist_enabled 0`。
- **启动检测**：如果面板保持在“启动”状态，请检查控制台输出，并在需要时调整 `done` 检测字符串。
