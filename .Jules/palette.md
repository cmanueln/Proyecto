## 2026-04-25 - Legacy Console UI Stability & Persistence
**Learning:** Legacy console applications often suffer from 'menu fatigue' (repeatedly returning to parent menus) and undefined behavior due to uninitialized control variables in `while` loops.
**Action:** Always initialize loop control variables (e.g., `opcion = 0`) and implement persistence loops in sub-menus to improve flow and reliability.
