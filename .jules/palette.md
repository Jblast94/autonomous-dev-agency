## 2026-02-05 - Dashboard UX & Performance
**Learning:** Streamlit apps require explicit delays in `st.rerun()` loops to avoid UI freezing. Also, `st.text_area` is significantly better for command inputs than `st.text_input` as it communicates "multi-line supported".
**Action:** Always verify auto-refresh logic includes `time.sleep()` and default to `text_area` for shell/code inputs.
