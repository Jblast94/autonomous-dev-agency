# Palette's UX Journal 🎨

## 2025-05-15 - Streamlit Auto-Refresh Loops
**Learning:** In Streamlit apps, `st.rerun()` inside a checkbox condition creates a tight loop that consumes excessive CPU and freezes the browser if no delay is added.
**Action:** Always include `time.sleep(n)` before `st.rerun()` when implementing auto-refresh features to ensure a responsive UI and respect system resources.
