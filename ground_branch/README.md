# 地面分支

注意：游戏和服务器仍处于抢先体验阶段。随着更新发布，您的体验可能会有所不同。***
___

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
            <a href="https://github.com/parkervcp/eggs/commits?author=lilkingjr1" title="Original Author">⭐</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=lilkingjr1" title="Codes">💻</a>
        </td>
    </tr>
</table>
<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->

___

### 游戏简介

摘自BlackFoot Studios的[Website](https://www.groundbranch.com/)：
> 由最初《彩虹六®号》和《幽灵行动®》游戏的开发者之一打造，这款充满思考能力的第一人称射击游戏，提供深入的角色和武器自定义功能。慢慢来。提前思考。把任务完成。

___

### 预设功能

- 服务器查询端口的配置。
- 可配置为通过 SteamCMD 在启动时自动检查服务器更新。强制验证也可以配置。
- 目前尚未探索相关模组（更多信息请参见 [Modding](#modding)）。

___

### 服务器端口

- 默认服务器端口如下所示，但两个端口均可自由更改。
- 两个端口都必须打开/分配，才能正常运行服务器！***

|端口 |默认（UDP）|
|---------|---------|
|**游戏（Pterodactyl主端口）** |7777 |
|服务器查询 |27015 |

___

### 安装/系统要求

| |最低限度 |推荐 |
|---------|---------|---------|
|处理器 |不支持 ARM。|近期的x86/64（AMD/Intel）处理器。|
|RAM |550 MiB |1024-4096 MiB |
|存储 |5632 MiB |7168 MiB |
|网络 |3 MiB/s |7 MiB/s |
|游戏所有权 |开局并非必需。|建议全面配置服务器（见下文 [Server Configuration](#server-configuration)）|

___

### 服务器配置

**注意：每次服务器启动时，服务器名称和最大玩家数都会被你的 Pterodactyl 启动设置覆盖。**

#### 游戏内设置（推荐）：

通过内置的管理菜单，在游戏内配置服务器的所有方面（MOTD、游戏规则、地图列表、管理员等）无疑是最简单（也最安全）的操作。请执行以下步骤：

1. 启动服务器。
2. 在 Pterodactyl 的文件浏览器中导航到 `/home/container/GroundBranch/ServerConfig`，打开 `AdminSetupPassword.txt`。
3. 复制代码，启动你的个人 Ground Branch 游戏客户端。
4. 通过服务器浏览器，通过在服务器启动标签页中设置的名称搜索该服务器登录。
5. 按下 `` ` `` and run the following command: `admin 设置 <your_setup_password>' 打开控制台。这会把你添加为超级管理员。
6. 运行命令 `admin` 会打开管理菜单，您可以在其中配置服务器的所有内容。

#### 手动设置（高级）：

服务器的所有配置文件可在此处找到：`/home/container/GroundBranch/ServerConfig`

有关配置信息，请参阅 [Unofficial Ground Branch Wiki](https://unofficialgroundbranchwiki.com/en/dedicated-servers/getting-started)。

___

### 模组制作

截至撰写本文时（2023/08/01），目前尚无 Ground Branch 的创意工坊模组。不过，如果它们被引入，或者你想安装模组，可以安装到`/home/container/steamapps/workshop/content/16900/`上。服务器应该先把它们暂存到 `/home/container/GroundBranch/Mods`，并在游戏内的模组菜单中显示为“Mod ID #”。
