## 2026-04-10 - Standardizing Menu Persistence
**Learning:** In legacy terminal applications, users expect sub-menus to persist after an action is completed. Inconsistent behavior where some menus persist (using a `while` loop) and others return to the main menu immediately (no loop) creates a jarring experience and increases "menu fatigue".
**Action:** Always wrap menu-driven interfaces in a persistence loop unless the action is intended to be a one-off transition. Ensure control variables are initialized to avoid undefined behavior.
