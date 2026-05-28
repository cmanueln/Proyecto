## 2025-05-22 - Resolving 'Mystery Pauses' in Legacy Console UIs
**Learning:** Legacy terminal applications frequently use `getch()` to pause execution for user review, but without an explicit printed instruction, this creates a 'mystery pause' where the interface appears frozen or non-responsive to the user.
**Action:** Standardize the use of centered navigation prompts (e.g., `gotoxy(20, y); cout << "Presione cualquier tecla para continuar...";`) immediately preceding every `getch()` call to ensure the user is always aware of the required interaction.

## 2025-05-22 - Predictable Menu Navigation via Variable Initialization
**Learning:** C++ compilers do not always zero-initialize local variables. In legacy code using `while (opcion != EXIT_CODE)` loops, an uninitialized `opcion` variable containing garbage memory can accidentally match the exit condition, causing menus to be skipped entirely.
**Action:** Explicitly initialize all menu control variables to `0` at the start of the function scope to ensure predictable and reliable loop entry.
