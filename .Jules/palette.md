## 2026-05-30 - [Standardized Navigation Prompts]
**Learning:** In legacy CLI applications with blocking input pauses, users experience 'mystery pauses' where it's unclear how to proceed. Standardizing a navigation prompt ('Presione cualquier tecla para volver al menu...') significantly improves clarity.
**Action:** Use `gotoxy(17, 20)` to center the 47-character prompt on fixed-layout screens (80-column terminal), and `cout << endl` to append it to scrolling reports to avoid overwriting data.
