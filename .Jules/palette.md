## 2024-11-20 - Navigation Clarity and State Stability
**Learning:** In legacy console applications, uninitialized state variables (like menu options) can lead to unpredictable app behavior or crashes. Additionally, functions like `getch()` cause "mystery pauses" if not accompanied by a clear user-facing prompt.
**Action:** Always initialize loop control variables and ensure every screen-pausing interaction is preceded by an instructional prompt (e.g., "Presione cualquier tecla...").
