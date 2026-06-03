## 2025-05-22 - Standardized Navigation Prompts
**Learning:** Legacy console applications often suffer from "mystery pauses" where the program waits for user input (getch) without feedback. Centering prompts like 'Presione cualquier tecla...' at standard terminal coordinates (e.g., gotoxy(20, 15) for errors or gotoxy(20, 24) for success) significantly improves user intuition.
**Action:** Always pair getch() calls with a descriptive navigation prompt to ensure the user knows an interaction is required.
