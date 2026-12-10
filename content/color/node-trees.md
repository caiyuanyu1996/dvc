---
title: Node trees
publish: true
date: 2026-12-10
tags:
  - davinci
  - color
  - nodes
---

Color nodes break the grade into separate steps. Serial nodes stack one correction after another; parallel nodes work on different parts of the frame at the same time.

## Node types

- **Serial** — corrections in a line; each node affects the whole result so far.
- **Parallel** — split the frame into regions that grade side by side, then merge.
- **Power Window / Mask** — isolate a face, background, or object within a node.
- **Qualifier** — isolate by color or luminance.

## Organize

- One job per node: exposure, white balance, contrast, look.
- Name nodes so the grade reads down the tree.
- Isolate only what needs a different treatment; leave the rest balanced globally.

Related: [[color/balance|balance and contrast]], [[color/look|building a look]].
