## 2026-06-28 - Standardized Navigation Prompts
**Learning:** Standardizing navigation prompts ('Presione cualquier tecla para volver al menu...') across informational and report screens in legacy CLI applications eliminates 'mystery pauses' and reduces cognitive load by providing clear instructions on how to exit a static view.
**Action:** Always append a clear navigation prompt before `getch()` or equivalent blocking input calls in console applications to ensure the user knows the system is awaiting their input.
