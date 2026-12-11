---
title: Source Viewer 与 Timeline Viewer 切换
publish: true
date: 2026-12-11
tags:
  - davinci
  - viewer
---

Resolve 右上角只有一个检视器窗口，它会根据你点的对象在两种身份之间切换：

- **Source Viewer（源片段检视器）**：双击左上 Media Pool 里的原始素材后载入，看的是还没上时间轴的完整原片，用来标 `I` / `O` 再上轨。
- **Timeline Viewer（时间轴检视器）**：点击时间轴上的片段后载入，看的是已经进时间线的剪辑结果。

## 切换焦点快捷键

| 作用 | Windows |
| --- | --- |
| 在源 / 时间轴检视器之间来回切换 | `Q` |
| 源片段模式切换（Cut 页磁带 / 片段） | `Shift+Q` |
| 直接激活源检视器 | `Ctrl+3` |
| 直接激活时间轴检视器 | `Ctrl+5` |
| 交换两边显示内容 | `Ctrl+PageUp` |

## 要点

- 切到哪个检视器，`I` / `O`、空格、`J` `K` `L`、`F9` / `F10` 这些动作就作用在哪个上面，所以先按 `Q` 确认焦点再标出入点。
- 如果按 `Q` 没反应或动作不对，说明改过键盘预设：去 `Workspace → Keyboard Customization`，搜 **Viewer Toggle** 重新绑定。
- Cut 页还有 `Shift+Q` 在「源磁带模式 / 源片段模式」之间切换；左上角源磁带按钮也能回到整盘素材浏览视图。

相关：[[add-clip-to-timeline|把带出入点的素材放到时间轴]]、[[match-frame|Match Frame 回到原始素材]]。
