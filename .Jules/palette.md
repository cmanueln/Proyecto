## 2026-04-08 - Standardizing Navigation Prompts in Modificaciones
**Learning:** Legacy terminal applications often suffer from "mystery pauses" where `getch()` is used without a user prompt. This violates the UX principle of feedback, as users cannot distinguish between a system hang and a wait for input.
**Action:** Always precede `getch()` with a horizontally centered prompt (e.g., `gotoxy(20, y)`) in the application's native language to provide clear instructions for continuation.
