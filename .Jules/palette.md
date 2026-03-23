# Palette's UX Journal

## 2026-03-23 - Standardization of the Credits Screen
**Learning:** Legacy console applications often have 'dead' or empty screens that confuse users. Using consistent visual frames (ASCII 219) and clear navigation prompts ('Presione cualquier tecla...') ensures the user never feels lost in a 'mystery pause'.
**Action:** Always implement a standard 80x25 frame and centered text for informational screens like 'derechos()', and ensure every 'getch()' has a preceding instruction.
