# 女王魔域 2D／3D 地图册与 Mod

适用于 Steam Windows 版《女王魔域》，游戏构建 13540，Steam Build ID 26496428。

本项目仅供个人学习、研究与技术交流，免费提供。游戏原始素材的权利归原权利人，具体权属、权利反馈和争议处理见 [版权与使用说明](COPYRIGHT.md)。

## 地图册

[下载 2D＋3D 地图册](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/atlas-2026.11.11/QueensDomain-Atlas-2D-3D-20261111.zip) · [地图版本说明](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/atlas-2026.11.11)

完整解压后打开 `index.html`。顶栏切换 2D 与 3D，可沿用当前区域和两张图均收录的已选点位。

- 2D 地图支持高度分层、分类筛选、物品搜索和底图下载。
- 3D 地图提供原版模型浏览、自由飞行和实景步行，需要浏览器支持 WebGL 2。
- 包含 31 个主世界区域和 4 个可在列表中切换的独立场景。

已检查 ZIP 完整性、地图资源，以及解压后的双向切换、点位定位、独立场景和实景操作。浏览器验证通过本机 HTTP 地址完成，双击本地文件的方式尚未实测。部分机关通行和楼层归属仍待游戏内核对。

## 独立 Mod

[Mod 版本说明与全部下载](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/tag/mods-2026.11.11)

| 下载 | 可调整内容 |
| --- | --- |
| [高亮 v0.5.0](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/mods-2026.11.11/QueensDomainHighlight-0.5.0.zip) | 拾取物、互动、密门、敌人和小地图分别开关，场景光点强度为原来的 0.1～3 倍 |
| [装备槽 v1.0.0](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/mods-2026.11.11/QueensDomainEquipmentSlots-1.0.0.zip) | 护符 3～10 格，武器与投掷武器各 3～5 格，按三类槽数选择一份 PAK |
| [经验倍率 v1.0.0](https://github.com/kaornao/queens-domain-atlas-and-mods/releases/download/mods-2026.11.11/QueensDomainExperience-1.0.0.zip) | 角色常规经验与战斗武器熟练度分别配置为 0～10 倍，默认各为 1.5 倍 |

三个 Mod 可以任选或合装，具体安装和配置位置见各包内说明。高亮和经验包附 UE4SS 3.0.1。

从旧合包迁移时，把 `QueensDomain_ProgressionXP_P.pak` 移到游戏 Paks 目录之外。若要减少装备槽，先在旧版卸下将被移除的格子里的装备并正常保存，再退出游戏替换 Mod。

新 Mod 已完成离线检查，包括高亮从 v0.4.3 升级、设置保留、装备槽的 72 种组合以及经验配置。游戏内表现仍待实测，本次 Mod Release 标为预发布。

## 文件校验与素材来源

各 Release 附有 `SHA256SUMS.txt`，可核对下载文件的 SHA-256。

地图与 PAK 中的游戏数据、素材及商标归原权利人。UE4SS 使用其项目的 MIT 许可，相关许可随包提供。各下载包也附有 `COPYRIGHT.md`。
