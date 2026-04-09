## 2026-04-09 - Resolving "Mystery Pauses"
**Learning:** In legacy terminal applications, calling `getch()` without a preceding user prompt creates "mystery pauses" where the application appears to hang, causing user confusion and anxiety.
**Action:** Always pair `getch()` or similar blocking input calls with a centered user prompt (e.g., "Presione cualquier tecla para continuar...") to provide clear feedback and instruction.
