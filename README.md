# 断箭 · 组卡器 / Broken Arrow · Deck Builder

《断箭》离线单文件组卡工具。双击 HTML 即用，不联网、不安装。界面支持**一键中英切换**（右上角 EN / 中文）。

An offline, single-file deck builder for *Broken Arrow*. Open the HTML and it works — no server, no install. The UI has a **one-click 中文 / EN switch** (top-right).

- 游戏版本 / Game: **v1.2.2**
- 工具版本 / Tool: **v17.169**
- 更新 / Updated: 2026-11-30

> 本工具由 bilibili:Paserly 使用 DSH 生成，仅供参考
> 仅用于游戏组卡和学习交流
>
> Made with DSH by bilibili:Paserly — for reference only
> For game deck-building and study purposes only

---

## 功能 / Features

| 中文 | English |
|---|---|
| **机制速查**（顶栏「机制」按钮）：命中/散布/穿甲/掩体/压制/重创的公式与证据等级，未验证项单列一页 | **Mechanics lookup** (top-bar「机制」): formulas + evidence level for hit / dispersion / penetration / cover / suppression / crit; unverified items on a separate tab |
| 选国家 + 2 个专精，六大类槽位，实时点数 | Pick a country + 2 specializations, six slot categories, live points |
| 预算规则：单兵种超 10% 内橙色（有效）、超 10% 红色 ⚠ 无效、总分 >10000 无效 | Budget rules: up to 10% over a category cap is orange (valid); beyond that red ⚠ invalid; total over 10000 invalid |
| 军械库按游戏版式：国家/专精筛选、搜索、六个兵种、图标卡 + 右侧详情 | Arsenal in the in-game layout: nation/spec filters, search, six categories, icon cards + detail panel |
| 兵牌面板：装甲/生命/人员/视野/隐蔽/公路/越野/倒车/重量、特性、武器、改件 | Unit panel: armor, HP, crew, optics, stealth, road, off-road, reverse, weight, traits, weapons, customization |
| 武器行：件数、弹药、射程、穿深（化学能橙 / 动能白）、每秒伤害、目标图标；火炮与航空炸弹末列显示散布半径 | Weapon rows: count, ammo, range, penetration (chemical orange / kinetic white), DPS, target-type icons; artillery & bombs show dispersion radius |
| 机炮每秒伤害按爆发模型算（每轮发数 + 点射停顿），不是单发÷间隔 | Autocannon DPS uses a burst model (burst length + salvo pause) |
| 详情面板默认展开全部字段，含齐射时长 / 齐射轮数 | Detail panel opens everything by default, including salvo duration |
| 编制载具：独立卡片、数量可调、默认展开 | Transports: separate card, adjustable count, expanded by default |
| 隐藏数值：原始值、来源字段、换算过程 | Raw values: original value, source field, conversion |
| 掉人顺序面板（面板上方「人」按钮）：优先级序列 + 每档武器，同优先级标「随机」 | Squad death-order panel (「人」button): priority sequence + per-tier weapons, ties marked random |
| 卡组管理：搜索、改名、复制、导出 .dek / JSON、删除、导入 | Deck management: search, rename, duplicate, export .dek / JSON, delete, import |
| 中英一键切换、手机适配 | One-click language switch, mobile layout |

## 使用 / Usage

**在线版 / Live demo**：<https://kwhaku.github.io/BA-Deck-Builder/> — 打开即用，不用下载
Open in your browser, nothing to download.

