## 2026-03-27 - Standardizing Navigation Prompts in Legacy CLI
**Learning:** In legacy console applications, users often face "mystery pauses" where the application waits for input (e.g., `getch()`) without providing any visual cue. Standardizing a navigation prompt across all such points significantly improves perceived reliability and reduces user confusion.
**Action:** Always pair blocking input calls like `getch()` with a descriptive prompt like "Presione cualquier tecla para volver al menu..." to clarify the application state.
