## 2026-04-12 - Standardizing Menu Persistence
**Learning:** Inconsistent navigation patterns, where some sub-menus return to the main menu immediately after a task while others persist, create "menu fatigue" and a disjointed user experience. Additionally, relying on uninitialized local variables for loop conditions in legacy C++ is a risk for undefined behavior.
**Action:** Wrap all sub-menus in `while` loops to provide a consistent "stay-until-exited" experience and ensure all control variables are explicitly initialized to 0.
