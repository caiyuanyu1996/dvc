---
title: Node basics
publish: true
date: 2026-12-10
tags:
  - davinci
  - fusion
  - nodes
---

Fusion works as a node tree: each node does one operation, and connectors pass the image from left to right. Reading the tree means following the pipe, not a layers panel.

## Core nodes

- **MediaIn / MediaOut** — bring the clip in and send the result out.
- **Transform** — position, scale, rotate the image.
- **Merge** — combine two inputs (background and foreground).
- **Color / Blur / Mask** — adjust or isolate parts.

## Reading the flow

- The background feeds one Merge input, the foreground the other.
- Stack operations in order: mask first, then color, then transform as needed.
- A messy result usually traces back to a connector feeding the wrong input.

## Practical

- Name nodes as the build grows; otherwise the tree stops reading.
- Duplicate a working node instead of rebuilding it.

Related: [[fusion/animation|animation and keyframes]].
