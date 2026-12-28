# DogBoss 0.9.129 归途配方与物品显示修复

- 关闭「踏上归途」后，25 条扩展配方不再显示，也无法制作或通过传记学习。原版 140 条配方的解锁条件保持不变。重新开启后，扩展配方按原有条件显示。
- 联机以房主的归途设置为准。客机收到房主状态前会暂时隐藏扩展配方。
- 修复拾取、丢弃或角色体型变化后物品变小的问题。灾虫长刀和圣火灾虫长刀恢复原有大小，极乐之庇护的穿戴尺寸、盾牌和甲片的背包图标比例也已修复。

## 自动更新

请房主和客机一起更新。正式版 0.9.128 启用自动更新后，启动游戏并停留在主菜单。看到更新成功提示后正常退出，待安装完成再重开。请保留 CUCoreLib 和原更新器。

在 BepInEx/DogBossUpdate/update.log 中查找 Installed 0.9.129 或 Current 0.9.129。镜像缓存可能延迟，请稍后重试。旧版按下表逐步升级。若安装过同版本的测试包，请向房主获取正式六件包并整套替换。操作前备份原六个 DLL 和存档。

## 旧版离线升级

[下载本仓库 ZIP](https://github.com/supaDFL/dogboss-updates/archive/refs/heads/main.zip) 并完整解压。完全退出游戏，在游戏根目录打开 PowerShell。先确认已安装本仓库 BepInEx/DogBossUpdate 里的原版更新器，按实际路径修改 $feed。仅按表格中自己版本对应的一行，按顺序逐个选择更新目录，每步都查看 update.log 确认安装成功再继续。

| 已安装正式版 | 依次使用的目录 |
| --- | --- |
| 0.9.112 RC4 | legacy → from-113 → from-114 → from-123 → from-127 → 根目录 |
| 0.9.113 | from-113 → from-114 → from-123 → from-127 → 根目录 |
| 0.9.114 | from-114 → from-123 → from-127 → 根目录 |
| 0.9.118 | from-118 → from-123 → from-127 → 根目录 |
| 0.9.123 | from-123 → from-127 → 根目录 |
| 0.9.127 | from-127 → 根目录 |
| 0.9.128 | 根目录 |
| 0.9.129 | 已是本版 |

以下示例适用于 0.9.128。旧版请将 $step 设为上表对应的子目录名，最后一步使用空字符串。

```powershell
$feed = 'D:\Downloads\dogboss-updates-main'
$step = ''
$source = if ($step) { Join-Path $feed $step } else { $feed }
& '.\BepInEx\DogBossUpdate\DogBoss.Update.exe' --local "$source" | Out-Null
Get-Content '.\BepInEx\DogBossUpdate\update.log' -Tail 5
```

测试版和其他构建请向房主获取匹配的完整安装包。公开仓库只提供签名差分和原更新器。
