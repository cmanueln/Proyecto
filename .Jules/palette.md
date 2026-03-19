## 2025-01-24 - Mystery Pauses in Legacy Console Applications
**Learning:** In legacy console environments using `getch()`, users are often left in a state of "mystery pause" where the application is waiting for input but provides no visual indicator or instruction. This significantly degrades the user experience as the user might think the program has crashed or hung.
**Action:** Always ensure that every `getch()` call is preceded by a clear, localized user prompt (e.g., "Presione cualquier tecla para continuar...") to provide explicit guidance and maintain interaction flow.
