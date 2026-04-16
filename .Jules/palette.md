## 2026-04-16 - Standardizing Feedback Prompts and Menu Reliability
**Learning:** Legacy terminal applications often suffer from "mystery pauses" where `getch()` is called without a user prompt, and uninitialized menu variables can cause unpredictable navigation behavior. Centering prompts at `gotoxy(20, y)` or `gotoxy(17, y)` provides a consistent experience.
**Action:** Always initialize menu control variables and provide explicit instructions (e.g., "Presione cualquier tecla...") before any input-blocking call like `getch()`.
