## 2026-05-06 - Standardized Informational Screens in Legacy Terminal Apps
**Learning:** Centering a standardized 'Presione cualquier tecla para volver al menu...' prompt at `gotoxy(17, 20)` on an 80-column display, combined with a solid ASCII 219 border and `system("Color B")`, effectively resolves 'mystery pauses' and adds visual polish to informational modules.
**Action:** Use `gotoxy(17, 20)` for 46-character prompts and `gotoxy(30, 10)`/`gotoxy(32, 12)` for centered titles in 80x25 terminal layouts.
