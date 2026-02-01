# Palette's Journal

This journal documents critical UX and accessibility learnings from the field.
See the system prompt for usage guidelines.

## 2026-02-01 - Fix Tight Loop in Streamlit Auto-Refresh
**Learning:** Reactive frameworks like Streamlit re-execute the entire script on `rerun()`. A `checkbox` triggering `st.rerun()` without a delay creates an immediate infinite loop, consuming 100% CPU and potentially locking the UI.
**Action:** Always include a `time.sleep(n)` before `st.rerun()` in auto-refresh logic to define the polling interval explicitly.
