# Palette's UX Journal - Proyecto Inventario

## 2026-05-05 - Legacy CLI UX Patterns & Reliability
**Learning:** Legacy terminal applications often suffer from "mystery pauses" where the system waits for input without informing the user, and uninitialized local variables (like menu `opcion`) can cause undefined behavior in loop conditions. Standardizing "Press any key" prompts and explicitly initializing control variables significantly reduces user anxiety and improves application stability.
**Action:** Always audit legacy menu loops for explicit variable initialization and ensure `getch()` calls are paired with centered, descriptive navigation prompts.
