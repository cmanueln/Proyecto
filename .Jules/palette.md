## 2026-04-21 - Menu Persistence and Visual Consistency
**Learning:** In legacy terminal applications, users expect sub-menus to remain active after a task is completed. Returning to the main menu immediately (menu fatigue) disrupts flow. Additionally, uninitialized control variables can cause unpredictable loop behavior.
**Action:** Wrap sub-menus in `while` loops and explicitly initialize `opcion = 0` to ensure predictable navigation. Use standardized visual frames (ASCII 219) for consistent branding across modules.
