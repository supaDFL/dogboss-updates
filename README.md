# DogBoss 0.9.128 亵渎天神美术更新

本次合入 0.9.126 的亵渎天神弹幕修复，保留 0.9.127 的联机制作兼容与双 Boss 血量调整。

- 去掉盖在多种弹体上的太阳叠图和重复背光，让火球、圣矛、水晶、星弹等更容易分辨。
- 调整 14 类白天弹体的动画、拖尾、粒子、分裂时机和碰撞表现。射线蓄力提示改为粒子，注意观察蓄力方向。
- 已核对 230 项内嵌资源，完成四档难度弹幕模拟、战斗数值、制作索引和签名升级测试，尚未做多人长局验证。

请房主和客机一起更新。正式版 0.9.127 启用自动更新后，启动游戏并停留在主菜单，看到更新成功提示后正常退出，待安装完成后再重开。保留 CUCoreLib。其他测试版和自定义构建请使用匹配的完整包。

## 确认更新

在 BepInEx/DogBossUpdate/update.log 查找 Installed 0.9.128 或 Current 0.9.128。镜像缓存可能延迟。自动更新默认只匹配正式版 0.9.127。请保留原六个 DLL 和存档的备份，勿混装不同版本。

## 旧版离线升级

[下载本仓库 ZIP](https://github.com/supaDFL/dogboss-updates/archive/refs/heads/main.zip) 并完整解压。完全退出游戏，在游戏根目录打开 PowerShell。先确认已安装本仓库 BepInEx/DogBossUpdate 里的原版更新器，按实际路径修改 $feed。仅按表格中自己版本对应的一行，按顺序逐个选择更新目录，每步都查看 update.log 确认安装成功再继续。

| 已安装正式版 | 依次使用的目录 |
| --- | --- |
| 0.9.112 RC4 | legacy → from-113 → from-114 → from-123 → 根目录 |
| 0.9.113 | from-113 → from-114 → from-123 → 根目录 |
| 0.9.114 | from-114 → from-123 → 根目录 |
| 0.9.118 | from-118 → from-123 → 根目录 |
| 0.9.123 | from-123 → 根目录 |
| 0.9.127 | 根目录 |
| 0.9.128 | 已是本版 |

以下示例适用于 0.9.127。旧版请将 $step 设为上表对应的子目录名，最后一步使用空字符串。

```powershell
$feed = 'D:\Downloads\dogboss-updates-main'
$step = ''
$source = if ($step) { Join-Path $feed $step } else { $feed }
& '.\BepInEx\DogBossUpdate\DogBoss.Update.exe' --local "$source" | Out-Null
Get-Content '.\BepInEx\DogBossUpdate\update.log' -Tail 5
```

测试版和其他构建请向房主获取匹配的完整安装包。公开仓库只提供签名差分和原更新器。
