## 2025-06-08 - [Persistent Menu Navigation]
**Learning:** In legacy CLI applications, users often perform batch operations (e.g., deleting multiple records). Returning them to the parent menu after a single action creates 'menu fatigue' and degrades the UX.
**Action:** Wrap sub-menu logic in persistent `while` loops and ensure control variables are explicitly initialized to prevent undefined behavior.
