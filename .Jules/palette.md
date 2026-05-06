## 2026-05-06 - [Terminal UX: Initialization and Persistence]
**Learning:** In legacy terminal applications, local control variables (like `opcion`) must be explicitly initialized to avoid undefined behavior when entering loop-based menus. Additionally, sub-menus should implement persistent loops to prevent "menu fatigue" where a user is unexpectedly returned to a parent menu after a single action.
**Action:** Always audit menu control variables for initialization and wrap sub-menu logic in `while` loops to allow multiple operations.
