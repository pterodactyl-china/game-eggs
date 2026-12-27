# DayZ

> [!注]
> 这个预设是针对 DayZ 独立版本的 ******** 的。它不适用于Arma 2或Arma 3上的DayZ模组。

___

## 作者 / 贡献者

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
            <a href="https://github.com/Moondarker">
                <img src="https://avatars.githubusercontent.com/u/4098364" width="50px;" alt=""/><br /><sub><b>Moondarker</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=Moondarker" title="Codes">💻</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=Moondarker" title="Contributor">💡</a>
        </td>
        <td align="center">
            <a href="https://github.com/Brophy">
                <img src="https://avatars.githubusercontent.com/u/123881" width="50px;" alt=""/><br /><sub><b>Brophy</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=Brophy" title="Codes">💻</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=Brophy" title="Contributor">💡</a>
        </td>
        <td align="center">
            <a href="https://github.com/shaynendradika">
                <img src="https://avatars.githubusercontent.com/u/19285167" width="50px;" alt=""/><br /><sub><b>shaynendradika</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=shaynendradika" title="Codes">💻</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=shaynendradika" title="Contributor">💡</a>
        </td>
    </tr>
</table>
<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->

___

### 游戏简介

摘自Bohemia Interactive的[Website](https://dayz.com/)：
> 在末日世界里，你能活多久？一片被感染的“僵尸”人口占领的土地，你与其他幸存者争夺有限资源。你们会和陌生人联手，一起坚强吗？还是选择独行侠以避免背叛？这就是 DayZ——这是你的故事。
___

### 预设功能

- 能够在启动时下载服务器更新
- 能够在启动时下载、更新和加载Steam创意工坊模组（见[Installation/System Requirements: Game Ownership](#game-ownership)）
  - 也只接受服务器端的模组。
  - 会根据他们 Steam 创意工坊页面的最后更新进行模组更新检查，以便快速高效地进行更新检查。
  - 自动将 mod `.bikey` 移到 `/keys/` 目录。
  - 注意：这些功能仅适用于 `@workshopID#` 格式的模组。手动上传的模组不会自动更新。
- 在 `serverDZ.cfg` 文件中找到的多个基本设置可以从服务器的“启动”选项卡中轻松设置
  - 服务器名称、密码、禁用第三人称、持久时间等......
- Max Players 可配置，并且可以强制主机（\*参见 [Recommended Egg Modifications](#recommended-egg-modifications)）
- 还可以添加额外的 [DayZ startup parameters](https://community.bistudio.com/wiki/DayZ:Server_Configuration#Launch_Parameters) 以微调性能
- 支持[WHMCS](https://www.whmcs.com/)（参见[Recommended Egg Modifications](#recommended-egg-modifications)）

___

### 服务器端口

默认服务器端口如下所示，但所有端口均可自由更改。

|端口 |默认 |协议 |必填 |注释 |
|---------|---------|---------|---------|---------|
|**游戏** |2302 |UDP |**是的** |面板中的主端口 |
|Steam 查询 |27016 |UDP |部分 |服务器列表必填 |
|RCON |2305 |UDP |不 |需要定义，但不要求分配给服务器 |

___

### 安装/系统要求

> [!重要]
> 安装这款游戏服务器需要一个真实有效的 Steam 账号。

> [!警告]
> Steam Guard **必须**完全**关闭**，这样服务器和模组才能高效下载。想了解非官方的变通方法，请参见 [Running With Steam Guard Enabled](#running-with-steam-guard-enabled)。

| |最低限度 |推荐 |
|---------|---------|---------|
|处理器 |近期的x86/64（AMD/Intel）处理器。不支持 32 位或 ARM。|避免 CPU 钉住;可能会引发问题。|
|RAM |4096-5120 MiB |8192 MiB |
|存储 |3072 MiB |7168+ MiB（取决于安装了多少模组） |
|网络 |0.512 Mbit/s/播放器 |1-5 Mbit/s/播放器 |
|主机操作系统 |大多数稳定的 Linux OS 分支应该都能正常工作 |使用您已安装操作系统的最新内核版本可以避免一些边缘情况下的安装/启动问题。|

#### 游戏所有权：

虽然不是必须的，但强烈建议***用于安装本服务器的Steam 账号**拥有**DayZ**游戏**，原因如下：
- 原版任务文件只有在游戏被拥有的情况下才会自动随服务器更新。
  - 它们仍然可以通过删除 `mpmissions/` 目录并重新安装服务器来手动更新（这不会抹除其他文件）。
- 自动下载 Steam 创意工坊的模组需要拥有权。
  - 这是可选功能，如果需要，模组可以手动上传到服务器。
  - 如果房东不愿意向客户端提供此功能，可以将“[主机] 禁用模组下载/更新”变量改为 `1`。

___

### 推荐的预设修改

以下是导入面板后，您可以对预设进行的强烈推荐的变量修改。在查看此预设时，只需进入预设编辑器的“变量”标签页即可进行这些更改。

#### 默认 Steam 用户名和密码

- 为了方便部署服务器（**或如果您使用的是 WHMCS**），建议将默认值“Steam Username”和“Steam Password”编辑到您专用于托管的 Steam 账户中。这将使所有新安装的服务器使用这些凭据。**请勿**将这些字段对最终用户可见，以便他们使用自己的Steam账户;小组会用**纯文本**保存他们的Steam凭证，这对安全和隐私来说是绝对不行的。

#### 限制最多玩家数量

- 如果您想限制可加入客户端服务器的最大玩家数量，可以更改“Max Players”变量的权限，使客户端只能查看该值（不能编辑）。默认值也可以更改，或者根据需要在各服务器之间单独更改。

___

### 启用 Steam Guard 运行

> [!注意]
> 以下内容***强烈不建议***用于生产环境甚至私人使用。只有在你*真的*不想禁用 Steam Guard，也不打算经常更新服务器或模组时才应该使用它。对于启用了 Steam Guard 的用户将不予支持。此外，使用这种方法时，如果出现问题，你还可能面临账户的费率限制。

1. 创建服务器时，将变量“[Host] 跳过游戏服务器安装”和“[修复] 验证服务器文件”设置为 `1`。
2. 按常规进行安装。
3. 如果安装后服务器未自动启动，请启动它。
4. 控制台最终会在“`Loading Steam API...OK`”这条线路上卡死。此时您很可能会收到 Steam Guard 的登录请求。为安全起见，请批准此请求，但这样不会登录。接下来，获取一个有效的 Steam Guard 代码，输入到控制台，然后按回车键提交。这样你就能登录。如果你看到：`Two-factor code:OK`，那就是成功了。服务器随后将首次进行下载。注意：它可能会出现故障，无法显示安装进度;请耐心等待下载和验证。
    - 如果你有模组要安装，就必须重复这个过程，获取并输入一个新的 Steam Guard 代码，针对*每一个*模组。
5. 服务器此时应能正常启动。
6. 进入启动选项卡并禁用“[修复] 验证服务器文件”。另外，建议在需要再次更新之前，先禁用“自动更新”启动变量。否则，你就得每次启动都重新输入 Steam Guard 代码。
