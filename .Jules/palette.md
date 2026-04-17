## 2025-05-14 - Standardized Menu Persistence
**Learning:** Legacy CLI applications often suffer from "menu fatigue" when sub-menus return users to the main menu after a single action. Wrapping sub-menus in persistence loops significantly reduces friction. Additionally, always auditing and initializing loop control variables (`opcion`) prevents undefined behavior in environments with legacy compilers.
**Action:** Always wrap sub-menus in `while` loops with an explicit exit case and initialize control variables to 0.
