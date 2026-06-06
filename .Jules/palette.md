# Palette's UX Journal

## 2025-06-06 - Standardizing Menu Persistence
**Learning:** Legacy CLI applications often lack persistent sub-menu loops, leading to "menu fatigue" where users must re-navigate the entire menu tree after a single operation.
**Action:** Always wrap sub-menu switch statements in a `while` loop controlled by the "exit/return" option to improve navigation efficiency.
