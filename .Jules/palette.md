## 2026-03-20 - Enhanced Credits Screen and Loop Reliability
**Learning:** In legacy console applications, every screen transition and user pause should be accompanied by clear instructional prompts to avoid 'mystery pauses'. Furthermore, ensuring all loop-controlling variables are initialized prevents unpredictable application behavior.
**Action:** Always provide a 'Presione cualquier tecla...' prompt before `getch()` calls and verify that control variables are initialized to a safe default before entering `while` loops.
