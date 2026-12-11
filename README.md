# 宝可梦 绿宝石 · 剧情扩展版（Emerald Story）

> 基于 [RHH pokeemerald-expansion 1.17.1](https://github.com/rh-hideout/pokeemerald-expansion) 的简体中文 GBA 改版。保留绿宝石原主线和 GBA 像素风格，加入原创剧情、支线、训练家和现代对战机制。
>
> 本仓库只有源码，不含 ROM。上游原版英文介绍见 [README_EXPANSION.md](README_EXPANSION.md)。

## 项目简介

- **平台**：GBA 原生 ROM Hack，输出 `.gba`，可在模拟器（mGBA、MyBoy 等）或实机运行。
- **语言**：全简体中文。中文字库和码表来自社区汉化 `rh-hideout-chinese`，原创剧情直接用 UTF-8 中文编写。
- **剧情**：原版主线顺序不变。每座城镇、道路都补了 NPC、支线和世界观对白，并加入原创企业“阿尔刻（ARCHE）”及相关人物（莱因、萨维尔等）作为贯穿全篇的暗线。
- **对战**：采用 Expansion 的现代对战系统，包括 Gen 1–9 宝可梦数据、妖精属性、物理/特殊分家和 Mega 进化。Z 招式、极巨化、太晶化默认关闭，开关在 `include/config/project.h`。

## 当前进度（截至 2026-10-10）

状态说明：**已实现** = 代码已写入并通过构建和无界面检查；**人工验收** = 需要在模拟器或手机上实际游玩确认。

| 章节 | 范围 | 状态 |
| --- | --- | --- |
| 开局 | 未白镇 / 古辰镇 / 102 号道路 / 橙华市：拉鲁拉丝蛋、进口高级球限购等 | 已实现 |
| 中文底座 | 简体中文字库、码表、全文汉化 | 已实现 |
| PART1 | 104 号道路 → 卡那兹 → 武斗镇（第 1–2 徽章） | 已实现 |
| PART2 | 凯那 → 110 号道路 → 紫堇（第 3 徽章） | 已实现 |
| PART3 | 绿荫 → 烟囱山 → 釜炎（第 4 徽章），炎帝事件 | 已实现 |
| PART4 | 橙华 → 茵郁（第 5–6 徽章） | 已实现 |
| PART5 / 5.5 | 水静 → 送神火山 → 绿岭（第 7 徽章），阿尔刻园区，Mega 石支线 | 已实现（剧本仍为草稿，未定稿） |
| PART6 | 潜水 / 海底洞窟 / 丰缘危机 / 天空之柱 / 琉璃（第 8 徽章），水君 | 已实现（剧本仍为草稿，未定稿） |
| PART7 | 御三家 Mega 石、流星瀑布龙巢、132–134 号水路、冠军之路、联盟、名人堂后、拉帝亚斯/拉帝欧斯 | 已实现（剧本仍为草稿，未定稿） |
| 二周目（阿尔刻篇） | 只埋了钩子 | 未开始 |
| 原创美术 | 角色、道具图标、阿尔刻 Logo 等多数已定稿 | 只有图稿，**尚未导入 ROM** |

所有章节的游戏内人工验收都还没做完。2026-10-10 修复了实机反馈的釜炎道馆卡死等问题；116 号道路偶发卡死的原因尚未确认。

## 主要改动一览

- **经验学习装置**：可开关。参战的宝可梦各得 100% 经验，后台的各得 50%。
- **进化石**：原通讯进化统一改为使用“进化石”道具，不再需要通讯交换。
- **能力页**：可查看个体值（IV）和努力值（EV）。
- **限购商店**：各地特色商品原价限购。
- **技能机**：可重复使用。
- **传说宝可梦**：炎帝、雷公、水君、宝贝龙、利欧路等固定遭遇，未捕获的进入殿堂后重新出现。
- **Mega 石**：通过支线获得。用“小偷/渴望”可以从 NPC 手里偷到 Mega 石。被对手拿走的树果、道具战后归还。
- **新地图**：灼热岩窟、阿尔刻园区（15 张）、静水洞窟、陨星深层、龙巢、潮痕洞窟等。
- **存档**：存档结构与原版 1.17.1 保持一致，新状态全部复用审计过的空闲 Flag/VAR。

## 构建

依赖与上游一致（Linux / WSL2：`gcc-arm-none-eabi`、`libpng-dev`、`python3` 等，详见 [INSTALL.md](INSTALL.md)）。

```bash
make -j"$(nproc)"            # 常规构建，生成 pokeemerald.gba
make release -j"$(nproc)"    # Release 构建
```

`scripts/build.sh` 是作者本地工作流：构建后自动跑全部无界面检查（`scripts/tests/`），再把 ROM 复制到 Windows 工作区。

## 文档索引

| 文件 | 内容 |
| --- | --- |
| `PROJECT_BLUEPRINT.md` | 技术蓝图、工具链、各 PART 规则 |
| `DEV_LOG.md` | 开发日志 |
| `OPENING_IMPLEMENTATION.md`、`ROUTE102_PETALBURG_IMPLEMENTATION.md` | 开局实现报告 |
| `PART*_IMPLEMENTATION.md` | 各章节实现报告与人工验收清单 |
| `CHINESE_BASE_MIGRATION.md` | 中文底座迁移说明 |
| `BUGFIX_*.md`、`PLAYTEST_FEEDBACK_*.md` | 实机反馈与修复记录 |
| `NPC_PLACEMENT_PROPOSAL_2026-10-10.md` | NPC 站位调整建议（待确认） |
| `ART_*.md` | 美术规划、风格与进度 |

## 致谢

- [RHH (Rom Hacking Hideout) pokeemerald-expansion](https://github.com/rh-hideout/pokeemerald-expansion) 1.17.1 及其[全部贡献者](CREDITS.md)
- [pret/pokeemerald](https://github.com/pret/pokeemerald) 反编译项目
- `rh-hideout-chinese` 社区汉化（中文字库与翻译）

```
Based off RHH's pokeemerald-expansion 1.17.1 https://github.com/rh-hideout/pokeemerald-expansion/
```

本项目为爱好者非商业作品。宝可梦相关版权归任天堂、Game Freak、Creatures 所有。
