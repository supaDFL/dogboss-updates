# 神吞 DogBoss 0.9.133 · Coop2

主菜单悬停「神吞设置」可查看版本号。修复强化背水与站立保护同步、义肢命中、天神首杀掉落和更新中断恢复。联机前请确认房主和所有客机均显示 **神吞设置 v0.9.133**。

## 如何更新

- **正式 130**　保留更新器并启用自动更新。启动游戏，在主菜单等待更新提示，正常退出。等 BepInEx/DogBossUpdate/update.log 出现 Installed 0.9.133 后重启。只需一次更新，补丁约 2.1 MB。
- **0.9.118**　保留原更新器并启用自动更新。启动游戏，在主菜单看到提示后正常退出，等 update.log 出现 Installed 0.9.130。重启后按上一步更新至 133。两次安装都需要退出游戏。
- **129 及其他受支持的旧版本**　请重新下载[通用升级包](https://raw.githubusercontent.com/supaDFL/dogboss-updates/main/DogBoss-Upgrade.zip)。完全退出游戏，备份存档和原六件，将压缩包内容解压至游戏根目录，在 CasualtiesUnknown.exe 同目录双击 DogBoss-Upgrade.cmd。程序先将已知旧构建升级到 130，再从 130 升级到 133。出现 completed 后启动游戏。已装 130 会跳过第一步。

第一步支持从 112 RC4 到 129 的 22 套已登记构建。旧版通用包请重新下载，部分旧客户端无法自行切换清单。通用包 SHA256 为 D623B8C10FA0A13C6F4025FDC41441E9F5B1448CEC405F0577B30E98D8E8135B。

## 如何核实

若联机提示版本不同，请检查 update.log。Installed 表示完成安装，Current 表示六件匹配，Unknown build 表示本机六件未登记或混装，需向房主获取同一套文件。请保留 CUCoreLib 和已有的 mirror.txt。网络失败可重新运行，或向房主要离线升级包。

请勿将整个仓库解压进游戏。旧更新器的 latest.txt 仅供 118 迁移至 130，v2-130.txt 保留旧版至 130 的签名清单，v2.txt 提供 130 到当前版本的更新。
