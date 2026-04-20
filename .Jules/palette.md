## 2026-04-20 - Standardized Navigation Feedback
**Learning:** In legacy terminal applications, users often experience 'mystery pauses' when the program waits for a `getch()` input without a visible prompt. Standardizing feedback at `gotoxy(x, 20)` or similar centered coordinates significantly improves the intuitiveness of the interface.
**Action:** Always ensure a visible 'Presione cualquier tecla...' or equivalent prompt exists before any UI-pausing `getch()` call.

## 2026-04-20 - Sub-menu Loop Persistence
**Learning:** Terminal-based sub-menus that return immediately to the main menu after one action cause 'menu fatigue'. Wrapping these in `while` loops improves workflow efficiency.
**Action:** Wrap sub-menu logic in persistence loops and ensure control variables like `opcion` are explicitly initialized to `0` to prevent undefined behavior.
