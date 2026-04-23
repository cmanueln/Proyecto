## 2026-04-23 - Standardized Menu Navigation and Persistence
**Learning:** In legacy terminal applications, users experience 'menu fatigue' when sub-menus return them to the root menu after every action. Converting sub-menus into persistent `while` loops significantly improves task flow. Additionally, initializing control variables like `opcion` is critical for preventing undefined loop behavior.
**Action:** Always wrap sub-menus in persistence loops and explicitly initialize control variables when working with legacy C++ console code.

## 2026-04-23 - Eliminating 'Mystery Pauses'
**Learning:** Every `getch()` call used to pause the screen must be preceded by a user-facing prompt (e.g., 'Presione cualquier tecla para continuar...'). Without this, the application appears to hang, causing user anxiety. Standardizing the location of these prompts (e.g., `gotoxy(17, 20)`) creates a predictable UX pattern.
**Action:** Audit all `getch()` calls and ensure they are paired with a centered instructional prompt in the local language.
