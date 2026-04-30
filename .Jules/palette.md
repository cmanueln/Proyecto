# UX Journal - Palette 🎨

## 2026-04-30 - Standardizing Navigation Prompts and Menu Initialization
**Learning:** Legacy terminal applications often suffer from "mystery pauses" where the system waits for user input (e.g., `getch()`) without providing visual cues. Additionally, uninitialized control variables in `while` loops can lead to undefined behavior or skipped menus.
**Action:** Always initialize menu control variables (e.g., `opcion = 0`) and provide clear navigation prompts like "Presione cualquier tecla para volver al menu..." before any blocking input call. Centering these prompts (e.g., `gotoxy(17, 20)` for ~46 chars) improves visual balance on 80-column displays.
