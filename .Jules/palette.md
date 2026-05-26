## 2025-05-22 - Standardized Menu Persistence and Reliability
**Learning:** Legacy console applications often suffer from "menu fatigue" where users are returned to the parent menu after every sub-task. Wrapping sub-menus in persistent loops and ensuring reliable loop entry through variable initialization significantly improves the "invisible" UX by matching user expectations for task-flow.
**Action:** Always audit for uninitialized loop control variables and implement persistence patterns in menu-driven terminal interfaces.
