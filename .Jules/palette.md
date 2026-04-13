## 2026-04-13 - Standardizing Menu Persistence
**Learning:** In legacy terminal applications, inconsistent menu behavior (some sub-menus closing after one action while others persist) creates user confusion and 'menu fatigue'. Standardizing all menus to use `while` loops with explicit exit conditions improves predictability and flow.
**Action:** Always audit sub-menu logic for persistence and ensure control variables are initialized to 0 to prevent undefined behavior in loop conditions.

## 2026-04-13 - Centering and Prompts in 80x25 Terminals
**Learning:** An empty screen or a 'mystery pause' where the terminal waits for input without a prompt causes user anxiety. Standardizing feedback prompts like 'Presione cualquier tecla para volver al menu...' at specific coordinates (e.g., `gotoxy(17, 20)`) ensures visual consistency and accessibility.
**Action:** Use `gotoxy(17, 20)` for centering 40-50 character prompts on an 80-column display, and always accompany `getch()` calls with a descriptive prompt.
