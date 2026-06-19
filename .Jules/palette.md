## 2024-05-22 - [Standardized Persistent Submenus]
**Learning:** Legacy CLI applications often exit submenus after a single action, creating navigation friction. Implementing persistent `while` loops in all menu-driven functions ensures a consistent user experience and reduces the number of keystrokes required for bulk operations.
**Action:** Always wrap menu-driven interfaces in `while` loops with explicit exit conditions and initialize control variables to prevent undefined behavior.

## 2024-05-22 - [Standardized Navigation Prompts]
**Learning:** Users often experience "mystery pauses" on informational screens or report listings. Centering a clear prompt like "Presione cualquier tecla para volver al menu..." at a consistent location (e.g., `gotoxy(17, 20)`) provides necessary feedback and clarity.
**Action:** Include standardized exit prompts on all static informational screens to guide the user back to the primary navigation context.
