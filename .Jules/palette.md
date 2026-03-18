## 2025-05-15 - Improving the credits screen and preventing mystery pauses
**Learning:** Legacy console applications often have 'mystery pauses' where `getch()` is called without a preceding prompt, leading to user confusion. The `derechos()` function is often a placeholder that can be improved to provide a more polished feel.
**Action:** Always ensure `getch()` is preceded by a descriptive prompt in Spanish, and fill placeholder screens like `derechos()` with appropriate headers and navigation instructions.

## 2025-05-15 - Initializing loop control variables in legacy C++
**Learning:** In legacy C++ environments, uninitialized local variables used in loop conditions (like `opcion` in a `while` loop) can contain garbage values. If this garbage value matches the loop's exit condition, the entire menu or screen may be skipped, leading to a broken and confusing user experience.
**Action:** Always manually initialize menu selection variables to `0` or a neutral value before entering a `while` loop that depends on them.
