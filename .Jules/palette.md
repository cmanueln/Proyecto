# Palette's UX Journal

## 2026-05-21 - Standardizing Terminal Navigation Prompts
**Learning:** Legacy terminal applications often suffer from 'mystery pauses' where the user is presented with a static screen without clear instruction on how to proceed, leading to confusion. Standardizing on a centered 'Press any key to continue...' prompt resolves this.
**Action:** Use `gotoxy(17, 20)` for centering the 46-character 'Presione cualquier tecla para volver al menu...' prompt on an 80-column display.

## 2026-05-21 - Visual Consistency with ASCII Frames
**Learning:** In a console environment, consistent use of ASCII characters (like 219 for solid frames) creates a sense of a professional, cohesive interface.
**Action:** Implement full-screen frames in informational screens to match the main menu's aesthetic.
