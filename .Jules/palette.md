## 2026-03-27 - [Standardized Navigation Prompts]
**Learning:** Legacy console applications often suffer from "mystery pauses" where the user doesn't know the program is waiting for input (e.g., `getch()`). Standardizing a clear navigation prompt like "Presione cualquier tecla para volver al menu..." across all report and informational screens significantly improves usability.
**Action:** Always pair `getch()` calls in report/informational screens with a visible instruction to the user on how to proceed.

## 2026-03-27 - [Visual Context via Color Themes]
**Learning:** Using distinct `system("Color")` themes for different sections (e.g., Aqua for Info, Green for Menu, Yellow for Data Entry) provides immediate visual feedback on the current context, helping users navigate complex nested menus.
**Action:** Implement color changes at the entry point of significant UI state changes and ensure the parent menu resets the color upon return to maintain visual consistency.
