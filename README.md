# Desktop Cat Pet (PySide6)

A lightweight, pixel-art desktop cat built with **PySide6** that lives in a transparent, frameless, always-on-top window. Instead of switching animations at random, the cat runs on a small state machine driven by energy and user interaction.

## Features

- **State-based animations:** Supports `idle`, `yawn`, `groom`, `walk_left`, `walk_right`, `sleep`, and `hiss` from a single sprite sheet.
- **Energy system & progress bar:** Energy drains while awake, recovers while sleeping, and displays in a color-shifting bar above the cat (green → yellow → red).
- **Screen-bounded walking:** Walks left and right within `availableGeometry()` at its current height and turns around at screen edges.
- **Interactive dragging & hissing:** Click and drag the cat anywhere on screen. It hisses immediately if dragged while sleeping, or after being dragged more than twice while awake.

## Requirements

- Python 3.9+
- `PySide6`
- Sprite sheet file: `cat 1.6.png` (placed in the working directory)

```bash
pip install PySide6
