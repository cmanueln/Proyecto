## 2025-05-22 - Standardized Navigation Prompts
**Learning:** Legacy console applications often suffer from "mystery pauses" where the user is presented with a static screen and no clear instruction on how to proceed. Standardizing a navigation prompt across all informational and report screens reduces cognitive load and makes the application feel more responsive and professional.
**Action:** Use a consistent prompt like "Presione cualquier tecla para volver al menu..." centered at the bottom of the screen (e.g., `gotoxy(17, 20)` for an 80-column display) or appended to scrolling lists.
