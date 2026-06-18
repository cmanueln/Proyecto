## 2026-06-18 - Standardized Navigation Prompts
**Learning:** Legacy terminal applications often use `getch()` which causes "mystery pauses" where the user doesn't know the system is waiting for input.
**Action:** Always provide a standardized prompt like "Presione cualquier tecla para volver al menu..." at a consistent location (e.g., gotoxy(17, 20)) before calls to `getch()` in informational screens.
