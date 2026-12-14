# DeathTeleportRepo

死亡传送（Death Teleport）的 Dalamud 第三方插件仓库。

## 在卫月 / Dalamud 里添加

1. 游戏内输入 `/xlsettings`
2. 切到 **实验性（Experimental）** 标签页
3. 找到 **自定义插件仓库（Custom Plugin Repositories）**
4. 填这个地址并点 `+`，然后保存：

```
https://raw.githubusercontent.com/DDnoTT/DeathTeleportRepo/main/pluginmaster.json
```

5. 打开 `/xlplugins` 插件安装器，在“所有插件”里搜索 **死亡传送** 或 **Death Teleport**，安装即可。

## 仓库里有什么

| 文件 | 作用 |
|---|---|
| `pluginmaster.json` | Dalamud 插件仓库清单（列表格式，本仓库只有一个插件） |
| `DeathTeleport-v1.19.0.zip` | 插件包（DLL + manifest + 图标 + images/icon.png + 使用说明） |
| `icon.png` | 插件图标（repo 的 IconUrl 指向它） |
| `images/icon.png` | 同一张图，供直接从 devPlugins 加载时安装器使用 |

## 更新版本

1. 改代码，版本号 `AssemblyVersion` 递增（如 1.19.0.0）
2. 重新 `dotnet build -c Release`，把新 DLL/json/图标/说明打 zip，命名 `DeathTeleport-vX.Y.Z.zip`
3. 把新 zip 放进本仓库，修改 `pluginmaster.json` 的：
   - `AssemblyVersion` → 新版本
   - `DownloadLinkInstall` / `DownloadLinkUpdate` → 新 zip 的 URL
   - `Changelog` → 更新说明
4. 提交并推送到 `main`

## 免责声明

第三方自动化插件，使用风险自担。
