## 2026-03-10 - [Legacy C++ Uninitialized Variable Pattern]
**Learning:** Legacy console applications often rely on compiler-specific behavior for variable initialization. Uninitialized local variables (e.g., 'int opcion;') used in menu loops can contain garbage values, potentially bypassing user interaction or causing immediate exits if the garbage value matches a loop-break condition.
**Action:** Always verify and initialize control variables (like 'opcion') to a neutral state (e.g., '0') when working with legacy C++ or similar low-level languages to ensure consistent UI behavior.
