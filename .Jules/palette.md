
## 2026-04-26 - Navigation Persistence & Variable Initialization
**Learning:** Legacy terminal applications often suffer from 'menu fatigue' when sub-menus return to the parent after a single action. Additionally, uninitialized variables in C++ can cause intermittent loop failures.
**Action:** Always wrap sub-menus in 'while' loops for persistence and explicitly initialize control variables (e.g., 'opcion = 0') to ensure reliable UI entry.
