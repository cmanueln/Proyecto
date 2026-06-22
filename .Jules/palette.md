## 2024-05-24 - Standardizing Legacy CLI Navigation and Visual Framing
**Learning:** Standardizing navigation prompts ('Presione cualquier tecla para volver al menu...') and visual framing (ASCII 219) across informational screens significantly reduces user cognitive load and eliminates 'mystery pauses'. Persistent loops in sub-menus ensure a predictable flow, keeping users within their selected context until an explicit exit.
**Action:** Always initialize menu choice variables to prevent garbage values from causing premature exits, and use persistent loops for all nested menus.
