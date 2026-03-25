## 2026-03-25 - Eliminating "Mystery Pauses" in Legacy CLI
**Learning:** In legacy terminal applications (Borland/Turbo C++ style), using `getch()` for screen pauses without a preceding user prompt causes "mystery pauses" where the user doesn't know the program is waiting for input. This is especially problematic in error handling blocks where the message might be cleared immediately after.
**Action:** Always pair `getch()` with a clear instruction (e.g., "Presione cualquier tecla para continuar...") and ensure appropriate positioning with `gotoxy` to maintain visual consistency.
