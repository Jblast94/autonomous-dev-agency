## 2025-05-22 - Code Input Fields
**Learning:** Single-line inputs for code (like shell or python scripts) frustrate users by hiding context. Multi-line text areas with resize handles immediately signal "you can paste a script here".
**Action:** Always prefer `st.text_area` over `st.text_input` for command/script ingestion.
