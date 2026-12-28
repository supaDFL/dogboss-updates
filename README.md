# DogBoss 0.9.130 · 多版本直升

本版更新自动升级功能。新版按已安装的六个 DLL 选择签名差分，支持 0.9.112 RC4 到 0.9.129 共 22 套已验证构建。游戏内容沿用 129 合并正式版。主客机请统一版本。

## 如何更新

- **正式 0.9.129**　保留原更新器并启用更新，在主菜单等到成功提示后正常退出。等到 BepInEx/DogBossUpdate/update.log 显示 Installed 0.9.130 再启动。第一次启动 130 时会将原版更新器升级为 V2。
- **112 RC4 到 128，以及 129 纯尺寸测试版**　首次使用[通用直升包](https://raw.githubusercontent.com/supaDFL/dogboss-updates/main/DogBoss-Upgrade.zip)。完全退出游戏，备份存档和原六个 DLL，将 ZIP 内容直接解压到游戏根目录。确认 DogBoss-Upgrade.cmd 和 CasualtiesUnknown.exe 在同一层，双击 DogBoss-Upgrade.cmd，等到出现 completed 后启动游戏。无需安装中间版本。正式 129 也可使用此方法。
- **已经是 130**　更新由新版程序检查。后续版本是否可直升取决于发布清单是否包含本地构建。若主动关闭过更新，原设置继续生效。

旧更新器只能从一个固定来源自动迁移。旧客户端第一次使用通用包后即可切换至新版。请保留 CUCoreLib 和自己的 mirror.txt。直升包 SHA256 为 4D9BD3A2EBB52523C795B5B60E10759FFD0B5029DBA2CC2445DA668457B47C70。

## 核实结果与排错

查看 BepInEx/DogBossUpdate/update.log。Direct 表示已找到匹配的差分，Installed 表示已安装，Current 表示六件匹配当前版本。若显示 Unknown build，请向房主获取相同的完整六件和新版更新器。不要用单个 DLL 拼装。网络超时可重试或使用房主提供的离线直升包。开始替换前会在更新目录备份原六件。

仓库根目录的 latest.txt 和 BepInEx 内原程序为 V1 兼容入口。新版清单为 v2.txt，首次迁移请下载上面的通用直升包，勿将整个仓库覆盖到游戏目录。
