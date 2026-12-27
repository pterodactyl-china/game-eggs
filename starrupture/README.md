# StarRupture

《StarRupture》是一款第一人称开放世界基地建设游戏，拥有高级战斗和大量探索元素。在这颗崇高且不断变化的星球上，单人或组队游玩，开采和管理资源，打造复杂的工业系统，并与成群的外星怪物作战。

> ⚠️ **注意：** 服务器软件仍处于试验阶段。预计未来更新中可能会有一些问题！
## 撰稿人

|姓名 |GitHub 个人资料 |
|------------|-----------------------------------------|
|脑头 |https://github.com/brainshead |
|SavageCore |https://github.com/SavageCore |

## 服务器端口

StarRupture 需要 1 个端口：

|端口 |默认 |
|------|---------|
|游戏 |7777 |

这可以更改为任何端口。

## 系统要求

|类型 |内存 |存储 |
|-------------|--------|---------|
|极简|6 GB |25 GB |
|推荐 |12~16+ GB |40 GB+ |

## 配置文件

|文件 |目的 |路径 |
|---------------------|------------------------------|--------------------------------------------|
|DSSettings.txt |用于保存管理的服务器配置 |/home/container/DSSettings.txt |
|Password.json |管理员密码配置 |/home/container/Password.json |
|PlayerPassword.json |服务器加入密码配置 |/home/container/PlayerPassword.json |
| .pteroignore |备份期间忽略的文件/文件夹 |/home/container/.pteroignore |

非官方文档：https://wiki.starrupture-utilities.com/en/dedicated-server/configuration

---

## 配置

# 设置方法

配置服务器有两种方式：通过 **面板**（推荐）或**游戏内**。选择一种方法并始终遵循它。

---

## 方法1：面板配置（推荐）

此方法使用Pterodactyl面板和DSSettings.txt进行所有配置。这是推荐的方法，因为设置会在服务器重启后持续存在，而且游戏内管理系统存在已知漏洞，比如清除存档和更改管理员密码。阅读更多：https://wiki.starrupture-utilities.com/en/dedicated-server/Vulnerability-Announcement

> ⚠️ **重要提示：** 在进行配置更改前请务必停止服务器。

### 密码设置

> ⚠️ **警告：** 任何知道你IP和端口的人如果未设置密码，都可以加入你的服务器！

#### 自动设置（推荐）

如果您在安装服务器前在**启动**选项卡中设置了`[SERVER] Admin Password`和`[SERVER] Player Password`变量，安装过程中会自动创建密码文件。

#### 手动设置

如果您在安装过程中没有设置密码，可以手动创建密码：

1. 访问 https://starrupture-utilities.com/passwords
2. 同时生成管理员密码和播放器密码
3. 在容器根目录(`/home/container/`)创建 `Password.json`，并粘贴生成的内容
4. 在容器根目录(`/home/container/`)创建 `PlayerPassword.json`，并粘贴生成的内容
5. 启动服务器

### 存档游戏设置

预设通过面板的 **启动**选项卡自动管理 `DSSettings.txt`。

|面板选项 |DSSettings.txt 关键 |描述 |
|----------------------------|--------------------|----------------------------------------------------------------|
|`[SERVER] Session Name` |`SessionName` |存档会话名称（最多20字符） |
|`[SERVER] Save Interval` |`SaveGameInterval` |自动保存之间的时间（秒）（例如，`300` = 5 分钟）|
|`[SERVER] Start new Savegame` |`StartNewGame` |`true` 创建新世界（仅使用一次！）                 |
|`[SERVER] Load saved Game` |`LoadSavedGame` |`true` 启动时加载已有存档 |
|`[SERVER] Savegame Name` |`SaveGameName` |要加载的存档文件名（例如 `AutoSave0.sav`） |

### 创造新世界

> ⚠️ **重要提示：** 只在初始世界创建时启用 `Start new Savegame`——创建后立即禁用！

1. 停止服务器
2. 进入面板中的**启动**选项卡
3. 将 `[SERVER] Load saved Game` 设置为 `false`
4. 将 `[SERVER] Start new Savegame` 设置为 `true`
5. 启动服务器并等待其加载完成
    1. 使用服务器的WAN IP和端口加入
    2. 按 ESC 打开菜单，然后选择“保存”。这将指示服务器将文件保存到 `StarRupture\Saved\SaveGames\SessionName`
    3. 断开与服务器的连接
6. 停止服务器
7. 将 `[SERVER] Load saved Game` 设置为 `true`
8. 将 `[SERVER] Start new Savegame` 设置为 `false`
9. 启动服务器——你的世界现在每次启动都会自动加载

### 加载现有存档

1. 停止服务器
2. 进入面板中的**启动**选项卡
3. 将 `[SERVER] Load saved Game` 设置为 `true`
4. 将 `[SERVER] Start new Savegame` 设置为 `false`
5. 将 `[SERVER] Savegame Name` 设置为与你的存档匹配（例如 `AutoSave0.sav`）
6. 将 `[SERVER] Session Name` 设置为与会话文件夹名称匹配（例如 `StarRuptureServer`）
7. 启动服务器

---

## 方法二：游戏内配置

这种方法利用了游戏内置的**管理服务器**功能。只有在你遇到DSSettings.txt问题并且知道上述漏洞时才使用这种方法。

> ⚠️ **重要提示：** 要使此方法有效，`DSSettings.txt` 必须**不存在**。关闭服务器，如果存在就删除。如果有加载旋转器，尝试连接时你会卡在加载旋转器上。您还必须在**启动**选项卡的启动参数中移除`-RCWebControlDisable`和`-RCWebInterfaceDisable`。

### 密码设置

1. 启动您的服务器
2. 打开 StarRupture 游戏客户端
3. 从主菜单中选择**管理服务器**并连接到您的服务器
4. 提示时，配置**管理员密码**
5. 点击 **更改密码**以设置玩家加入密码

### 存档管理

1. 启动您的服务器
2. 打开 StarRupture 游戏客户端
3. 从主菜单中选择**管理服务器**并连接到您的服务器
4. 使用游戏内界面创建新世界或加载现有存档

> ⚠️ **注意：** 使用此方法时，每次服务器重启时，你都需要通过游戏内界面加载存档。
