# RuneScape：龙之荒野

一个专为RuneScape： Dragonwilds打造的Pterodactyl 预设专用服务器。

## 作者 / 贡献者

<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
    <tr>
        <td align="center">
            <a href="https://github.com/BradSainty">
                <img src="https://avatars.githubusercontent.com/u/68851061" width="50px;" alt=""/><br /><sub><b>Brad Sainty</b></sub>
            </a>
            <br />
            <a href="https://github.com/pterodactyl/game-eggs/pull/507" title="Codes">💻</a>
        </td>
        <td align="center">
            <a href="https://github.com/CobraTrinity">
                <img src="https://avatars.githubusercontent.com/u/478033" width="50px;" alt=""/><br /><sub><b>CobraTrinity</b></sub>
            </a>
            <br />
            <a href="https://github.com/pterodactyl/game-eggs/pull/670" title="Codes">💻</a>
        </td>
        <td align="center">
            <a href="https://github.com/lbzepoqo">
                <img src="https://avatars.githubusercontent.com/u/49586590" width="50px;" alt=""/><br /><sub><b>lbzepoqo</b></sub>
            </a>
            <br />
            <a href="https://github.com/pterodactyl/game-eggs/pull/670#pullrequestreview-6102376167" title="Contributor">💡</a>
        </td>
        <td align="center">
            <a href="https://github.com/PetitCastor">
                <img src="https://avatars.githubusercontent.com/u/82819574" width="50px;" alt=""/><br /><sub><b>PetitCastor</b></sub>
            </a>
            <br />
            <a href="https://github.com/pterodactyl/game-eggs/commits?author=PetitCastor" title="Maintains">🔨</a>
        </td>
    </tr>
</table>
<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->

## 服务器要求

|资源 |推荐 |
|----------|-------------|
|RAM |2GB 基础 + 每位播放器 1GB |
|CPU |现代x86-64 CPU。一些没有 SSE4.2/AVX 的虚拟化 CPU 型号被报告会出现故障;如果服务器在启动时崩溃，请将你的虚拟机 CPU 类型设置为 `host`。|
|球员 |最多6 |

## 配置

### 必填

**拥有者ID**：你在游戏中的RuneScape： Dragonwilds玩家ID。这是游戏内设置菜单底部的32个字符代码。这**不是**你的Steam ID;Steam ID 被游戏接受，但会让世界失去拥有者。

服务器在设置所有者 ID 之前不会创建世界。在此之前，画面会保持在面板中的“开始”状态;这是意料之中的，不是假装。

**服务器名称**：您的服务器名称。游戏内服务器浏览器只显示前16个字符。

**默认世界名称**：服务器在首次启动时创建的世界中的名称。不允许使用逗号、双引号和反斜杠，因为游戏会在逗号处截断名字。

**管理员密码**：必填，8至64个字符。允许除所有者以外的玩家管理服务器。请勿在这里重复使用世界密码，否则所有加入的玩家都会获得管理员权限。

### 可选

> **世界管理需要 Beacon 端口。** 游戏通过一个独立的 UDP 信标 端口 管理世界设置，而不是游戏 端口。没有分配，所有者和管理员无法管理整个世界。参见 [Server Ports](#server-ports)。

预设传递的值会在每次启动时应用。游戏不会把它们写回 `RSDragonwilds/Saved/Config/LinuxServer/DedicatedServer.ini`，所以别指望能在那里看到它们。管理员密码是例外：Wings 会在每次启动前把它写进那个文件里，这样它就不会出现在服务器的命令行里，而游戏会把这个命令打印到控制台和 `Saved/Logs` 上。

**世界密码**：加入世界所需的密码。留空以供公众访问。

**额外参数**：额外的启动标志。只有面板管理员能更改它们，因为有些虚幻标志（比如 `-EngineIni=` 或 `-IniFile=`）会让服务器加载其他配置文件。面板所需的日志标志已经包含在启动命令中。

只有在你特别需要绑定到某个特定 IP 且你的网络环境支持时才使用 `-multihome`。Pterodactyl已经将服务器绑定到其分配位置。

## 找到你的世界

在游戏里，进入“世界”界面的“公开”标签，搜索你的确切世界名（区分大小写）。

## 服务器 端口

**游戏** 端口 是根据服务器的主分配自动设置的。**信标** 端口 需要在同一 IP 上分配自己的资源;将 **Beacon 端口** 变量设置为匹配。Jagex官方服务器镜像([runescape/rsdw-dedicated](https://github.com/runescape/rsdw-dedicated))发布了两份端口。

|端口 |默认 |协议 |目的 |
|------|---------|----------|---------|
|游戏 |7777 |UDP |主游戏流量 |
|Beacon |8888 |UDP |世界设置信标（Jagex 默认：游戏 端口 + 1111）|

## 重启

停止服务器可以干净利落地关闭它，但并不能拯救世界([runescape/rsdw-dedicated#28](https://github.com/runescape/rsdw-dedicated/issues/28))。服务器每5分钟自动存档，玩家离开时也会自动存档，所以在线重启时最多会损失5分钟的进度。当服务器为空时重新启动。
