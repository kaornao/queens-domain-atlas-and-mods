# 女王魔域 Mod 与离线地图册

**[下载 1.5.18 九项整合安装器](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/v1.5.18/QueensDomainBundle-1.5.18.zip)**　·　[独立地图 0.7.10.48](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/v1.5.18/QueensDomainMap-0.7.10.48.zip)　·　[更新公告与九个分离包](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/v1.5.18)　·　[离线地图册 r6](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/release-2026.11.13/QueensDomain-Atlas-2D-3D-r6.zip)

**网盘备用下载**　[夸克网盘](https://pan.quark.cn/s/84862658f827?pwd=pvc3) `pvc3` · [百度网盘](https://pan.baidu.com/s/1oehWPR4pni3fI3l8RKojzg?pwd=w9ui) `w9ui` · [蓝奏云](https://wwbjh.lanzouu.com/b01i60q2je) `9tn7`

**修复整合安装器在已启用独立“仅休息刷新”后打开时报“给定关键字不在字典中”的问题。** 1.5.18 修正了组件状态读取和窗口检查进度显示，独立候选与九项整合版可以同时保留，已经装好的 Mod 不会被无故卸载或改写。本次只更新整合安装器，九个游戏内组件与 1.5.16 相同。网盘另行同步，请核对版本。

使用分离版时，请更新已安装的各项。存档或重生键被其他 Mod 占用时会暂时留空，请在设置里另选按键。更换第三方 PAK 后请重新应用相关组件。动态 Hook 和原生插件仍需逐项核对。

**先备份存档。F5 设重生点，死亡或快捷重生会写入当前进度，不能撤销之前的操作。** 升级后先在晶石碑保存，再到安全地面重新按 F5。

适用 Windows x64 游戏 **1.01.08a（13598）**。整合包 98.77 MB，包含地图、交互高亮、原生透视、锁定、背包分栏与拖拽装备、玩家 HUD 数值、随地存档、倍率与刷新、装备槽。每项都能单独选择。

[下载校验值](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/v1.5.18/SHA256SUMS.txt) · 整合包 SHA-256 为 `24aa90564cf411eff3a41b500718c4745dd302ed9227f9a05f03d6a42c319266`。

初装时「常用四项」包含随地存档和倍率与刷新。角色经验、战斗武器熟练度和随机基础掉率默认 1.5 倍，普通敌人仅在休息时刷新。只需要界面功能时可单独勾选地图或 HUD。

## 安装与升级

1. 正常保存并退出游戏。解压上面的整合包，运行其中的 EXE。可自动查找游戏，也可以拖入游戏 EXE 或目录。需要的 UE4SS 已附带。
2. 核对路径，勾选想用的功能，点「应用选择」。从旧版本直接升级即可，无需先卸载。旧地图自带高亮，想继续用两项时请同时勾选地图和交互高亮。
3. 取消勾选再应用即可暂时停用。减少、停用或卸载扩展槽位前，先卸下多出格子的装备并正常保存。用分离版升级时先更新装备槽，后更新倍率与刷新。

默认按 M 打开大地图、F10 开关小地图、F2 切换交互高亮。

### 随地存档与重生

先在晶石碑保存一次，站稳后按 **F5**，看到「已设重生点」后，死亡选「继续」或按 **Insert** 会带着当前已记录的道具和机关进度回到安全点。普通怪和可复位机关按游戏自身规则处理。没有 Insert 键可在「设置与改键」或游戏内键位绑定中改键。关掉「启用重生点」后，F5 只保存进度。

升级后请重新设点。旧坐标记录不会再把角色拉到未加载的区域。请勿用名称以 `QDRespawn_v1_` 开头的辅助文件替换 World 存档。遇到缺水、缺怪或掉出地图，停止保存，退出后备份，停用随地存档，从标题菜单读取正常存档。

### GitHub 自动更新

**从旧版升级**　整合版 1.5.16、1.5.15 开启自动更新后可下载约 5.21 MB 的增量。其他支持更新的旧版使用完整包。检查更新超时时，退出游戏，下载顶部的 1.5.18 整合包，完整解压后运行，核对勾选项并点「应用选择」。

需要自动更新时，在整合安装器勾选「GitHub 自动更新」，点「应用选择」。默认关闭，无需 GitHub 账号。照常从 Steam 或游戏 EXE 启动，在标题菜单读档前即可查看更新进度。已是最新版本时窗口会自行关闭。

- **准备现在更新**　下载和校验完成后，在标题菜单点「退出并安装」，确认退出游戏。安装完成后重新启动即可生效。
- **想先玩一会儿**　下载中选「本次跳过」可保留进度。下载完成后可选「稍后退出再装」，正常保存并退出时再安装。只更新已启用的组件，保留设置。
- **下载慢或失败**　进度条下有 GitHub 和三个网盘入口。网盘供手动下载，自动更新只使用 GitHub 上的签名版本。没有开机自启、计划任务或常驻服务。

**GitHub API 直连**　从 1.5.2 起，更新程序先向 `api.github.com` 查询正式版，再按附件编号获取签名清单和更新包。只要 API 和 GitHub 附件服务可用，即使发布页打不开，也可以更新。无需填写 Token，沿用系统网络设置。

**遇到限流或连接失败**　程序会尝试原发布地址。仍然失败可稍后重试，或从[发布页](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/v1.5.18)下载 `QueensDomainBundle-1.5.18.zip`。增量包和更新清单由程序处理，Source code 是仓库快照。

### 背包功能特别说明

可直接勾选安装内置版。若想用 **TheWackyKnight** 的原作，从下方页面自行下载，再打开「分栏与拖拽设置」，点击「导入原作 ZIP 或 Lua」，选择 ZIP 或解压后的 `Scripts/main.lua`，点「安装或更新」。可单独导入一项，另一项沿用内置版。可识别的本机 1.0.3.0 合并脚本会保留。

安装包不含这两份原作。导入的脚本会随游戏启动，请只选择可信来源。要移除导入副本，可点「改用内置版」再安装。

- [背包分栏 · Inventory Columns](https://www.nexusmods.com/queensdomain/mods/18)
- [拖拽装备 · Drag to Equip](https://www.nexusmods.com/queensdomain/mods/20)

随地存档基于 **confessrazia** 的 [Save Anywhere 1.4](https://www.nexusmods.com/queensdomain/mods/15) 修订。

## 更新日志

[1.5.18 修复整合安装器与独立候选共用时的打开报错](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/v1.5.18) · [1.5.16 地图传送与安装更新修复](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/v1.5.16) · [1.5.15 稳定性修复与分离版下载](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/v1.5.15) · [1.5.11 安装保护和实测范围](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/v1.5.11) · [1.5.6 交互高亮优化公告](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/v1.5.6) · [1.5.5 地图传送修复公告](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/v1.5.5) · [1.5.4 随地存档修复公告](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/v1.5.4) · [1.5.3 重生与拖拽更新公告](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/v1.5.3) · [1.5.2 更新公告及升级办法](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/v1.5.2) · [1.5.1 和此前版本的完整记录](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/v1.5.1)

| 整合版 | 主要变化 |
| --- | --- |
| 1.5.18 | 修复已启用独立“仅休息刷新”时整合安装器打开报“给定关键字不在字典中”，补齐窗口检查进度；游戏组件不变。 |
| 1.5.16 | 修复外岛镜片房间缺失、传错楼层和落点不稳，改进安装器等待旧版退出时的提示与重试。 |
| 1.5.15 | 调整 UE4SS 按键和旧背包回调，修复切场后的地图控件清理、锁定重试及背包开关提示。 |
| 1.5.11 | 目录互斥，保护共用依赖，检测资源与输入冲突，修正切换角色后 HUD 伤害值残留。 |
| 1.5.6 | 优化交互高亮，减少原地和跑图时的重复查询，改善敌人及 NPC 主动靠近时的漏标。 |
| 1.5.5 | 修复部分外岛点位误走地下入口，调整多层区域传送。加载失败时在画面下方显示原因和返回结果。 |
| 1.5.4 | 修复随地存档读取槽名时可能闪退的问题，调整快捷重生的关卡判断。 |
| 1.5.3 | 随地存档改为保留进度的重生模式，调整背包拖拽，支持本地导入原作。 |
| 1.5.2 | 新增 GitHub API 直连与发布页回退。可单独升级自动更新程序。 |
| 1.5.1 | 整合版统一为九项。背包两项独立实现，加入启动更新窗口和网盘入口。 |
| 1.5.0 | 可选 GitHub 自动更新，修复设置页高亮反复跳动。 |
| 1.4.1 | 统一机关分类，适配原版面具护符开关。 |
| 1.4 | 修复拉杆材质、菜单入口、加载器缺件和旧版倍率升级问题。 |
| 1.3 | 整合包压缩至 100 MB 以内，保留离线安装和原有地图图块。 |
| 1.2 | 适配游戏 1.01.08，恢复 M 打开大地图，更新装备槽和倍率资源。 |
| 1.1 | 扩展键鼠和手柄改键，加入存档与读档按键设置。 |
| 1.0 | 整合安装器上线，可自选组件、保留配置升级、停用和卸载。 |

## 历史下载

**游戏内 Mod 请匹配对应游戏版本。** 老包中的 F9 等快捷键和更新入口属于当时版本。当前游戏优先使用 [1.5.18](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/v1.5.18)。

| 游戏或地图版本 | 下载与当时的说明 |
| --- | --- |
| 游戏 1.01.06 · 13565 | [地图 0.6.13.1](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/release-2026.11.13/QueensDomain-Map-1.01.06.zip) · [倍率与刷新](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/release-2026.11.13/QueensDomain-Tuning-1.01.06.zip) · [装备槽](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/release-2026.11.13/QueensDomain-EquipmentSlots-1.01.06.zip) · [版本说明与校验](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/release-2026.11.13) |
| 游戏 13540 · 地图修正 | [地图 0.6.1](https://raw.githubusercontent.com/kaornao/queens-domain-atlas-and-mods/a40ecb509bb59882802f31de67e5015792b2cd0e/QueensDomainHighlight-0.6.1.zip) · [地图 0.6.2](https://raw.githubusercontent.com/kaornao/queens-domain-atlas-and-mods/a40ecb509bb59882802f31de67e5015792b2cd0e/QueensDomainHighlight-0.6.2.zip) · [修正包校验值](https://raw.githubusercontent.com/kaornao/queens-domain-atlas-and-mods/a40ecb509bb59882802f31de67e5015792b2cd0e/SHA256SUMS.txt) |
| 游戏 13540 · 三项独立 Mod | [高亮 0.5.0](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/mods-2026.11.11/QueensDomainHighlight-0.5.0.zip) · [装备槽 1.0.0](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/mods-2026.11.11/QueensDomainEquipmentSlots-1.0.0.zip) · [经验 1.0.0](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/mods-2026.11.11/QueensDomainExperience-1.0.0.zip) · [预发布说明](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/mods-2026.11.11) |
| 离线地图册 r6 | [离线地图册 r6](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/release-2026.11.13/QueensDomain-Atlas-2D-3D-r6.zip) · [静态材质与性能说明](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/release-2026.11.13) |
| 离线地图册 r3 | [r3 完整包](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/atlas-2026.11.11-r3/QueensDomain-Atlas-2D-3D-20261111-r3.zip) · [多区域与室内游览](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/atlas-2026.11.11-r3) |
| 离线地图册初版与 r2 | [初版](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/atlas-2026.11.11/QueensDomain-Atlas-2D-3D-20261111.zip) · [r2 完整包](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/atlas-2026.11.11/QueensDomain-Atlas-2D-3D-20261111-r2.zip) · [3D 交互覆盖包](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/atlas-2026.11.11/QueensDomain-Atlas-3D-Interaction-r2.zip) · [使用说明](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/atlas-2026.11.11) |
| 物品资料 | [初版地图册物品修正包](https://raw.githubusercontent.com/kaornao/queens-domain-atlas-and-mods/a40ecb509bb59882802f31de67e5015792b2cd0e/map-item-fix.zip) · [物品与来源数据](https://raw.githubusercontent.com/kaornao/queens-domain-atlas-and-mods/a40ecb509bb59882802f31de67e5015792b2cd0e/item-catalog.json) · [修正包校验值](https://raw.githubusercontent.com/kaornao/queens-domain-atlas-and-mods/a40ecb509bb59882802f31de67e5015792b2cd0e/SHA256SUMS.txt) |

离线地图册的数据基于游戏 13540，解压后打开 `index.html`，3D 需要支持 WebGL 2 的浏览器。它不会读取游戏存档或实时进度。初版修正包供当时的地图册使用，请勿覆盖 r6 或游戏安装目录。

**免费共享 · 禁止倒卖**。本项目为非官方社区作品，游戏素材和第三方组件归各自权利人所有。详见[版权与使用说明](https://github.com/kaornao/queens-domain-atlas-and-mods/blob/main/COPYRIGHT.md)及包内许可。
