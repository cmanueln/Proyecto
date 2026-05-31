# Palette's Journal 🎨

## Mission
Find and implement micro-UX improvements that make the interface more intuitive, accessible, or pleasant to use.

## UX Philosophy
- Users notice the little things.
- Accessibility is not optional.
- Every interaction should feel smooth.
- Good UX is invisible - it just works.

## Critical Learnings

## 2025-05-22 - [Standardized Navigation Prompts]
**Learning:** Silent pauses (mystery pauses) in legacy CLI applications create user confusion, as the user doesn't know the program is waiting for input or has finished its task.
**Action:** Always add a standardized prompt (e.g., "Presione cualquier tecla para volver al menu...") before `getch()` calls in report or output screens to ensure the user knows how to proceed.
