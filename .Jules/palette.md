## 2025-05-14 - Standardized Navigation Prompts
**Learning:** Legacy console applications often suffer from 'mystery pauses' where the program waits for input (e.g., via `getch()`) without informing the user. Standardizing navigation prompts (like "Presione cualquier tecla para volver al menu...") significantly reduces cognitive load and improves flow.
**Action:** Always pair blocking input calls in informational screens with a clear, localized prompt.
