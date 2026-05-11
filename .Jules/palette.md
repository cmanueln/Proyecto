## 2026-05-06 - [Standardized Navigation Loops and Reliable Entry]
**Learning:** Legacy terminal applications often lack menu persistence, causing "menu fatigue" when users are kicked back to the main menu after a single task. Additionally, uninitialized control variables in loop conditions (e.g., `while(opcion != 7)`) can lead to undefined behavior, such as menus closing immediately if the garbage value matches the exit condition.
**Action:** Always wrap sub-menus in `while` loops to provide persistence and explicitly initialize `opcion` variables to `0` to ensure reliable loop entry.
