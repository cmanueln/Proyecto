# Palette's Journal - Critical UX Learnings

## 2025-05-14 - Standardized Navigation and Persistence
**Learning:** Legacy terminal applications often suffer from "mystery pauses" where users are unsure if the program is waiting for input or has finished. Using a persistent loop in menus and a standardized 47-character prompt ('Presione cualquier tecla para volver al menu...') centered at `gotoxy(17, y)` provides a consistent and predictable user experience.
**Action:** Always wrap menu logic in persistent `while` loops and use the standardized navigation prompt for informational or report screens.
