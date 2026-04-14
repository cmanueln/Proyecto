## 2026-04-14 - Standardizing Menu Persistence
**Learning:** Legacy terminal applications often suffer from "menu fatigue" when sub-menus return users to the parent menu immediately after a single task. Wrapping sub-menus in persistence loops (while loops) improves flow by allowing multiple related tasks without repeated navigation.
**Action:** Always wrap sub-menus in persistence loops and ensure control variables (like `opcion`) are initialized to prevent undefined behavior.
