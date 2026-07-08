# Palette's UX Journal

## 2026-02-27 - Standardizing Navigation Prompts
**Learning:** Legacy console applications often suffer from "mystery pauses" where the system waits for user input (via `getch()`) without providing a visual cue. This increases cognitive load as the user isn't sure if the program is hung or waiting.
**Action:** Always pair `getch()` with a clear navigation prompt (e.g., "Presione cualquier tecla para volver al menu...") to ensure the user knows an interaction is required.
