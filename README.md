# DogBoss 联机版 0.9.123

这是公开的签名差分更新库，升级需要本机已有匹配的 DogBoss 文件。房主与客机请使用相同版本。保留 CUCoreLib。

## 从 0.9.114 自动升级

安装了原版更新器且启用自动检查的 0.9.114 玩家，启动游戏后等待主菜单提示「DoG更新成功,退出来应用最新版」。正常保存并彻底退出游戏，更新完成后重新打开。更新器先访问 GitHub，直连失败时尝试镜像。缓存可能导致暂时仍显示旧版本。

查看 BepInEx/DogBossUpdate/update.log 中的 Installed 0.9.123 或 Current 0.9.123。备份位于同目录的 backup 子目录。更新器核对发布签名和六个文件的输入、输出哈希。校验失败时保留旧文件，请勿混用不同构建。可在 BepInEx/config/dev.user.dogboss.cfg 的 [updates] 下设置 Enabled = false 关闭自动检查。镜像前缀由 BepInEx/DogBossUpdate/mirror.txt 指定。

## 其他旧版与离线更新

旧版更新器的默认清单只能对应一种起始版本。先完全退出游戏并备份存档和原六个 DLL。下载本仓库的 ZIP 并完整解压，确保游戏根目录里已安装本仓库 BepInEx 目录下的原更新器。打开游戏根目录的 PowerShell，设置 $feed 为解压后含 latest.txt 的目录。按下表选择步骤，逐次查看 update.log 确认成功再继续。

| 当前版本 | 需要按顺序使用的目录 |
| --- | --- |
| 0.9.112 RC4 | legacy → from-113 → 根目录 |
| 0.9.113 | from-113 → 根目录 |
| 0.9.114 | 根目录，也可直接自动更新 |
| 0.9.118 | from-118 |
| 0.9.123 | 已是最新版 |

仅运行适用于当前版本的行。将第一行的示例路径改为实际路径。

```powershell
$feed = 'D:\Downloads\dogboss-updates-main'
& '.\BepInEx\DogBossUpdate\DogBoss.Update.exe' --local "$feed\legacy" | Out-Null
& '.\BepInEx\DogBossUpdate\DogBoss.Update.exe' --local "$feed\from-113" | Out-Null
& '.\BepInEx\DogBossUpdate\DogBoss.Update.exe' --local "$feed" | Out-Null
& '.\BepInEx\DogBossUpdate\DogBoss.Update.exe' --local "$feed\from-118" | Out-Null
```

其他构建请向房主索取同版本完整包。不要把旧文件改名来套用补丁。

## 这次更新

- 修复配方和物品注册、入包同步、剥取与神吞掉落问题。片尾等待房主确认，重连后清理离场角色。
- 新增可生成 31 件物品、召唤三种 Boss 的调试面板。默认 F7，检测到 CU RedTeam Console 时自动切到 F5。跨层召唤可能影响战斗、掉落或存档，建议用测试档。
- 房主可通过「协助」把这两项功能临时授予一名本层玩家，也可随时撤销。普通客机默认只能浏览。已生成的物品和 Boss 不会随撤销消失。协助不提供房主身份或任意命令执行权限。
- 已做本机双端和升级测试，未覆盖六人全插件长局。
