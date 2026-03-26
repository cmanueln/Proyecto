## 2026-03-26 - Mystery Pauses and Centered Feedback
**Learning:** In legacy console applications using `getch()` for pauses, failing to provide a user prompt (e.g., "Presione cualquier tecla...") creates "mystery pauses" where the user is unaware the program is waiting for input. This is a significant friction point in terminal-based UX.
**Action:** Always audit for `getch()` calls and ensure they are preceded by a `cout` or `cprintf` prompt. In this 80x25 layout, use established centering coordinates like `gotoxy(24, 14)`, `gotoxy(26, 14)`, or `gotoxy(24, 20)` for consistency.
