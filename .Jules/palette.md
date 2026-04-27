## 2026-04-27 - Standardizing Menu Persistence and Reliability
**Learning:** Legacy terminal applications often suffer from 'menu fatigue' where users are kicked back to the main menu after every small task. Additionally, uninitialized local variables in loop conditions can lead to undefined behavior, such as loops being skipped entirely depending on stack garbage.
**Action:** Always wrap sub-menus in 'while' loops to provide persistence, and explicitly initialize control variables (e.g., 'opcion = 0') to ensure predictable loop entry.
