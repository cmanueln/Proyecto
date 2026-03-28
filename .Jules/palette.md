## 2026-03-28 - Initializing UX Journal
**Learning:** Legacy console applications often lack feedback for terminal-based wait states (like `getch()`), leading to 'mystery pauses' that confuse users. Uninitialized loop variables in C++ can lead to unpredictable UI behavior on some systems.
**Action:** Always provide a clear instruction (e.g., "Presione cualquier tecla...") before any input-blocking call. Ensure all variables used in loop conditions are explicitly initialized.
