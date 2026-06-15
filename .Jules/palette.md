## 2025-05-14 - Standardizing Sub-menu Persistence
**Learning:** Legacy terminal applications often lack persistent context in sub-menus, causing users to be kicked back to the main menu after a single action. Standardizing these sub-menus with `while` loops and explicit variable initialization (e.g., `opcion = 0`) creates a more predictable and efficient navigation flow.
**Action:** Audit all sub-menu functions for persistent loops and ensure they include a clear exit option that returns the user to the previous menu level.
