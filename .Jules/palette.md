## 2024-05-24 - Eliminating Mystery Pauses in Terminal UIs
**Learning:** In legacy console applications, functions like `getch()` cause the program to halt without warning, creating "mystery pauses" that confuse users. Always precede blocking input calls with a clear instructional prompt.
**Action:** Always audit `getch()`, `system("pause")`, or similar blocking calls and ensure they are paired with a `cout` or `printf` explaining what the user needs to do to proceed.

## 2024-05-24 - Initialization of Loop Control Variables
**Learning:** Legacy C++ environments often don't zero-initialize local variables. When these are used in `while` loop conditions (like menu options), it can lead to immediate exits or undefined behavior if the random memory value matches the exit condition.
**Action:** Explicitly initialize all local variables used in control flow logic, especially in legacy codebases.
