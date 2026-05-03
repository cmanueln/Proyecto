## 2026-05-03 - Reliable Menu Navigation and Standardized Report Prompts
**Learning:** Legacy terminal applications often suffer from 'mystery pauses' and undefined behavior due to uninitialized control variables and lack of instructional feedback. Initializing menu choice variables ensures predictable loop entry, and standardized prompts reduce user anxiety during system waits.
**Action:** Always audit for uninitialized local variables used in loop conditions and provide explicit 'Press any key...' guidance before blocking calls like 'getch()'.
