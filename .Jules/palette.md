## 2026-06-24 - [Standardized Navigation Prompts]
**Learning:** Standardizing navigation prompts ('Presione cualquier tecla para volver al menu...') across informational and report screens significantly reduces user cognitive load and eliminates 'mystery pauses' in legacy console applications.
**Action:** Use `gotoxy(17, 20)` for centered prompts on static screens, and `cout << endl` for prompts on scrolling report lists.
