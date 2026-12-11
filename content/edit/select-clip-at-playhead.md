---
title: 选中播放头所在片段
publish: true
date: 2026-12-11
tags:
  - davinci
  - selection
  - shortcut
---

不想动鼠标点片段，三种办法让红色播放头压着的片段被选中。

## 办法 1：Selection Follows Playhead（选择跟随播放头，最省事）

开启后播放头走到哪，下面压着的片段就自动被选中，彻底不用点鼠标。

- 菜单路径：顶部 `Timeline` → `Selection Follows Playhead`，勾上即可。
- 播放头左右移动（`←` `→`、`J` `K` `L`）时，选中片段跟着切换。
- 它选中的是目标轨道上播放头压到的那段；多轨时受轨道 Auto Select（自动选择）控制，不想被选中的轨道把左边自动选择点掉。

## 办法 2：按键选中

| 快捷键 | 作用 |
| --- | --- |
| `Shift+V` | 选中播放头最近的片段（区别于 `V`：`V` 选最近的编辑点 / 切点） |
| `Ctrl+Alt+V` | 选中播放头下所有轨道上压着的片段（macOS 为 `Shift+Option+V`），18.5 之后加入 |

## 办法 3：选切点而不是片段（修剪时用）

| 快捷键 | 作用 |
| --- | --- |
| `V` | 选中离播放头最近的编辑点（切点） |
| `U` | 在该切点的出点 / 入点 / 音视频之间切换选中侧 |
| `,` / `.` | 选中侧波纹挪动 1 帧；`Shift+,` / `Shift+.` 挪 5 帧 |

## 建议

- 粗剪节奏快：开 `Selection Follows Playhead`，方向键走到哪段、哪段自动红框选中，直接接修剪或删除。
- 只想偶尔选一段、不希望选区跟着播放头乱跳：保持关闭，用 `Shift+V` 临时选当前片段。
- 默认键位别扭时：`Workspace → Keyboard Customization`，搜 **Select All Clips Under Playhead** / **Select Nearest Clip**，可以绑到习惯的键（比如 Premiere 式的 `D`）。

相关：[[trim-modes|修剪模式]]、[[ripple-trim|波纹修剪去头去尾]]。
