# Arma Reforger

服务器版本目前被Arma开发者标记为抢先体验！请经常回来查看预设更新，随着服务器软件新增更多功能。***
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
            <a href="https://github.com/Soljian">
                <img src="https://avatars.githubusercontent.com/u/4036453" width="50px;" alt=""/><br /><sub><b>Soljian</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=Soljian" title="Contributor">💡</a>
        </td>
    </tr>
</table>
<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->

___

### 游戏简介

摘自Bohemia Interactive的[Website](https://reforger.armaplatform.com/)：
> 体验真实的冷战战斗，与朋友们一同为这座广袤的51平方公里中大西洋岛屿展开争夺——或者扮演游戏主持人，为他人创造属于你自己的场景。
___

### 预设功能

- 可配置为通过 SteamCMD 在启动时自动检查服务器更新。强制验证也可以配置。
- 可以在启动时下载并加载Arma Reforger Workshop的模组（需要手动编辑`config.json`文件）。
- 通过启动参数配置 `config.json` 文件中的多个常用设置：
  - 服务器名称、密码、场景ID、禁用第三人称、最大帧数等......
- Max Players 是可配置的，并且可以强制托管（参见 [Recommended Egg Modifications](#restrict-max-players)）。
- 支持[WHMCS](https://www.whmcs.com/)。

___

### 服务器端口

|端口 |默认 |协议 |必填 |注释 |
|---------|---------|---------|---------|---------|
|**游戏** |2001 |UDP |**是的** |面板中的主端口 |
|A2S |17777 |UDP |不 |Steam 查询 / 需要在 `config.json` 中进行额外配置 |
|RCON |19999 |UDP |不 |需要在 `config.json` 中进行额外配置 |

___

### 安装/系统要求

| |最低限度 |推荐 |
|---------|---------|---------|
|处理器 |近期的x86/64（AMD/Intel）处理器。不支持 ARM。|在未限制帧率的情况下，负载时最高可使用300-600%的CPU（设置为最大帧率以阻止）。|
|RAM |3328 MiB |6144-8192 MiB |
|存储 |5 GB |7-10 GB（或更多，取决于下载的模组数量）|
|网络 |如果节点位于 NAT 后面，则需要进行预设修改（\*参见 [Define Host Registered Bind Address](#define-host-registered-bind-address) | Wings 节点不在 NAT 后面 |
|游戏所有权 |启动或下载模组并非必需。|---- |

___

### 如何添加模组

目前，向服务器添加模组比较棘手，因为文档非常少，而且很难找到模组ID。希望未来情况会有所改善，但按照以下步骤操作就能让它正常工作：

1. 打开一份 Arma Reforger 客户端，订阅/下载你想添加到服务器的模组（目前我不知道有没有办法在不使用游戏的情况下找到模组 ID）。
2. 完成后，关闭游戏，进入电脑上的这个文件夹：`My Documents\My Games\ArmaReforger\addons\`
3. 随意打开每个文件夹，找出你想添加的模组，然后用文本编辑器打开它们的每个 `ServerData.json` 文件。
4. 然后，在服务器面板上打开 `config.json` 文件进行编辑。
5. 找到 `"mods": []`，并将其替换为以下内容：

```json
"mods": [
	{
		"modId": "591AF5BDA9F7CE8B",
		"name": "Capture & Hold",
		"version": "1.0.0"
	},
	{
		"modId": "9A51598BACFBFDE7",
		"name": "Explosive Goats Beta",
		"version": "0.5.42"
	}
]
```

6. 将 `modId` 更改为与您找到的 `ServerData.json` 文件顶部的 `id` 值相等。
7. 将 `name` 更改为等于 `ServerData.json` 文件顶部的 `name` 值。
8. 将 `version` 更改为与您找到的 `ServerData.json` 文件顶部的 `version` 值相等。
9. 对每个想添加的模组重复这个过程，就像上面所示一样复制粘贴 `{}` 的部分。确保每个 `{}` 部分后面都有 `,`，** 最后一项除外**。

服务器会在启动时自动下载并运行你指定的模组。对于添加场景的模组，你可以在 `ServerData.json` 文件中找到 `gameId` 的场景 ID。最后，如果某个模组更新了，你很可能需要更改 `version` 的数值以匹配其新版本。你可能还得删除 `addons/` 目录里的 mod 文件夹才能重新下载（关于这点的反馈褒贬不一）。

___

### 推荐的预设修改

以下是导入面板后，您可以对预设进行的强烈推荐的变量修改。

#### 定义主机注册绑定地址

由于面板当前的行为，如果节点位于 NAT 后面，`SERVER_IP` 不会返回其公网 IP 地址;它会返回其私有IP地址。不幸的是，目前 Arma Reforger **要求**服务器的公共 IP 地址必须在 `config.json` 中严格定义。如果你知道你的节点位于 NAT 后面（或者你发现节点的私有 IP 地址被添加到 `config.json`），你需要在导入后按照以下步骤编辑这个预设：

1. 作为面板管理员，请在 Nests 选项卡中找到并打开预设。
2. 在第一个标签页“配置”中，找到“进程管理”部分下的“配置文件”框。
3. 小心地（避免碰到其他东西），找到 `{{server.build.default.ip}}`，用你节点的公共 IP 地址替换它。如果正确操作，这条线现在应该会像这样：

```json
"publicAddress": "123.4.56.789",
```

#### 限制最多玩家数量

如果您想限制可加入客户端服务器的最大玩家数量，可以更改“Max Players”变量的权限，使客户端只能查看该值（不能编辑）。默认值也可以更改，或者根据需要在各服务器之间单独更改。