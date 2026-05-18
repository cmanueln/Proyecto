## 2026-05-07 - Standardizing navigation prompts
**Learning:** Legacy terminal applications often use `getch()` for pauses without providing visual feedback, leading to "mystery pauses" where users are unsure if the system has crashed or is waiting for input.
**Action:** Always include a centered prompt like 'Presione cualquier tecla para continuar...' at `gotoxy(20, y)` before `getch()` calls to ensure clear navigation and reduce user anxiety.
