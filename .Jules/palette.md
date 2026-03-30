## 2026-03-30 - Standardizing Navigation Prompts in Legacy UI

**Learning:** In legacy console applications (like those using `conio.h`), `getch()` is often used to pause the screen for user feedback (e.g., success messages, report displays). Without an explicit prompt, these "mystery pauses" can confuse users who don't know the system is waiting for input.

**Action:** Always provide a clear navigation instruction (e.g., "Presione cualquier tecla para continuar...") immediately before a `getch()` call that is used for pausing. Standardize the position of these prompts (e.g., `gotoxy(24, 20)` for reports or `gotoxy(24, 14)` for short messages) to maintain visual consistency across the application.
