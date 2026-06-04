## 2025-05-22 - Standardized Navigation Prompts
**Learning:** Legacy terminal applications often suffer from "mystery pauses" where the program waits for input (getch) without informing the user. Standardizing navigation prompts improves UX by providing clear instructions.
**Action:** Use "Presione cualquier tecla para volver al menu..." consistently. For scrolling reports, append via cout. For static screens, use gotoxy(17, 20) to center the prompt on an 80-column display.
