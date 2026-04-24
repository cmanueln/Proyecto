## 2026-04-24 - Standardizing Terminal UX Patterns
**Learning:** Legacy terminal applications often suffer from "mystery pauses" (waiting for input without prompting the user) and "menu fatigue" (forcing users back to the main menu after every task). Initializing control variables like 'opcion' is critical to avoid undefined behavior in while loops.
**Action:** Always pair getch() with a user prompt and implement persistent while loops for sub-menus to keep users in their current context. Explicitly initialize loop control variables.
