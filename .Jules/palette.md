## 2026-04-05 - Eliminating "Mystery Pauses" in Terminal UIs
**Learning:** Legacy terminal applications often use `getch()` for flow control. Without a visual prompt, these pauses appear as the program "hanging," creating user anxiety and confusion. Centering a standard "Press any key to continue..." prompt at a consistent location (like `gotoxy(x, 20)`) significantly improves perceived reliability.
**Action:** Always audit for `getch()` calls in console-based applications and ensure each is preceded by a clear, localized instructional prompt.
