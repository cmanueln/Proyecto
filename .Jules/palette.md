## 2026-04-03 - Avoiding "Mystery Pauses"
**Learning:** In legacy console applications, users can become confused by unprompted `getch()` calls, which halt program execution without visual feedback. Always provide a clear instruction (e.g., "Presione cualquier tecla para continuar...") before waiting for input.
**Action:** Audit and add descriptive prompts before all standalone `getch()` calls that follow informational messages or state changes.