**下载 / Download**：[断箭组卡器_BA_v1.2.2.html](https://github.com/Kwhaku/BA-Deck-Builder/raw/main/断箭组卡器_BA_v1.2.2.html)

**班组速查器（掉人 / 补人顺序）/ Squad order lookup**：<https://kwhaku.github.io/BA-Squad-Order/>
独立仓库 / Standalone repo：<https://github.com/Kwhaku/BA-Squad-Order>
198 个步兵 / 侦察班组：掉人顺序（优先级降序 + 同档随机）、补人顺序（优先级升序 + 同档索引升序）
198 infantry / recon squads: death order (priority desc + random tie) and revive order (priority asc + index asc within a priority)
（约 24 MB / ~24 MB）

1. 下载 `断箭组卡器_BA_v1.2.2.html` / Download `断箭组卡器_BA_v1.2.2.html`
2. 双击用浏览器打开（Chrome / Edge / 手机浏览器）/ Open it in any browser（也可直接访问上面的在线版）
3. 卡组存在浏览器本地；「导出 JSON」做备份，「导出 .dek」进游戏
   Decks stay in your browser; use Export JSON to back up, Export .dek to load into the game

### .dek 导出目录 / Export folder

第一次导出选一次游戏目录即可（之后不再弹框）：

```
C:\Users\<用户名>\AppData\LocalLow\SteelBalalaikaStudio\BrokenArrow\Decks
```

Pick the game's folder once on the first export; later exports write straight there.
On Android the tool opens the system share sheet — choose "Save to Files".

## 截图 / Screenshots

**桌面 / Desktop**

![Arsenal](screenshots/arsenal.png)
![Editor](screenshots/editor.png)
![Deck list](screenshots/footer.png)

**安卓 / Android** — 手机浏览器直接开在线版，不用装 App
Opening the live version in a phone browser — no app to install

<p>
  <img src="screenshots/android-spec.jpg" width="240" alt="选国家与专精 / pick nation and specializations">
  <img src="screenshots/android-deck.jpg" width="240" alt="卡组编辑 / deck editing">
  <img src="screenshots/android-unit.jpg" width="240" alt="兵牌详情 / unit detail">
</p>

## 数据来源 / Data sources

全部数值来自**本机解包 + 运行态抓包 + 游戏内截图核对**，未引用第三方计算器结论。
All values come from **local unpacking + runtime capture + in-game screenshots**; no third-party calculators were used.

已核实 / Verified:

- **1 数据单位 = 2 米 / 1 data unit = 2 meters**（视野、射程、散布、爆炸半径）
- **火炮弹药 / 航空炸弹的末列是散布半径，取 H（水平）值**：LAV-M 80 m、KAB-1500 50 m、FAB-3000 130 m、HIMARS 260 m 逐台核对
  Artillery & bomb dispersion is the horizontal (H) radius — verified unit by unit
- **机炮每秒伤害 = 伤害 × 每轮发数 ÷ ((每轮发数−1) × 发射间隔 + 点射停顿)**，三个样本误差 < 0.2%（GSh-30-1 8.04 vs 游戏 8.05）
- 造价 = 单位底价 + 各改件组默认项 / Cost = base cost + default option price of each group
- 弹药 = `Quantity × HUDMultiplier × 件数` / Ammo = `Quantity × HUDMultiplier × count`
- 化学能（`ArmorTargeted=2`）穿深为橙色单值，动能为白色区间 / Chemical shows a single orange penetration value, kinetic shows a white range

## 已知限制 / Known limitations

- **转弯半径 / Turn radius**：23 个飞行预设只有 3 个有实测值，其余留空（数据源无该字段，也没有可推导的公式）
- **冷却 / 返还延迟**：Destroyed 档的原始表在离线解包、bundle、运行时单位模型里都找不到，所以统计行不显示冷却（v17.115 已撤掉该格）
  The refund-delay base table isn't in any data source we can read, so no cooldown column is shown
- 少量未在游戏里逐个截图核对过的单位，件数/弹药按规则推导 / A handful of units were never checked against in-game screenshots
- 游戏显示的 Rate of fire 与工具口径不同，工具显示的是每秒伤害 / The in-game rate of fire uses a different definition, so the tool shows DPS

## 声明 / Disclaimer

- 非官方，与 Steel Balalaika / Slitherine 无关 / Unofficial, not affiliated with Steel Balalaika or Slitherine
- **仅用于游戏组卡和学习交流**，请勿商用 / **For game deck-building and study purposes only**, no commercial use
- 单位名称、图标、立绘等素材版权归游戏开发商所有 / Unit names, icons and artwork belong to the game's developers
- 使用本工具产生的任何问题由使用者自行承担 / Any issue caused by using this tool is the user's own responsibility

## 版本 / Versions

| 工具 / Tool | 日期 / Date | 内容 / Notes |
|---|---|---|
| v17.134 | 2026-11-22 | 查明「老兵/重创不进命中率」：8 参数重载全库 0 调用点，属未使用代码；机制速查同步 |
| v17.132 | 2026-11-22 | 机制速查面板（顶栏「机制」），条目顺序：穿甲 → 重创 → 压制 → 掩体 → 命中 → 散布 → 数据 |
| v17.131 | 2026-11-22 | 间瞄散布模型修正：`r = K(√t) × DispersionH × 射程/参考射程`（原 0.744 系数是误读，正确径向中位 0.464） |
| v17.129~130 | 2026-11-22 | 武器图标改按 `HUDIcon` 绑定并去重（26.3→24 MB）；10 个武器小组卡面换成游戏实拍图；弹药行去掉重复的「掩体」角标 |
| v17.125~128 | 2026-11-22 | 弹药详细面板恢复与游戏一致；解包数据移入「隐」面板；修正 T-15 / Verba / Kornet 等图标与卡面 |
| v17.120 | 2026-11-21 | 班组死亡顺序的实测样本补到 **4 个班组 / 8 次阵亡**（Milan ×2 的 4→3→2、边防兵 ×2 的首死均为最高档） |
| v17.119 | 2026-11-20 | 阵亡冷却改为**属性行直接显示**（时钟+骷髅图标 + 时间，与游戏面板一致）；公式、出处与「推论」标注移入隐藏面板 |
| v17.118 | 2026-11-20 | 隐藏面板新增四项：**阵亡冷却**（`420 + 1.5×总造价 + 时间修正`，地面单位实测 6/6）、**班组死亡顺序**（`DeathPriority` 降序、同档随机，实测 2/2）、车体尺寸 / 队形占地、主炮塔转速；每项都标注数据出处与「推论」状态 |
| v17.115 | 2026-11-19 | 本轮 14 个构建汇总：火炮弹药行显示散布半径、机炮 DPS 改爆发模型、详情面板默认展开、修复面板/页签点不动、修复最右目标图标被裁、74 台非军械库单位标注、撤掉数据不足的冷却格；改件图标改为共享表引用，体积 30 MB → 26 MB。14 builds in one day, see the handoff notes |
| v17.99 | 2026-11-19 | 自动武器每秒伤害改用爆发模型（新增 `tbs/sh/tbm` 字段，覆盖 1070 件武器）/ burst-model DPS with new fields |
| v17.98 | 2026-11-19 | 火炮弹药行末列改显示散布半径（`dsp × 2` 米），航空炸弹同规则；Sprut-SD 卡名修复 / dispersion radius column |
| v17.44-r2 | 2026-11-14 | 目标图标修复：武器行统一 6 列网格，目标类型 tts 按解包表重新对齐。程序内页脚仍显示 v17.44 / weapon row forced to a 6-column grid; TargetType bitmap realigned (in-app footer still reads v17.44) |
| v17.44 | 2026-11-13 | 军械库按游戏版式重做；中英一键切换；编辑页导出；改件与编制载具交互修复 |
| v17.43 | 2026-11-13 | 单文件中英切换 / single-file language switch |
| v17.42 | 2026-11-13 | 编辑页导出按钮、安卓导出文件名修复 |
| v1.2.2 | 2026-11-13 | 预算规则、安卓适配、页脚声明 |
