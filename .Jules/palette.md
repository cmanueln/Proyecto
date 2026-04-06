## 2026-04-06 - Fixing Mystery Pauses in Legacy Terminal
**Learning:** In legacy terminal applications, users can become anxious when the screen freezes without feedback (mystery pauses). Always precede `getch()` or similar input blocks with a clear, centered instruction.
**Action:** Use `gotoxy(x, y)` to center 'Presione cualquier tecla para continuar...' (Spanish) or 'Press any key to continue...' (English) before any blocking input.
