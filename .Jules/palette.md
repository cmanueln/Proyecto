# 🎨 Palette's UX Journal

## 2026-05-04 - Persistent Sub-Menus and Reliable Navigation
**Learning:** In terminal-based UIs, kicking the user back to the main menu after a single sub-task (like adding one product) creates "menu fatigue." Persistent loops in sub-menus improve flow. Additionally, uninitialized control variables for these loops lead to unpredictable behavior.
**Action:** Always wrap sub-menus in `while` loops and explicitly initialize `opcion` variables to `0`.
