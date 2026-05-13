
## 2026-05-13 - [Menu Reliability and Navigation Feedback]
**Learning:** Legacy terminal applications often suffer from "mystery pauses" and "menu fatigue." Explicitly initializing control variables ensures reliable loop entry, while wrapping sub-menus in loops improves flow by preventing unnecessary returns to the main menu. Standardized navigation prompts provide the necessary feedback for users to understand system pauses.
**Action:** Always audit loop control variables for initialization and ensure sub-menus provide a persistent experience unless the user explicitly chooses to exit. Use centered navigation prompts to resolve pauses.
