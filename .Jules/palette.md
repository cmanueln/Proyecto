## 2026-05-06 - [Reliability & Navigation Clarity]
**Learning:** Legacy terminal applications often suffer from uninitialized variables causing undefined loop behavior and "mystery pauses" where the screen hangs without instruction.
**Action:** Always audit for and initialize menu control variables (e.g., `opcion = 0`) and provide explicit navigation prompts (e.g., "Presione cualquier tecla...") before blocking input calls like `getch()`.
