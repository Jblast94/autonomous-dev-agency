# Palette's Journal - Critical UX/A11y Learnings

This journal records critical learnings about accessibility patterns, UX enhancements, and user behavior specific to this agency's tools.

## 2026-02-02 - Multi-line Inputs for Scripts
**Learning:** Dashboard command inputs are often used for pasting shell scripts or Python code. Single-line inputs (st.text_input) force users to squash code, causing frustration and errors.
**Action:** Always use st.text_area for inputs that might accept code or multi-line text, and include helper text.
