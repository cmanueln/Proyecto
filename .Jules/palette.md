## 2026-04-29 - [Reliable Menu Navigation]
**Learning:** Uninitialized control variables in legacy C++ terminal applications can lead to undefined behavior, such as skipping menu loops entirely or entering them with garbage data.
**Action:** Always initialize `opcion` or similar menu control variables to `0` to ensure predictable entry into `while` loops.

## 2026-04-29 - [Polished Informational Screens]
**Learning:** Empty or minimal informational screens (like credits) create a 'hollow' feel in an application. Adding consistent framing and navigation prompts makes the software feel complete and professional.
**Action:** Use standardized ASCII frames (219) and centered navigation prompts ('Presione cualquier tecla para volver al menu...') for all terminal-based informational modules.
