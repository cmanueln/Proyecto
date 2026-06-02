## 2025-05-22 - Standardized Navigation and Persistence Patterns for Legacy CLI
**Learning:** Legacy terminal applications often suffer from 'mystery pauses' (input waits without prompts) and 'menu fatigue' (sub-menus exiting after a single action). Standardizing feedback positioning and implementing sub-menu persistence significantly improves perceived reliability.
**Action:** Use 'gotoxy(17, 20)' for centering feedback prompts on 80-column displays and wrap sub-menu switch blocks in 'while' loops with explicit 'opcion = 0' initialization.
