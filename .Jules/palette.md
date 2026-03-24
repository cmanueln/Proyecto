## 2026-03-24 - Initial UX Improvements for Legacy Console App
**Learning:** In legacy C++ console applications using `<conio.h>`, uninitialized local variables (like `opcion`) used in menu loops can lead to undefined behavior, such as menus being skipped if the garbage value matches the exit condition. Always initialize these variables to `0`.
**Action:** When working on legacy CLI tools, audit all `while` loop control variables for explicit initialization to ensure consistent navigation.

**Learning:** Empty placeholder screens (like `derechos()`) cause "dead ends" in the UX. Providing a visual frame and an explicit "Press any key to return" prompt is essential for maintaining user flow and professional polish in 80x25 layouts.
**Action:** Use a standardized ASCII frame (char 219) and centered instructions for all informational screens in this environment.
