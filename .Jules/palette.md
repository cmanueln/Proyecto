## 2026-04-19 - Standardized Menu Screen Persistence and Initialization
**Learning:** Legacy terminal applications often suffer from 'menu fatigue' and undefined behavior due to uninitialized local variables. Wrapping sub-menus in persistent `while` loops and explicitly initializing control variables to `0` ensures a predictable and fluid user experience.
**Action:** Always audit for uninitialized `opcion` variables in menu functions and implement persistent loop patterns in all navigational sub-modules to keep users within their current context until they explicitly choose to exit.
