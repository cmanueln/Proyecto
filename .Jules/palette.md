## 2026-06-30 - Standardizing Legacy Console Navigation
**Learning:** Standardizing navigation prompts ('Presione cualquier tecla para volver al menu...') and visual framing (ASCII 219) across informational screens significantly reduces user cognitive load and eliminates 'mystery pauses' in legacy console applications. Persistent submenu loops further improve user flow by reducing repetitive navigation steps.
**Action:** Always implement explicit navigation prompts before blocking input calls and wrap submenus in persistent loops to ensure a smooth, predictable user experience.
