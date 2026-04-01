## 2026-04-01 - Standardizing Navigation Prompts and Visual Frames
**Learning:** In legacy console applications, unprompted `getch()` calls create "mystery pauses" that confuse users. Using consistent visual frames (ASCII 219) and centered navigation prompts helps maintain a professional and intuitive interface.
**Action:** Always include a user prompt like "Presione cualquier tecla para volver al menu..." before any `getch()` call that pauses the screen, and use standard frame-drawing loops for consistency across modules.
