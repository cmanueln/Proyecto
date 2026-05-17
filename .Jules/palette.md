
## 2026-05-07 - Reliable Menu Navigation and Persistence
**Learning:** Uninitialized menu control variables in legacy C++ can lead to undefined behavior, causing menus to exit prematurely or skip execution entirely. Wrapping sub-menus in persistence loops significantly reduces 'menu fatigue' by keeping users in the relevant context until they explicitly choose to exit.
**Action:** Always audit for and initialize loop control variables (e.g., opcion = 0) and implement persistence loops in sub-menus to ensure a consistent and reliable navigation experience.
