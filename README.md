# 女王魔域 2D／3D 地图册与 Mod

适用于 Steam Windows 版《女王魔域》，游戏构建 13540，Steam Build ID 26496428。

本项目仅供个人学习、研究与技术交流，免费提供。游戏原始素材的权利归原权利人，具体权属、权利反馈和争议处理见 [版权与使用说明](COPYRIGHT.md)。

## 物品与获取来源修正

[下载地图修正覆盖包](https://github.com/kaornao/queens-domain-atlas-and-mods/raw/refs/heads/main/map-item-fix.zip) · [游戏内地图与追踪修正包](https://github.com/kaornao/queens-domain-atlas-and-mods/raw/refs/heads/main/QueensDomainHighlight-0.6.2.zip) · [全物品与来源数据](item-catalog.json)

地图覆盖包解压后，复制到原地图 `index.html` 所在目录。2D、3D 页均新增“全物品与来源”：共收录 389 条原包背包物品数据，其中 321 条已关联获取来源，另 68 条保留“来源待核对”。未确认来源的内容可能涉及任务、进化、测试或未使用条目，不代表可以正常获得。

- 商人翁巴达处列出 74 项商品、价格和开启条件；按交付银鸭、金鸭、机械鸭、上古石鸭小雕像的标志说明，另列持有物品和对话条件。
- 女巫魔导书处单列 33 组密码、38 件奖励；密码均与原版校验值对应，不把生成装备标作地面拾取物。
- 饰品筛选包含宝箱奖励、商人商品和魔导书来源；生命护符关联到尼亚希德岛地牢的原版宝箱。
- 游戏内地图修正包为 v0.6.2。只保留 **M 大地图、F10 小地图、F9 高亮总开关**；高亮类别、亮度、地图缩放／高度／分类、物品追踪和商店／魔导书翻页都在 M 面板用鼠标调整。普通互动与密门蓝光可以分别关闭。升级时运行包内 `Update.cmd`，保留原有配置。
- 小地图使用游戏原版字体、凿边金框，移除网格和密集高差箭头；当前层道路优先加载，移动中也会载入，并显示版本与底图状态。纹理失败可在面板重载。场景三色高亮已获玩家确认；新地图与鼠标界面仍待重启后的实机验收。

物品来源修正已合并到下方完整地图册 r3，下载 r3 后无需再应用旧地图覆盖包。游戏内显示、导航可通行性和帧率仍待实测。

## 地图册

[下载 2D＋3D 地图册 r3](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/atlas-2026.11.11-r3/QueensDomain-Atlas-2D-3D-20261111-r3.zip) · [r3 版本说明](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/atlas-2026.11.11-r3) · [SHA-256 校验文件](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/atlas-2026.11.11-r3/QueensDomain-Atlas-2D-3D-20261111-r3.zip.sha256)

完整解压后打开 `index.html`。顶栏切换 2D 与 3D，可沿用当前区域和两张图均收录的已选点位。r3 为完整合集，无需再应用旧地图或交互覆盖包。

- 2D 地图支持高度分层、分类筛选、物品搜索和底图下载。
- 3D 左侧筛选标记，右上角调整楼层、场景与点位。可多选大区域同时加载纹理，也可用“区域全选”查看 31 个主世界区域；4 个独立场景单独查看。
- 左键拖动旋转，Shift＋左键／中键平移，滚轮缩放；恢复了拉远看全图的范围，各区楼层与剖视设置分别保留。
- 进入建筑内部：选区域和楼层，点“室内游览”，再点露出的地面进入，无需先开“仅显示通路”。临时剖视结束后恢复原显示设置。
- 实景右侧显示 65 米内的附近点位，随当前位置更新距离和排序；被遮挡标记用淡色虚线表示。飞行和步行均绘制附近已加载区域的怪物模型。
- 本批补回 76 个模型组件，并为 6 个区域补入部分原版贴图。怪物为静态模型预览；还有两处血池生成器、一处首领摆放和水面、反射等动态材质待补全。

已通过离线交互组合检查、ZIP 完整性和全部打包资源逐项核对，并由用户确认本机体验后发布。浏览器验证通过本机 HTTP 地址完成，双击本地文件的方式尚未实测。部分机关通行和楼层归属仍待游戏内核对。

## 独立 Mod

[Mod 版本说明与全部下载](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/mods-2026.11.11)

| 下载 | 可调整内容 |
| --- | --- |
| [地图与高亮 v0.6.2](https://github.com/kaornao/queens-domain-atlas-and-mods/raw/refs/heads/main/QueensDomainHighlight-0.6.2.zip) | 拾取物、互动、密门、敌人和小地图分别开关，场景光点强度为原来的 0.1～3 倍 |
| [装备槽 v1.0.0](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/mods-2026.11.11/QueensDomainEquipmentSlots-1.0.0.zip) | 护符 3～10 格，武器与投掷武器各 3～5 格，按三类槽数选择一份 PAK |
| [经验倍率 v1.0.0](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/mods-2026.11.11/QueensDomainExperience-1.0.0.zip) | 角色常规经验与战斗武器熟练度分别配置为 0～10 倍，默认各为 1.5 倍 |

三个 Mod 可以任选或合装，具体安装和配置位置见各包内说明。高亮和经验包附 UE4SS 3.0.1。

从旧合包迁移时，把 `QueensDomain_ProgressionXP_P.pak` 移到游戏 Paks 目录之外。若要减少装备槽，先在旧版卸下将被移除的格子里的装备并正常保存，再退出游戏替换 Mod。

新 Mod 已完成离线检查，包括高亮从 v0.4.3 升级、设置保留、装备槽的 72 种组合以及经验配置。游戏内表现仍待实测，本次 Mod Release 标为预发布。

## 文件校验与素材来源

地图册 r3 附同名 `.zip.sha256` 校验文件；初版与 Mod Release 使用 `SHA256SUMS.txt`。

地图与 PAK 中的游戏数据、素材及商标归原权利人。UE4SS 使用其项目的 MIT 许可，相关许可随包提供。各下载包也附有 `COPYRIGHT.md`。
