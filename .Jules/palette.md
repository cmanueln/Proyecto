## 2025-05-15 - [Avoiding Mysterious Pauses in Legacy Console Apps]
**Learning:** In legacy console applications (like those using Borland C++), `getch()` is frequently used to pause execution so the user can read the output. Without a preceding prompt, the application appears to hang or freeze, creating a "mysterious pause" that degrades the user experience.
**Action:** Always precede `getch()` or similar blocking input calls with a clear, localized prompt (e.g., "Presione cualquier tecla para continuar...") to inform the user that their input is required to proceed.
