
## 2026-05-06 - [Loop Initialization and Persistence]
**Learning:** Legacy terminal applications often rely on uninitialized local variables for loop conditions, which can lead to undefined behavior or immediate exits. Persistent sub-menus significantly improve UX by preventing "menu fatigue".
**Action:** Always initialize menu control variables (e.g., 'opcion') to 0 and wrap sub-menus in 'while' loops to ensure predictable navigation and persistence.
