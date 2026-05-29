## 2025-05-22 - Persistent Menu Loops and Initialization
**Learning:** In legacy CLI applications, wrapping menus in `while` loops prevents "menu fatigue" (being kicked back to the main menu after every action). Crucially, uninitialized local variables used in loop conditions can contain garbage values (including the exit value), causing loops to be skipped entirely.
**Action:** Always initialize loop control variables (e.g., `int opcion = 0`) and move `clrscr()` inside the loop for a smooth interactive experience.

## 2025-05-22 - Line Count Constraints vs. Refactoring
**Learning:** Wrapping existing code blocks in new control structures (like `while` loops) often requires re-indenting the entire block, which quickly exceeds a 50-line "micro-UX" limit.
**Action:** When a UX improvement requires wrapping large blocks, prioritize the functional benefit while documenting the reason for exceeding the line limit in the PR description.
