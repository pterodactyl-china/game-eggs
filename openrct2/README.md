# OpenRCT2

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
        </td>
        <td align="center">
            <a href="https://github.com/parkervcp">
                <img src="https://avatars.githubusercontent.com/u/1207679" width="50px;" alt=""/><br /><sub><b>parkervcp</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=parkervcp" title="Codes">💻</a>
            <a href="https://github.com/parkervcp/eggs/commits?author=parkervcp" title="Contributor">💡</a>
        </td>
        <td align="center">
            <a href="https://github.com/janisozaur">
                <img src="https://avatars.githubusercontent.com/u/550290" width="50px;" alt=""/><br /><sub><b>janisozaur</b></sub>
            </a>
            <br />
            <a href="https://github.com/OpenRCT2/OpenRCT2/commits?author=janisozaur" title="Codes">💻</a>
            <a href="https://github.com/OpenRCT2/OpenRCT2/commits?author=janisozaur" title="Contributor">💡</a>
        </td>
    </tr>
</table>
<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->

___
### 游戏简介
摘自OpenRCT2的[Website](https://openrct2.io/)：
> OpenRCT2 是《过山车大亨 2》（RCT2）的开源重现版本，通过新增功能扩展游戏，修复漏洞并提高游戏限制。游戏玩法围绕建造和维护一座包含游乐设施、商店和设施的游乐园展开。玩家必须努力盈利并保持公园的良好声誉，同时让游客满意。OpenRCT2 支持场景模式和沙盒模式。场景要求玩家在限定时间内完成特定目标，而沙盒模式则允许玩家建造更灵活的乐园，且可选择无限制或无资金限制。
___
### 服务器端口
|端口 |默认（TCP） |
|---------|---------|
|游戏 |11753 |

___
### 安装/系统要求

| |最低 |
|---------|---------|
|处理器 |x86/64（\*multiarch 可能支持开发版本，但尚未测试） |
|RAM |256-512 MiB（取决于 # 的客户端数量和公园大小）|
|存储 |110 MB（*如果从源代码构建，可能需要更多*）|
|RCT2 文件 |**不需要** |

___
### 保存文件
保存文件和自动保存位于此目录中：
```
/home/container/ServerData/save/
```
如果启用了“加载最新自动保存”启动变量，且存在 `autosave/` 目录，服务器将加载最新的自动保存，而非指定的保存文件。
___
### 控制台命令
在 Pterodactyl 中加入对交互式程序控制台命令的支持之前，通过面板控制台输入命令无效（参见 [pterodactyl/panel#3712](https://github.com/pterodactyl/panel/issues/3712) issue issue）。
___
### 成为服务器管理员
不幸的是，由于控制台命令目前无法注册，成为服务器上的第一个管理员需要采取以下步骤：
1. 确保“日志服务器操作”启动变量设置为“true”。
2. 启动服务器并用你想设管理员的客户端加入服务器。
3. 打开 `ServerData/serverlogs/<Server Name>/<Latest Date>.txt`，复制客户端用户名旁的 SHA1 哈希值（也要注意用户名）。
4. 然后，打开 `ServerData/users.json`。把哈希粘贴到“hash”值里，把“name”改成客户端的用户名，然后保存文件。
5. 重启服务器，重新加入，你应该就是管理员了！

成为管理员后，如果你愿意，可以使用游戏内的用户管理窗口更轻松地添加额外的管理员（或组）。
___
### 已知问题
以下是已知在 Pterodactyl 上运行 OpenRCT2 时独有的问题，但很可能只能通过 OpenRCT2 的进一步开发或更新来修复。
- 在服务器上配置密码会阻止非管理员客户端在其客户端中输入密码以进行连接;它只是把它们切断了联系。管理员客户端仍然可以正常加入。（参考期 [OpenRCT2/OpenRCT2#16396](https://github.com/OpenRCT2/OpenRCT2/issues/16396)）
- 你很少会遇到服务器启动时因为“浮点异常（核心倾存）”错误而崩溃的情况。如果你有这种情况，请通过以下操作帮助 OpenRCT2 开发：
	1. 在服务器启动命令开头添加以下内容：`SEGFAULT_SIGNALS=fpe LD_PRELOAD=/lib/x86_64-linux-gnu/libSegFault.so `
	2. 启动服务器。如果启动正常，就不会有额外的打印。如果崩溃，它会向控制台打印堆栈跟踪。
	3. 如果发生崩溃，复制整个堆栈跟踪，并保存到日志共享网站（比如 [Hastebin](https://www.hastebin.com)）。
	4. [Open a new Bug Report Issue with OpenRCT2](https://github.com/OpenRCT2/OpenRCT2/issues/new?assignees=&labels=bug&template=bug_report.yaml)，并与他们分享你的日志。
