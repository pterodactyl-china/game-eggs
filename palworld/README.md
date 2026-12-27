# Palworld

### Steam 描述
在这款全新的多人开放世界生存与制作游戏中，与名为“伙伴”的神秘生物战斗、刷怪、建造并携手合作！

### 作者 / 贡献者
<table>
    <tr>
        <td align="center">
            <a href="https://github.com/Ballaual">
                <img src="https://avatars.githubusercontent.com/u/38478976" width="50px;" alt=""/><br /><sub><b>Alexander Ballauf</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/issues/2669#issuecomment-1900216079" title="Codes">💻</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=Ballaual" title="Maintains">🔨</a>
        </td>
        <td align="center">
            <a href="https://github.com/QuintenQVD0">
                <img src="https://avatars.githubusercontent.com/u/67589015" width="50px;" alt=""/><br /><sub><b>QuintenQVD0</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/issues/2669#issuecomment-1899999796" title="Codes">💻</a>
        <td align="center">
            <a href="https://github.com/hackles">
                <img src="https://avatars.githubusercontent.com/u/30584261" width="50px;" alt=""/><br /><sub><b>heckler</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/issues/2669#issuecomment-1900043987" title="Contributor">💡</a>
        </td>
        </td>
        <td align="center">
            <a href="https://github.com/danny6167">
                <img src="https://avatars.githubusercontent.com/u/388231" width="50px;" alt=""/><br /><sub><b>Daniel Barton</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/issues/2669#issuecomment-1900100992" title="Codes">💻</a>
        </td>  
        <td align="center">
            <a href="https://github.com/Rodhin">
                <img src="https://avatars.githubusercontent.com/u/13395074" width="50px;" alt=""/><br /><sub><b>Rodhin</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/issues/2669#issuecomment-1900153550" title="Codes">💻</a>
        </td> 
        <td align="center">
            <a href="https://github.com/B0rbor4d">
                <img src="https://avatars.githubusercontent.com/u/33213807" width="50px;" alt=""/><br /><sub><b>B0rbor4d</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/issues/2669#issuecomment-1900213758" title="Contributor">💡</a>
        </td>
        <td align="center">
            <a href="https://github.com/Simsz">
                <img src="https://avatars.githubusercontent.com/u/12779829" width="50px;" alt=""/><br /><sub><b>Zach</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/issues/2669#issuecomment-1899954711" title="Contributor">💡</a>
        </td>         
    </tr>
</table>

## 已知问题 / 常见问题

1) 我该如何将现有的合作世界迁移到专用服务器？<br>
-> 合作模式和专用服务器使用不同的玩家ID，所以复制存档会重置你的角色。用 [Physgun](https://physgun.com/) 的免费 [Palworld Save Converter](https://physgun.com/tools/palworld-save-converter/) ——它完全在浏览器里运行（不上传任何文件，支持1.0存档），能完整保留你的角色、伙伴、公会和基地。

2) 服务器不会显示在“社区服务器”选项卡中。<br>
-> 这是一个已知问题，希望开发者能尽快修复。最好的选择是通过IP和密码连接。

3) 服务器存在内存泄漏。<br>
-> 这也是他们所知道的问题。<br>
-> `bEnableInvaderEnemy` 选项似乎对当前 RAM 使用量有巨大影响。禁用它可能是 choice.<br>
->提示：每6小时安排一次服务器重启。你可以根据你的系统调整这个数值！<br>

4) 服务器未显示在 Steam 服务器列表中。<br>
-> 目前且可能永远不会支持。

5) 服务器重启时配置文件会被删除/重置。<br>
-> 编辑配置文件前务必先完全停止服务器。否则所有更改都不会被保存。
## 推荐服务器设置

### RAM

由于至少一次内存泄漏，服务器需要大约 16-32GB 内存。<br>
说到[official documentation](https://tech.palworldgame.com/dedicated-server-guide)，你可以用8GB启动服务器，但内存很快就会耗尽。<br>
最低应该是 16GB，但目前比较推荐 32GB。<br>

### CPU

Intel / AMD 处理器，至少有 4 核。

### 存储

截至2024年1月19日，服务器需要大约5GB的存储容量。这可能会随着更多内容或更新而延续。

## 服务器端口

|端口 |默认 |
| --------------- | ------- |
|游戏 |8211 |
|RCON（可选）|25575 |

RCON 端口无需分配。

### 更新

1. 更新你的预设
2. 将所有已创建服务器的启动更新到现在随预设附带的服务器
3. 然后点击重新安装，因为解析器应用需要下载
4. 因为 Palworld 的开发者在 v0.1.5.0 时忘了在配置里添加新的 `bShowPlayerList` 密钥，所以你需要自己添加它。也许以后会修复这个问题。其默认值为 False

配置结束示例：`bUseAuth=True,bShowPlayerList=False,BanListURL="https://api.palworldgame.com/api/banlist.txt")`

### 变量解析

目前发布的解析器应用能够编辑截至 2024 年 2 月 1 日 Palworld 配置文件中存在的所有变量。

然而，预设中只存在最基本且必要的变量。
需要更多变量的玩家则需要自己添加。

查看与哪个变量 [Here](https://github.com/QuintenQVD0/Palword-server-config-parser?tab=readme-ov-file#key-with-variables) 匹配的键列表

**不存在的变量会自动跳过解析，因此您无需担心它会清空配置文件**

### 质子

有一个特殊的预设，使用原生linux版本的Proton，附带`winmm.dll`和`RE-UE4SS`，所以对于想运行模组的人来说是可行的。

请记住，这个预设控制台输出坏了（多亏了 Proton / WINE），所以你只能看到解析器的输出。RCON 控制台依然能用。


### 配置

配置位于以下路径：`Pal/Saved/Config/LinuxServer/PalWorldSettings.ini`，或者如果您运行的是Proton 预设，则为`Pal/Saved/Config/WindowsServer/PalWorldSettings.ini`

