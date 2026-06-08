## 2025-06-07 - Standardized Navigation Prompts and Menu Reliability
**Learning:** Legacy terminal applications often suffer from "mystery pauses" where the screen clears or displays feedback but fails to instruct the user on how to proceed. Additionally, uninitialized menu variables can lead to unpredictable navigation loops.
**Action:** Always initialize menu control variables to a known safe state (e.g., `0`) and provide centered, standardized navigation prompts ("Presione cualquier tecla...") before `getch()` calls to ensure user awareness of the system's state.
