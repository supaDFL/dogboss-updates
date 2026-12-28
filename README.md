# DogBoss 0.9.127 联机更新

房主和客机请一起更新。已开启自动更新的正式版 0.9.123 玩家请启动游戏，等主菜单提示更新成功，保存并完全退出，待安装完成后重新启动。游戏已在运行时，请在本局结束后重新打开游戏检查更新。

- 修复房间未发送神吞配方表时普通制作一直提示「正在同步房主配方」。客机仅在原版配方位置和内容都匹配时使用 Together 正常制作流程。扩展配方仍需房主支持，收到配方表后继续按房主顺序制作。
- 亵渎天神和神明吞噬者的本体基础血量按 0.9.125 调整。四档难度下天神单人血量依次为 9600、11520、13440、15360，神吞为 25000、30000、35000、40000。每增加一名玩家，额外增加单人基础血量的 40%。守卫血量不变。
- 神吞普通、冲刺啃咬伤害降至原来的 80%，关节判定不变。天神普通弹出血倍率调整为 7，双茧减伤 65%，守卫治疗每跳恢复本体血量上限的 0.25%。
- 保留 CUCoreLib。已在本机验证制作检查、索引转换、战斗数值及签名升级，尚未实测多人长局。


## 确认更新

在 BepInEx/DogBossUpdate/update.log 查找 Installed 0.9.127 或 Current 0.9.127。镜像缓存可能延迟。自动更新默认只匹配正式版 0.9.123。请保留原六个 DLL 和存档的备份，勿混装不同版本。

## 旧版离线升级

[下载本仓库 ZIP](https://github.com/supaDFL/dogboss-updates/archive/refs/heads/main.zip) 并完整解压。完全退出游戏，在游戏根目录打开 PowerShell。先确认已安装本仓库 BepInEx/DogBossUpdate 里的原版更新器，按实际路径修改 $feed。仅按表格中自己版本对应的一行，按顺序逐个选择更新目录，每步都查看 update.log 确认安装成功再继续。

| 已安装正式版 | 依次使用的目录 |
| --- | --- |
| 0.9.112 RC4 | legacy → from-113 → from-114 → 根目录 |
| 0.9.113 | from-113 → from-114 → 根目录 |
| 0.9.114 | from-114 → 根目录 |
| 0.9.118 | from-118 → 根目录 |
| 0.9.123 | 根目录 |
| 0.9.127 | 已是本版 |

以下示例适用于 0.9.123。旧版请将 $step 设为上表对应的子目录名，最后一步使用空字符串。

```powershell
$feed = 'D:\Downloads\dogboss-updates-main'
$step = ''
$source = if ($step) { Join-Path $feed $step } else { $feed }
& '.\BepInEx\DogBossUpdate\DogBoss.Update.exe' --local "$source" | Out-Null
Get-Content '.\BepInEx\DogBossUpdate\update.log' -Tail 5
```

测试版和其他构建请向房主获取匹配的完整安装包。公开仓库只提供签名差分和原更新器。
