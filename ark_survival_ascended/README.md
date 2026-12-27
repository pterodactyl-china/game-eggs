# ARK：生存：升华

Steam 描述：
ARK通过Unreal Engine 5从零开始重新构想，迈向下一代电子游戏技术！组建部落，驯服并繁育数百种独特的恐龙和原始生物，探索、制作、建造，并一路战斗，攀登食物链顶端。你的新世界在等着你！

### 作者 / 贡献者
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
    <tr>
        <td align="center">
            <a href="https://github.com/dagbs">
                <img src="https://avatars.githubusercontent.com/u/133905860" width="50px;" alt=""/><br /><sub><b>血样</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=dagbs" title="Codes">💻</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=dagbs" title="Maintains">🔨</a>
        <td align="center">
            <a href="https://github.com/gOOvER">
                <img src="https://avatars.githubusercontent.com/u/116325" width="50px;" alt=""/><br /><sub><b>gOOvER</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=gOOvER" title="Codes">💻</a>
        </td>
        <td align="center">
            <a href="https://github.com/hackles">
                <img src="https://avatars.githubusercontent.com/u/30584261" width="50px;" alt=""/><br /><sub><b>heckler</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=hackles" title="Codes">💻</a>
        </td>
        </td>
        <td align="center">
            <a href="https://github.com/Log1x">
                <img src="https://avatars.githubusercontent.com/u/5745907" width="50px;" alt=""/><br /><sub><b>Brandon</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=Log1x" title="Codes">💻</a>
        </td>  
        <td align="center">
            <a href="https://github.com/Ballaual">
                <img src="https://avatars.githubusercontent.com/u/38478976" width="50px;" alt=""/><br /><sub><b>Alexander Ballauf</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=Ballaual" title="Codes">💻</a>
        </td> 
        <td align="center">
            <a href="https://github.com/MachinegunMarty">
                <img src="https://avatars.githubusercontent.com/u/20025119" width="50px;" alt=""/><br /><sub><b>机枪Martyf</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=MachinegunMarty" title="Contributor">💡</a>
        </td>
        <td align="center">
            <a href="https://github.com/That411Guy">
                <img src="https://avatars.githubusercontent.com/u/100328348" width="50px;" alt=""/><br /><sub><b>That411Guy</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=That411Guy" title="Codes">💻</a>
        </td>         
    </tr>
</table>
<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->

---
## 故障排除

1) 试着在全新安装时不装任何模组启动服务器。

2) 如果有崩溃日志，它们会在 `ShooterGame/Saved/Crashes/UECC-Windows-*/CrashContext.runtime-xml` 的文件中查看到

### 崩溃标识符

崩溃时要么会停止服务器，要么显示 0-5% 的 CPU 使用率。
这个数字是指内存/内存使用情况。

1) 服务器在大约 500MB 崩溃，很可能是配置问题或者安装损坏。

2) 服务器在 750MB 左右崩溃很可能是命令行问题。

3) 服务器在大约1GB时崩溃，很可能是MOD冲突或者SavedArks文件损坏。


## 已知问题

1) Proxmox 虚拟机：您需要将处理器类型更改为 `Host`（默认：kvm64）

2) ARK的维基大量引用了A：SE，而且并非所有功能都在A：SA中可用。

## 推荐服务器设置

### 最小内存

这个服务器在默认地图上没有玩家的情况下运行，大约需要 11GB 内存。

参见以下内容 - <https://ark.wiki.gg/wiki/Dedicated_server_setup#RAM>

## 服务器端口

|端口 |默认 |
| --------------- | ------- |
|游戏 |7777 |
|RCON（可选）|37015 |
