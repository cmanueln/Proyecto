## 2023-10-27 - [Legacy C++ Uninitialized Variables & UX Guidance]
**Learning:** Legacy C++ (Turbo/Borland) often lacks automatic variable initialization, leading to undefined behavior in loop conditions (e.g., `while(opcion!=3)`). Additionally, console-based reporting tools often end abruptly without guiding the user on how to exit or return to the main menu.
**Action:** Always explicitly initialize menu control variables and provide clear "Press any key to return..." prompts before `getch()` calls in report screens.
