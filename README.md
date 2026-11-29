# dsh-plugin-2048 · 等 agent 的 2048

**DeepSeek Harness 侧边栏数字合成小游戏：支持 4×4 至 9×9 多棋盘续局、每日挑战与会话完成提示条，一局 1–3 分钟。**

[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![dsh](https://img.shields.io/badge/dsh-%3E%3D0.1.5--rc.2-4f8ef7.svg)](#开发与隐私)
[![npm](https://img.shields.io/npm/v/dsh-plugin-2048.svg)](https://www.npmjs.com/package/dsh-plugin-2048)

> A 2048 mini-game for the DeepSeek Harness sidebar with 4×4–9×9 boards, undo, daily seeded challenges, an optional expectimax AUTO pilot, and subtle session status reminders.

## 界面预览

```text
┌────────────────────────────────────────────────────────┐
│  ● 「视频脚本」跑完了  [去看看]                        │
│   ▦ 2048   [每日 11-07]      得分  最高  最大块  用时   │
│    ┌────┬────┬────┬────┐                               │
│    │  2 │    │  4 │    │   ↑↓←→ / WASD / 触屏滑动       │
│    │ 16 │  8 │  4 │ ╳3 │   [音效] [撤销] [AUTO] [新局]  │
│    └────┴────┴────┴────┘   [4×4|5×5|更多▾] [战绩] [成就]│
└────────────────────────────────────────────────────────┘
```

## 玩法与操作

- **滑动合成**：合并相同数字块向 **2048 / 4096** 推进；单步合并多对触发连击加分。
- **多尺寸独立存档**：`4×4` 到 `9×9` 各保留一局进度、撤销历史（最多 30 步）与最高分。
- **每日挑战与成就**：按本地日期生成每日同牌局，支持复制纯文本战报与 10 项本地成就。
- **托管与提醒**：开启 `AUTO` 由内置 AI 接管；当 DSH 会话跑完或等待审批时顶部出现跳转提示条。

| 操作 | 按键 / 方式 |
|---|---|
| 上下左右移动 | 方向键 / `W A S D` / `H J K L` / 触屏滑动 |
| 撤销 / 新局 | 工具栏「撤销」/「新局」按钮 |
| 切换棋盘尺寸 | 工具栏 `4×4` / `5×5` / `更多▾` |

## 安装

**从 npm 或开放插件市场安装：**

```bash
dsh plugin --profile <profile> add dsh-plugin-2048
```

也可在桌面版插件市场搜索 **2048**，或下载仓库后从本地目录安装：

```bash
dsh plugin --profile <profile> add /path/to/dsh-plugin-2048
```

若同时安装 `dsh-plugin-arcade`，入口会自动收纳进小游戏厅。

## 开发与隐私

- **纯本地与存档**：零网络请求，不写会话或工作区；状态仅存浏览器 `localStorage`（`dsh2048.games.v3`、`dsh2048.best.v2`、`dsh2048.history.v1`、`dsh2048.achv.v1`、`dsh2048.daily.v1`、`dsh2048.sound.v1`）。
- **测试**：在插件目录运行 `npm test` 执行全部规则与外壳校验；改代码后重装插件并刷新页面生效。
- **许可**：[MIT](LICENSE) © 2026 JJJACKsong
