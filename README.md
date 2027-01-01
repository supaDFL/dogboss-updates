# 神吞 DogBoss 0.9.135 · Coop2

「神吞设置」顶行可随时切换中文和 English。默认中文，每位玩家独立保存。物品、菜单、提示、字幕和传记均已支持英文。联机前请全员更新并启用神吞，等齐再开新局。带有神吞物品或神殿的存档请在全员同版且启用的环境中继续。

## 安装和升级

退出游戏，备份存档与模组文件。此仓库只提供更新文件。首次安装请向发布者获取完整包，将包内 BepInEx 合并到游戏根目录，保留 Together、CUCoreLib 和原有配置。

- **标准版**含七个游戏文件及一个启动更新组件。启用「踏上归途」和自动更新，等主菜单提示已下载后正常退出游戏，下次启动自动安装。使用早期 135 测试版时建议用正式包覆盖，启动组件本身需要手动安装。
- **无自动更新版**含同样的七个游戏文件。若曾安装标准版，启动前请将 BepInEx/patchers/DogBoss.Updates.dll 移出游戏目录，覆盖解压会保留旧组件。以后用完整包手动更新。
- **134 R4、正式 133 或 130** 用户可保留原更新器并开启自动检查。收到提示后正常退出并等待安装，再启动时会到 134 过渡版。再次收到提示后退出，等待安装完成后重启至 135。118 需先升到 130，多重启一次。过渡期间请勿进房或读档。
- **其他已登记旧版**可在关游戏后解压[旧版通用升级工具](https://raw.githubusercontent.com/supaDFL/dogboss-updates/main/DogBoss-Upgrade.zip)到游戏根目录，运行 DogBoss-Upgrade.cmd，等出现 update completed 再启动。若提示 Unknown build 或旧工具缺失，请改用完整包。
- 从旧版升级七个游戏文件后，如需继续自动更新，请关游戏并将[启动更新组件](https://raw.githubusercontent.com/supaDFL/dogboss-updates/main/DogBoss-Updates.zip)解压到游戏根目录。该 ZIP 只含 BepInEx/patchers/DogBoss.Updates.dll。Together Defense 分发只需七个游戏文件，包含 Providence。

## Installation and updates

Select English in the top row of 神吞设置. Each player can choose independently. Update and enable the mod for everyone before starting a new game or loading a modded save.

Close the game and back up your saves and mod files. This repository hosts updates only. For a fresh installation, obtain a full package from the publisher and merge its BepInEx folder into your game directory. Keep Together, CUCoreLib and your settings.

- **Standard** includes the seven gameplay files and the startup updater. Enable both the mod and automatic updates. After the download notification, exit normally and restart to install.
- **No auto-update** contains the same seven gameplay files. When switching from Standard, move BepInEx/patchers/DogBoss.Updates.dll out of the game directory before launching. Extracting a ZIP leaves old files in place.
- **134 R4, 133 and 130** can use the existing updater. Exit when prompted and wait for installation before restarting. The first cycle takes you to an intermediate 134 build. Repeat to reach 135. Version 118 needs one extra cycle to reach 130 first. Wait until 135 before joining a room or loading a save.
- For other supported old builds, extract the [legacy upgrade tool](https://raw.githubusercontent.com/supaDFL/dogboss-updates/main/DogBoss-Upgrade.zip) into the game directory and run DogBoss-Upgrade.cmd with the game closed. For an unknown build, use the full package. To keep receiving automatic updates after a legacy upgrade, install the [startup updater](https://raw.githubusercontent.com/supaDFL/dogboss-updates/main/DogBoss-Updates.zip) separately.

## 核验 / Verification

BepInEx/DogBossUpdate/update.log 中的 Installed 0.9.135 表示安装完成，Current 0.9.135 表示七件匹配。The startup updater is installed separately from the seven gameplay files.

| File | SHA256 prefix |
| --- | --- |
| DogBoss.dll | FD4018AB |
| DogBoss.Updates.dll | 1E6D2F95 |
| DogBoss-0.9.135.zip | B1FB221D |
| DogBoss-0.9.135-NoAutoUpdate.zip | F914A703 |
| DogBoss-Updates.zip | 6C2C22FC |
| DogBoss-Upgrade.zip | 540D3DE9 |
