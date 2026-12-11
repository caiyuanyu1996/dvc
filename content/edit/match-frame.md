---
title: Match Frame 回到原始素材
publish: true
date: 2026-12-11
tags:
  - davinci
  - match-frame
  - source
---

## 默认快捷键：`F`

时间轴上选中片段、或把播放头压在目标帧上，按 **`F`**（Match Frame 匹配帧）：

- 源监视器自动载入这条片段对应的**原始素材文件**；
- 播放头正好停在时间轴当前这一帧；
- 素材上同时带出该片段在时间轴里所用的入点、出点范围，方便重新调 I/O 再上轨。

菜单路径：`Clip → Match Frame to Source Clip`；按钮在时间轴检视器右下角、入点按钮左边。

## 两种打开方式的差别（关键）

| 操作 | 载入到源监视器的是什么 | 改 I/O 会怎样 |
| --- | --- | --- |
| **双击时间轴片段** | 片段实例（已裁过的部分，带当前时间轴 I/O） | 改出入点会直接回写时间轴上这段 |
| **按 `F`（Match Frame）** | 原始源文件，定位到当前帧 | 重新标 I/O 后再上轨，不影响时间轴现有片段 |

## 补充回到原素材的方式

1. **媒体池自动高亮**：选中时间轴片段后，左上 Media Pool 里对应的原始素材会被点亮高亮，直接在池里双击打开完整原片。
2. **双检视器切换**：并排开着 Source / Timeline Viewer 时，按 `Q` 在两者间切换焦点；`Ctrl+PageUp` 交换两边内容。
3. 按 `F` 前先把红色播放头压在目标片段上，多轨时留意是哪条轨被取到匹配帧。
4. 若 `F` 被改过没反应：`Workspace → Keyboard Customization` 搜 **Match Frame** 重新绑定。

相关：[[source-timeline-viewer|Source Viewer 与 Timeline Viewer 切换]]。
