## 2025-06-16 - [Persistent Terminal Navigation]
**Learning:** Legacy terminal interfaces benefit significantly from persistent loops in sub-menus and standardized navigation prompts. Initializing menu variables (like `opcion = 0`) prevents undefined behavior, while explicit prompts like "Presione cualquier tecla para volver al menu..." eliminate "mystery pauses" where users are unsure if the application has hung or is waiting for input.
**Action:** Always implement persistent `while` loops for sub-menus and provide centered, consistent navigation feedback in terminal-based UI contexts.
