
## 2025-05-22 - Standardized Navigation Prompts
**Learning:** Legacy terminal applications often suffer from 'mystery pauses' where the program waits for user input (getch) without informing the user, leading to confusion.
**Action:** Always pair getch() calls in report or informational screens with a standardized prompt like 'Presione cualquier tecla para volver al menu...'. Use gotoxy(17, 20) for centering on 80x25 static screens or 'cout << endl' for scrolling reports.
