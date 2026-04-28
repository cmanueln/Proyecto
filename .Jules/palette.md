## 2026-04-28 - [Standardized Credits Screen]
**Learning:** Empty or minimalist screens in legacy terminal applications create "dead ends" that confuse users. Providing a clear visual frame and navigation instructions ("Presione cualquier tecla para volver al menu...") restores user confidence and flow.
**Action:** Always audit informational screens for proper framing and explicit return instructions. Use gotoxy(30, 10) and gotoxy(32, 12) for centered titles and gotoxy(17, 20) for 80-column navigation prompts.
