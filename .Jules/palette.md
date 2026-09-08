## 2025-09-08 - Background Effects Intercepting Pointer Events
**Learning:** In projects with heavy background or seasonal effects (like falling leaves or balloons), these elements often intercept pointer events globally, causing automated tests (like Playwright `click()`) to fail with "subtree intercepts pointer events" unless forced.
**Action:** When writing Playwright UI verification scripts for this project, always consider using `force=True` for `.click()` actions, or explicitly ignore background effect layers if testing user interactivity.
