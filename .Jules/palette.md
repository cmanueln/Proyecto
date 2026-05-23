## 2025-05-21 - [Reusable UX Pattern: Centered Navigation Prompts]
**Learning:** Centering the 47-character standardized prompt "Presione cualquier tecla para volver al menu..." on an 80-column legacy terminal display requires `gotoxy(17, y)` to ensure visual balance and resolve 'mystery pauses'.
**Action:** Use `gotoxy(17, 20)` (or similar row) for centered multi-word navigation instructions in future legacy console micro-UX enhancements.
