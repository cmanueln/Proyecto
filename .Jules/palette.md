## 2026-03-29 - Improving Terminal Navigation and Credits
**Learning:** In legacy terminal applications, "mystery pauses" (getch() without a prompt) and uninitialized loop variables (opcion) lead to a confusing and potentially broken user experience. Providing clear navigation cues and ensuring reliable state initialization are critical for a "smooth" feel.
**Action:** Always pair `getch()` with a user-facing prompt like "Presione cualquier tecla..." and initialize all menu control variables to a safe default.
