# 神吞 DogBoss 0.9.134 R4 · Coop2

归途标准新局每人获得一台能量探测仪。进入第三、九、十层时随身携带即可收到能量提示。同步更新圣火剑气、庇护、天神联机和地层效果。正式版共七个 DLL，不含录制插件。

## 一次升级

1. 完全退出游戏，备份存档和旧版插件，重新下载[通用升级包](https://raw.githubusercontent.com/supaDFL/dogboss-updates/main/DogBoss-Upgrade.zip)。
2. 解压到游戏根目录，在 CasualtiesUnknown.exe 旁双击 DogBoss-Upgrade.cmd。等到出现 update completed 再开游戏。
3. 房主和客机都要更新。主菜单悬停「神吞设置」应显示 v0.9.134。用过 134 测试版的玩家也请运行一次通用包，以免版号相同但文件不同。

支持已登记的 112 RC4 至 130、正式 133、133 过渡版及 134 的四套早期测试版。保留已有的 CUCoreLib 和 mirror.txt。通用包 SHA256 为 EB21C374D074507C4B39D4A1C61D15019224413E7BE493F12B50AD2F9F9DDBB9。

## 游戏内自动更新

- **正式 133 或 130**　保留更新器并开启自动检查。主菜单出现下载提示后正常退出。等安装完成再启动，此时显示 133，属于过渡版。看到「0.9.134 七件已下载」后再正常退出一次，等安装完成后重启。
- **118**　首次提示退出后先升 130，再按上面两轮完成。129 和其他旧构建请用通用包。

## 核对结果

查看 BepInEx/DogBossUpdate/update.log。看到 Installed 0.9.134 表示七件已装好。再次运行新版通用包出现 Current 0.9.134 表示七件都匹配。原版 R4 自带的六件更新器发现旧版过渡清单会记录 Stale feed 0.9.133，不会回退。若显示 Unknown build，说明文件混装或尚未登记，请向房主索取同一套七件。

核心 DogBoss.dll 的 SHA256 前八位为 39594A4D。若房主使用 Together Defense 分发模组，原六件 ServeOnlyMods 白名单需要追加 DogBoss.Providence.dll。请勿把整个更新仓库解压到游戏目录。
