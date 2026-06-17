# Palette UX Journal - Critical Learnings

This journal records critical UX and accessibility insights discovered during the enhancement of the Inventory and Billing System.

## 2025-05-15 - [Persistent Menu Navigation]
**Learning:** Legacy console applications often kick users back to the main menu after a single action, which disrupts workflow and increases cognitive load. Implementing persistent `while` loops in sub-menus creates a "sticky" context that aligns better with user expectations for repetitive tasks (like data entry or deletion).
**Action:** Always wrap sub-menu logic in persistent loops with explicit exit options to maintain user context.

## 2025-05-15 - [Uninitialized Menu Variables]
**Learning:** Using uninitialized integer variables for menu selection (e.g., `while(opcion != 7)`) in C++ leads to undefined behavior, where the menu might fail to display if the memory garbage happens to match the exit condition.
**Action:** Explicitly initialize navigation control variables (e.g., `int opcion = 0`) to ensure predictable loop execution and a stable first-view experience.
