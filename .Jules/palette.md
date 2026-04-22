## 2026-04-22 - Menu Persistence and Uninitialized State
**Learning:** Legacy terminal applications often suffer from "menu fatigue" when sub-menus return immediately to the parent menu after a single action. Additionally, uninitialized control variables in `while` loops can lead to undefined behavior, such as skipping menus or infinite loops.
**Action:** Wrap sub-menus in `while` loops with explicit exit options and always initialize control variables (e.g., `opcion = 0`) to ensure predictable navigation flow and improved UX.
