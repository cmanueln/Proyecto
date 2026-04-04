## 2026-04-04 - Standardized Navigation Prompts
**Learning:** Legacy console applications using `getch()` for pausing screens often suffer from 'mystery pauses' where the user is unaware the program is waiting for input. Horizontal centering for these prompts on an 80-column display can be achieved using `gotoxy(17, 20)` for a ~46 character string like 'Presione cualquier tecla para volver al menu...'.
**Action:** Always precede `getch()` with a user-facing prompt and use standardized coordinates (`gotoxy(17, 20)`) for centered navigation instructions in this 80x25 terminal layout.
