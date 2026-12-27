# SourceCoop

### 预设作者 / 贡献者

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
    </tr>
</table>
<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->

---

## 服务器描述

摘自他们的[Github](https://github.com/ampreeT/SourceCoop)：
> SourceCoop 是一款仅限合作服务器端的多人源引擎游戏（如《黑山》）模组，允许玩家在单人战役或地图上共同游玩。

> [!重要]
>
> 这个预设***仅*** 支持官方黑山地图，但它也很容易修改以支持自定义 BM 地图（详情见 [Manual Configuration Topics](#manual-configuration-topics)）。
>
> 支持其他Source引擎游戏（例如：HL2）未来可能会加入SourceCoop和本预设，但目前Black Mesa是唯一正式支持的游戏。

## 预设功能

- 通过启动变量配置服务器基本设置。这包括：
  - 服务器名称
  - 最大球员数
  - 服务器密码
    - 注意：客户端可能需要在控制台中输入 `password <your_password>` 才能加入。
  - 起始地图
  - 以及启用友军误伤
- 通过“[高级] 启用 `mod_forcetouchdata`” 启动变量修复了 Linux 上部分地图可能崩溃的问题。
  - 详情请参见 SourceCoop [issue #121](https://github.com/ampreeT/SourceCoop/issues/121)。
- 微调 SourceCoop 及其依赖项的版本/构建下载（在 SourceCoop 更新时很有帮助）。

## 安装/系统要求

| |最低限度 |推荐 |
|---------|---------|---------|
|处理器 |近期的x86/64（AMD/Intel）处理器。不支持 ARM。|---- |
|RAM |512 MiB |2048-4096 MiB |
|存储 |29696 MiB |32768 MiB |
|游戏所有权 |完全不是必须的。|---- |

## 服务器端口

- 默认服务器端口如下所示，但它们可以自由更改。
- RCON 会共享游戏端口，只有当服务器所有者启用或使用 RCON 时才需要。

|端口 |默认 |协议 |
|---------|---------|---------|
|游戏 |27015 |UDP |
|RCON |（与游戏相同）|TCP |

## 手动配置主题

以下是涵盖预设不自动处理的手动配置操作的多个主题，这些步骤可能对服务器所有者有用：

### 附加配置。/ 插件 / 插件

这一点在他们的[Github](https://github.com/ampreeT/SourceCoop)中得到了最好的记录：

- [Features & Configuration](https://github.com/ampreeT/SourceCoop/wiki/Features-&-Configuration)
- [Workshop & Plugins](https://github.com/ampreeT/SourceCoop/wiki/Server-running-tips)

### 自定义地图

如上所述，这个预设正式只支持官方的黑山地图。不过，通过编辑预设的“起始地图”启动变量，将输入规则仅设为 `required|string` 来加载自定义地图。这将允许输入自定义地图名称。[Here is a link](https://steamcommunity.com/sharedfiles/filedetails/?id=2375865650) 添加到当前（由 SourceCoop 支持的）自定义地图列表。

### 不同的游戏/构建

如上所述，这个预设只在形式上支持游戏《黑山》。不过，支持不同游戏的不同版本 SourceCoop 可以通过“[高级] SourceCoop 发布构建标签”启动变量安装。此标签应与发布资源名称中的文本匹配。不过要让它正常工作，还需要对预设进行大量手动改装。
