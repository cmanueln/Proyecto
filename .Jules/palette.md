## 2026-06-27 - Standardizing Navigation Feedback
**Learning:** Legacy console applications often suffer from "mystery pauses" where the system waits for user input (via getch()) without providing a prompt. Standardizing a navigation message like "Presione cualquier tecla para volver al menu..." across all report and informational screens significantly reduces user cognitive load and makes the application feel more polished and responsive.
**Action:** Always pair getch() calls at the end of informational or report screens with a standardized navigation prompt.

## 2026-06-27 - Menu Loop Reliability
**Learning:** Uninitialized control variables in menu loops (e.g., 'int opcion;') can lead to undefined behavior, such as immediate exits or skipping menus, depending on the compiler and stack state.
**Action:** Explicitly initialize menu control variables (e.g., 'int opcion = 0;') to ensure predictable UI behavior and a reliable user experience.
