# DogBoss 联机版更新

当前版本为 0.9.113。这里提供已签名的程序更新，完整模组和素材不在本仓库分发。需要自备对应的 DogBoss 文件。

## 自动更新

安装 0.9.113 完整包后，游戏启动时检查更新。直连 GitHub 失败会尝试备用镜像。更新器验证签名、原文件和更新结果，在本地复用六个 DLL 的资源区。看到「DoG更新成功,退出来应用最新版」后，请正常存档退出，等更新完成再开游戏。多人联机请让房主和客机都更新。

- 可在 BepInEx/config/dev.user.dogboss.cfg 的 [updates] 下设置 Enabled = false 关闭自动检查。
- 可编辑 BepInEx/DogBossUpdate/mirror.txt。填写一个 HTTPS 代理前缀，后面会直接拼接完整的 GitHub Raw 地址。默认使用 https://gh-proxy.com/ ，镜像不需要账号或令牌。
- 更新记录和每次更新前的备份留在 BepInEx/DogBossUpdate 下。更新不会改动游戏存档。
- 断网或校验失败时保留当前版本，可查看 update.log。不要混装不同版本的 DLL。

## 从 0.9.112 RC4 更新

仅支持主 DLL SHA-256 为 446D8421520D5FFF43263215C1B4AE960E98AEF8B85B59E2364DEF1D88660D0F 且六件完整匹配的版本。退出游戏后，将本仓库 BepInEx 文件夹合并到游戏根目录，运行 BepInEx/DogBossUpdate/DogBoss.Update.exe 一次。程序在后台工作，查看同目录 update.log 确认出现 Installed 0.9.113。已经安装完整 0.9.113 包时无需手动运行。

本次修复房主配方表重建、客机配方错位和联机制作。原有材料、智力要求与传记学习条件保留。