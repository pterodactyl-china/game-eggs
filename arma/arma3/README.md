# Arma 3

更新你的预设？请查看 [How to Update Egg](#how-to-update-egg) 以避免任何问题！***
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
            <a href="https://github.com/aussieserverhosts">
                <img src="https://avatars.githubusercontent.com/u/65438932" width="50px;" alt=""/><br /><sub><b>Aussie Server Hosts</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=aussieserverhosts" title="Codes">💻</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=aussieserverhosts" title="Contributor">💡</a>
        </td>
        <td align="center">
            <a href="https://github.com/IAmSilK">
                <img src="https://avatars.githubusercontent.com/u/16708907" width="50px;" alt=""/><br /><sub><b>IAmSilK</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=IAmSilK" title="Codes">💻</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=IAmSilK" title="Contributor">💡</a>
        </td>
        <td align="center">
            <a href="https://github.com/Yomanz">
                <img src="https://avatars.githubusercontent.com/u/5119107" width="50px;" alt=""/><br /><sub><b>Daave</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=Yomanz" title="Codes">💻</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=Yomanz" title="Original Creator">⭐</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=Yomanz" title="Retired from Development">💤</a>
        </td>
    </tr>
</table>
<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->

___

### 游戏简介

摘自Bohemia Interactive的[Website](https://arma3.com/)：
> 在庞大的军事沙盒中体验真正的战斗体验。它部署了种类繁多的单人和多人内容，超过20种载具和40种武器，以及无限的内容创作机会，是PC平台上的顶级军事游戏。真实、多元、开放——《Arma 3》让你直奔战场。
___

### 预设功能

- 可配置运行服务器的32位或64位版本
- Max Players 可配置，并且可以强制主机（\*参见 [Recommended Egg Modifications](#recommended-egg-modifications)）
- 能够在启动时下载服务器更新
- 能够在启动时下载、更新和加载Steam创意工坊模组（见[Installation Requirements](#installation-requirements)）
  - 接受从 Arma 3 启动器导出的上传 HTML 模组列表文件，用于定义要加载到服务器上的模组。
  - 也接受手动列出的模组、CDLC以及仅限服务器端的模组。
  - 会根据他们 Steam 创意工坊页面的最后更新进行模组更新检查，以便快速高效地进行更新检查。
  - 自动将 mod `.bikey` 移到 `/keys/` 目录。
- 可配置以下载 Creator DLC
- 可配置运行服务器的 Beta/性能二进制文件（如有需要;仅限高级用户）
- 还可以添加额外的 [Arma 3 startup parameters](https://community.bistudio.com/wiki/Arma_3_Startup_Parameters) 以微调性能
- 可配置为与主服务器并行运行最多 5 个无头客户端（可能需要额外的性能开销）
- 支持[WHMCS](https://www.whmcs.com/)（参见[Recommended Egg Modifications](#recommended-egg-modifications)）

___

### 安装要求

- A valid, **real** Steam account, with **Steam Guard turned off**, is required to install the server (default "anonymous" login cannot be used). This account *does not* need to own Arma 3. For security reasons it is [recommended by Valve](https://developer.valvesoftware.com/wiki/SteamCMD#With_a_Steam_account) that you create a new Steam account just for your dedicated servers.
- 要让Steam创意工坊的模组自动下载成功，Steam 账号*确实*必须拥有Arma 3。不过这是可选功能，如果需要，模组也可以手动上传到服务器。如果主机不愿意向客户端提供其功能，可以将“禁用模组下载/更新”变量改为 `1`。

___

### 服务器端口

Default server ports are listed below, but the Main port can be any port. There are three more ports after the Main port that are relative to the Main port (For example: The BattlEye port is always 4 ports higher than the Main port). **All four ports are required for normal server behavior.** It is [recommended](https://community.bistudio.com/wiki/Arma_3:_Dedicated_Server#Port_Forwarding) that each server be 100 ports separate from each other.

|端口 |默认（UDP）|
|---------|---------|
|**Arma 3 游戏 & VON（主游戏）** |2302 |
|Steam 查询 （+1） |2303 |
|Steam 端口 （+2） |2304 |
|BattleEye （+4） |2306 |

___

### 安装/系统要求

| |最低限度 |推荐 |
|---------|---------|---------|
|处理器 |近期的x86/64（AMD/Intel）处理器。不支持 ARM。|ARMA 3 主要对 CPU 需求较高。与普遍看法相反，服务器二进制*可以*在多个核心/线程上运行。然而，它管理异步任务和超线程的能力*非常*有限，这意味着额外的核心/线程会很快达到收益递减。此外，它在利用分配给它的全部 CPU 进行 AI 处理的能力似乎也受到限制。因此，如果将使用大量AI单位，强烈建议使用无头客户端**以及***正确编写的任务文件。|
|RAM |2048 MiB |3072 MiB（如果使用，每个无头客户端还会额外占用 2048 MB 内存） |
|存储 |10 GB |50+ GB（取决于安装的模组数量）|
|网络 |0.512 Mbit/s/播放器 |1-5 Mbit/s/播放器 |
|主机操作系统 |大多数稳定的 Linux OS 分支应该都能正常工作 |使用您已安装操作系统的最新内核版本可以避免一些边缘情况下的安装/启动问题。|

___

### RCON

如果满足以下要求，可以使用外部/兼容的 RCON 客户端连接到服务器：

1. 在 Pterodactyl 中，会转发并分配一个额外的端口给服务器。建议使用主端口的+5端口（例如主端口是2032，RCON端口为2037）。+3端口**无法**使用，因为它已被预留。
2. `server.cfg` 有 `BattlEye = 1;`。很遗憾，关闭蝙蝠眼时无法使用 RCON。
3. `beserver_x64.cfg` 文件（如果使用 32 位则为 `beserver.cfg`）会添加到 `/home/container/battleye/launch`，内容如下：
```
RConPassword your_rcon_password
RConPort your_rcon_port
```

___

### 安装工坊模组

服务器主机可能希望通过安装大型和/或常见的模组来节省空间并避免下载问题。不幸的是，Arma 只允许从服务器二进制文件下游的目录加载模组（例如 `/home/container/*`。Docker 的限制不允许 Pterodactyl 将挂载挂载挂载到 `/home/container/*`。我能想到的唯一解决办法是创建一个符号链接，目标地点不在这个位置。如果有人知道解决办法，请发起问题告诉我们。

___

### 推荐的预设修改

以下是导入面板后，您可以对预设进行的强烈推荐的变量修改。在查看此预设时，只需进入预设编辑器的“变量”标签页即可进行这些更改。

#### 默认 Steam 用户名和密码

- 为了方便部署服务器（**或如果您使用的是 WHMCS**），建议将默认值“Steam Username”和“Steam Password”编辑到您专用于托管的 Steam 账户中。这将使所有新安装的服务器使用这些凭据。**请勿**将这些字段对最终用户可见，以便他们使用自己的Steam账户;小组会用**纯文本**保存他们的Steam凭证，这对安全和隐私来说是绝对不行的。

#### 限制最多玩家数量

- 如果您想限制可加入客户端服务器的最大玩家数量，可以更改“Max Players”变量的权限，使客户端只能查看该值（不能编辑）。默认值也可以更改，或者根据需要在各服务器之间单独更改。
___

### 如何更新预设

如果你的配电盘上已经安装了 Arma 3 预设，在升级到这台预设之前，有几点需要考虑：
- 启动命令已更改，但 Pterodactyl 目前不会在您所有现有服务器上更新此命令。服务器仍会使用旧的启动命令启动，但新的 HTML Modlist 功能将无法正常工作，配置文件将使用已弃用的变量。服务器需要通过“启动”选项卡手动更新到新的启动命令。
- 启动变量已被彻底重组。虽然大多数重要的现有变量保留了环境变量的名称，但它们的许多标题和顺序都进行了调整。仅仅用这个预设更新现有的预设可能会导致启动变量严重乱序且杂乱无章。因此，建议采取以下步骤以避免这种情况：
  1. 把你现有的Arma 3 预设名字改成“Arma 3（旧版）”。
  2. 将此更新后的预设作为新的预设安装在你的 Nest 中。
  3. 可以随心所欲地做预设的改装。（见 [Recommended Egg Modifications](#recommended-egg-modifications)）
  4. 通过启动标签将所有现有 Arma 3 服务器更改为新的预设。
  5. 删除旧的预设。
