## 2026-04-15 - Standardizing Menu Persistence and Initialization
**Learning:** Legacy console applications often suffer from 'menu fatigue' and undefined behavior due to uninitialized control variables. Standardizing menu loops and ensuring safe initializations significantly improves reliability and the user flow.
**Action:** Always audit menu functions for uninitialized loop control variables and ensure sub-menus provide persistent access to their operations.
