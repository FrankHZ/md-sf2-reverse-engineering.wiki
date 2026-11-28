# Shining Force II 重制设计 Wiki

本 Wiki 收录美版 Mega Drive / Genesis《光明力量 II》（Shining Force II）逆向研究与独立重制的 **L0–L3 中文设计文档**，按玩家处境、可选决策、代价与后果组织阅读。

## 按你的目标开始阅读

1. **了解这款重制与核心玩法（玩家 / 新读者）**：先读 [L0 · 重制愿景](https://github.com/FrankHZ/md-sf2-reverse-engineering/wiki/Remake-Vision) 与 [L1 · 玩法总览](https://github.com/FrankHZ/md-sf2-reverse-engineering/wiki/Gameplay-Overview)；查看最新可玩进度与本地运行方式，请前往主仓唯一入口：[当前重制可玩范围与能力状态（英文源）](https://github.com/FrankHZ/md-sf2-reverse-engineering/blob/b52bfdad89a651638ac19ef5d0c37118458faac9/remake/docs/capability-status.md#campaign-feature-trace)、[本地运行与游玩指南（英文源）](https://github.com/FrankHZ/md-sf2-reverse-engineering/blob/b52bfdad89a651638ac19ef5d0c37118458faac9/remake/README.md)。
2. **查阅系统设计与机制规则（游戏策划）**：从 [L0–L3 设计地图](https://github.com/FrankHZ/md-sf2-reverse-engineering/wiki/Design-Documentation) 按系统进入下方已同步的 L2 系统专题与 L3 规则页；未入 Wiki 的专题会明确标出缺口和主仓位置。
3. **查原版反汇编证据、数据表或工程实现（研发 / 考据）**：完整技术资料、原版证据与配置表均保留在主仓，请查阅 [主仓中文设计索引](https://github.com/FrankHZ/md-sf2-reverse-engineering/blob/b52bfdad89a651638ac19ef5d0c37118458faac9/docs/README.zh-CN.md)、[英文文档总索引](https://github.com/FrankHZ/md-sf2-reverse-engineering/blob/b52bfdad89a651638ac19ef5d0c37118458faac9/docs/README.md) 与 [重制引擎架构（英文源）](https://github.com/FrankHZ/md-sf2-reverse-engineering/blob/b52bfdad89a651638ac19ef5d0c37118458faac9/remake/docs/architecture.md)。

## 已同步的 Wiki 页面

- [L0–L3 设计地图](https://github.com/FrankHZ/md-sf2-reverse-engineering/wiki/Design-Documentation)（全系统总览与规则链路）
- [L0 · 重制愿景](https://github.com/FrankHZ/md-sf2-reverse-engineering/wiki/Remake-Vision)
- [L1 · 玩法总览](https://github.com/FrankHZ/md-sf2-reverse-engineering/wiki/Gameplay-Overview)
- [L2 · 战术战斗循环](https://github.com/FrankHZ/md-sf2-reverse-engineering/wiki/Tactical-Battle-Loop)
- [L2 · 成长与经济](https://github.com/FrankHZ/md-sf2-reverse-engineering/wiki/Progression-and-Economy)
- [L2 · 地图设计原则](https://github.com/FrankHZ/md-sf2-reverse-engineering/wiki/Map-Design-Principles)
- [L3 · 地图探索](https://github.com/FrankHZ/md-sf2-reverse-engineering/wiki/Map-Exploration-Contract)

## 尚未同步到 Wiki 的设计专题

剧情事件与章节总表（`#2366`）、现代引擎与 Debug 设计入口（`#2358`）、UI/现代化总览（`#2386`）仍在主仓整理中。你可以先通过 [L0–L3 设计地图](https://github.com/FrankHZ/md-sf2-reverse-engineering/wiki/Design-Documentation) 或 [主仓中文设计索引](https://github.com/FrankHZ/md-sf2-reverse-engineering/blob/b52bfdad89a651638ac19ef5d0c37118458faac9/docs/README.zh-CN.md) 跳转主仓阅读，待审阅完成后再纳入本 Wiki，不把纯工程文档直接冒充为中文策划正文。

---

> [主仓中文源页](https://github.com/FrankHZ/md-sf2-reverse-engineering/blob/b52bfdad89a651638ac19ef5d0c37118458faac9/docs/README.zh-CN.md) · [英文规范源 · English source](https://github.com/FrankHZ/md-sf2-reverse-engineering/blob/b52bfdad89a651638ac19ef5d0c37118458faac9/docs/design/design-map.md) · 源码提交 [b52bfdad89a651638ac19ef5d0c37118458faac9](https://github.com/FrankHZ/md-sf2-reverse-engineering/commit/b52bfdad89a651638ac19ef5d0c37118458faac9) · [反馈或纠错](https://github.com/FrankHZ/md-sf2-reverse-engineering/issues/new)
