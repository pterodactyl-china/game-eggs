# 伊卡洛斯

注意：服务器版本目前被开发者标记为测试版。***
___

### 作者 / 贡献者

<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
    <tr>
        <td align="center">
            <a href="https://github.com/BolverBlitz">
                <img src="https://avatars.githubusercontent.com/u/35345288" width="50px;" alt=""/><br /><sub><b>BolverBlitz</b></sub>
            </a>
            <br />
            <a href="https://github.com/BolverBlitz" title="Codes">💻</a>
            <a href="https://github.com/BolverBlitz" title="Maintains">🔨</a>
        </td>
        <td align="center">
            <a href="https://github.com/Red-Banana-Official">
                <img src="https://avatars.githubusercontent.com/Red-Banana-Official" width="50px;" alt=""/><br /><sub><b>Red-Banana-Official</b></sub>
            </a>
            <br />
            <a href="https://github.com/Red-Banana-Official" title="Codes">💻</a>
        </td>
    </tr>
</table>
<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->

___

### 游戏简介

《伊卡洛斯》是一款基于游戏的生存游戏，最多支持8名合作玩家或单人玩家，大部分游戏过程发生在限时任务中。玩家接受任务，在环绕行星运行的空间站执行任务，并降落到其地形上尝试完成目标。任务计时器结束后，投放舱返回空间站。如果玩家未能及时返回，他们的工作坊物品会被留在地面，进度也会随之丢失。
游戏也支持开放世界，无需重置。

___

### 预设功能

- 目前通过 wine 运行服务器的 Windows 版本。
- 重启时自动更新。

___

### 服务器端口

- 默认服务器端口如下所示，但这三个端口都可以自由更改。
- 客户端通过游戏中的服务器列表进行连接。

|端口 |默认 |协议 |
|---------|---------|----------|
|游戏 |17777 |UDP |
|查询 |27015 |UDP |

___

### 安装/系统要求

|          |推荐 |额外信息 |
|-----------|--------------|-------------|
|处理器 |近期的x86/64（AMD/Intel）处理器。不支持 32 位或 ARM。|未经证实的报告说，启用后 RCON 会占用更多 CPU，但我自己还没能复制。|
|内存 |8-16 GB |
|存储 | 14 GB（或更多，视存档大小或频率而定）|

___

#### 保存文件和自定义设置位置

您可以通过在 start参数中添加 `-UserDir=` 来定义自定义设置指令。[More Info](https://github.com/RocketWerkz/IcarusDedicatedServer/wiki/Server-Config-&-Launch-Parameters#-userdir)

#### 服务器游戏设置

[Server-Config & Launch-Parameters](https://github.com/RocketWerkz/IcarusDedicatedServer/wiki/Server-Config-&-Launch-Parameters)
