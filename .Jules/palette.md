## 2025-03-13 - Legacy Console UX: Mystery Pauses and Uninitialized Loops

**Learning:** In legacy console applications using `getch()`, the program can appear frozen if no prompt is provided, leading to a "mystery pause" that confuses users. Additionally, uninitialized variables in menu loops (like `opcion`) can lead to undefined behavior, such as menus skipping or the application exiting unexpectedly.

**Action:** Always pair `getch()` with a clear user prompt in the local language (e.g., "Presione cualquier tecla para continuar...") and ensure all loop control variables are explicitly initialized to a safe default (e.g., `0`) to guarantee predictable UI transitions.
