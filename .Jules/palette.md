# Palette's UX Journal

## 2025-06-07 - Standardized Navigation Prompts
**Learning:** Legacy terminal applications often suffer from "mystery pauses" where `getch()` is called without user feedback, leading to confusion. Standardizing instructional prompts (e.g., "Presione cualquier tecla para continuar...") at centered coordinates (e.g., `gotoxy(20, 15)` or `gotoxy(17, 20)`) significantly improves the perceived flow.
**Action:** Always pair `getch()` calls with a visible prompt, ensuring it is centered relative to the 80-column terminal (start at column 17-20).
