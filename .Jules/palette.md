## 2025-06-14 - Standardized Navigation Prompts
**Learning:** Legacy terminal interfaces often suffer from "mystery pauses" where users are unsure why the application has stopped. Standardizing navigation prompts ('Presione cualquier tecla...') at consistent coordinates (gotoxy(20, 15) for errors, gotoxy(20, 24) for successes) significantly improves user confidence and flow.
**Action:** Always include explicit, centered navigation prompts before `getch()` calls in legacy CLI environments to guide the user's next action.

## 2025-06-14 - Defensive Loop Initialization
**Learning:** In C++, uninitialized local variables used in loop conditions (like `while(opcion!=7)`) lead to undefined behavior, where a menu might immediately exit or fail to enter depending on the stack's garbage values.
**Action:** Explicitly initialize menu control variables (e.g., `opcion = 0`) immediately before their respective loop blocks to ensure reliable UI navigation.
