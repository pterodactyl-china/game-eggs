# V Rising BepInEx

**_NOTE：目前由 V Rising 开发者标记为抢先体验版本。随着更新released._，你的体验可能会有所不同**

**_NOTE：服务器启动首次启动可能需要长达15分钟!!**
---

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
            <a href="https://github.com/parkervcp/eggs/commits?author=lilkingjr1" title="Contributor">💡</a>
        </td>
        <td align="center">
            <a href="https://github.com/kapatheus">
                <img src="https://avatars.githubusercontent.com/u/59861026" width="50px;" alt=""/><br /><sub><b>Kapatheus</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=kapatheus" title="Codes">💻</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=kapatheus" title="Contributor">💡</a>
        </td>
        <td align="center">
            <a href="https://github.com/upd4ting">
                <img src="https://avatars.githubusercontent.com/u/6763934" width="50px;" alt=""/><br /><sub><b>Upd4ting</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=upd4ting" title="Codes">💻</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=upd4ting" title="Maintains">🔨</a>
        </td>
        <td align="center">
            <a href="https://github.com/gOOvER">
                <img src="https://avatars.githubusercontent.com/u/116325" width="50px;" alt=""/><br /><sub><b>gOOvER</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=gOOvER" title="Codes">💻</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=gOOvER" title="Maintains">🔨</a>
        </td>
    </tr>
</table>
<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->

---

### 游戏简介

摘自Stunlock Studios的[Website](https://playvrising.com/)：

> 醒来时变成吸血鬼。在附近的定居点寻找鲜血以恢复体力，并躲避炽热的阳光以求生存。筑起你的城堡，在充满神秘感的不断变化的开放世界中茁壮成长。在线结交盟友，征服生者之地。

---

### 预设功能

- 目前通过 Wine 运行服务器的 Windows 版本。当正式的原生 Linux 服务器二进制文件发布时，该预设将被更新。
- 可配置为通过 SteamCMD 在启动时自动检查服务器更新。强制验证也可以配置。
- 所有 `ServerHostSettings.json` 设置都可以通过启动变量自动配置。
  - 这包括：服务器名称、游戏设置预设、密码、最大玩家人数、自动存档设置等......
- RCON 就绪（\*需要额外端口——参见 [Server Ports](#server-ports)）。更多信息请参见 [Manual Configuration Topics](#manual-configuration-topics) 下的 RCON 部分。
- 加载 BepInEx，这样你就能在服务器上安装模组了

---

### 服务器端口

- 默认服务器端口如下所示，但这三个端口都可以自由更改。
- 唯一的 _required_ 端口是游戏端口，但需要查询端口才能让服务器出现在服务器列表中（即使没有 Query 端口，直接连接仍然可行）。还有报告指出，只有当服务器很受欢迎时才会出现在服务器列表中，所以在排查时请考虑这一点。
- 客户端通过 Game 端口连接。
- RCON 端口为可选，仅在服务器所有者启用/使用 RCON 时才需要。

|端口 |默认 |协议 |
| -------------------------------------- | ------- | -------- |
|**游戏（Pterodactyl主端口）** |9876 |UDP |
|查询 |9877 |UDP |
|RCON |25575 |TCP |

---

### 安装/系统要求

|               |最低限度 |推荐 |
| -------------- | -------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
|处理器 |近期的x86/64（AMD/Intel）处理器。不支持 32 位或 ARM。|未经证实的报告说，启用后 RCON 会占用更多 CPU，但我自己还没能复制。|
|RAM |3072 MiB |4096-6144 MiB |
|存储 |3.5 GB |5-10 GB（或更大，视存档大小或频率而定）|
|游戏所有权 |完全不是必须的。                                          |----                                                                                                                          |

---

### 手动配置主题

以下是涵盖预设不自动处理的手动配置操作的多个主题，这些步骤可能对服务器所有者有用：

#### 保存文件和自定义设置位置

你可以在 `~/save-data/` 目录中找到游戏设置和存档。

#### 服务器游戏设置

通过“游戏设置预设”启动参数应用标准化游戏设置。如果你想调整更自定义的设置阵列，可以将 `~/VRisingServer_Data/StreamingAssets/Settings/` 中的 `ServerGameSettings.json` 文件复制到 `~/save-data/Settings/` 中，并根据需要进行调整。另外，确保“游戏设置预设”设置为空/空。设置列表，包含每个设置的功能描述以及适用的最小值/最大值，[can be found here](https://cdn.stunlock.com/blog/2022/05/25083113/Game-Server-Settings.pdf)。

#### 成为管理员

要成为游戏管理员，首先需要在 `~/VRisingServer_Data/StreamingAssets/Settings/` 下打开 `adminlist.txt` 文件，并添加你的 [steamID64](https://steamid.io/)（每行一个 steamID64）。这可以在不重启服务器的情况下完成。要成为游戏管理员，你需要在选项菜单中启用控制台，使用 `~` 将其关闭，并使用 `adminauth` console 命令进行身份验证。一旦成为管理员，你就可以使用诸如 `banuser`、`bancharacter`、`banned`、`unban` 和 `kick` 等多种管理命令。

如果你通过游戏内控制台封禁用户，服务器会自动修改 `banlist.txt` 文件，但你也可以手动修改（每行一个 steamID64）。

#### 将本地/客户端保存数据传输到服务器

[Follow these instructions by the developer very carefully](https://github.com/StunlockStudios/vrising-dedicated-server-instructions#transfer-localclient-save-to-a-dedicated-server)。注意：`-saveName <name>` 命令行参数和 `GameSettingsPreset` 设置分别由预设的“保存名”和“游戏设置预设”启动参数自动处理。另外，如果 `~/save-data/Settings` 目录中存在自定义 `ServerGameSettings.json` 文件，请将其删除。

#### RCON

RCON 可以允许远程向服务器发送通用和重启公告（这些功能目前控制台命令行不支持）。您可以通过在 Pterodactyl 服务器的“启动”选项卡下正确配置相关变量来启用 RCON。必须将 RCON 端口 分配给服务器。[Click here for list of valid commands and recommended RCON client](https://github.com/StunlockStudios/vrising-dedicated-server-instructions#rcon)。