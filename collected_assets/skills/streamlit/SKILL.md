---
name: streamlit
description: Build interactive Python data applications, analytics dashboards, ML/LLM prototypes, and data exploration UIs with Streamlit. Use when creating or optimizing Streamlit apps, caching, session state, multipage navigation, or chat interfaces; use data-visualization for static/Plotly chart selection and data-storytelling for narrative framing.
---

# Streamlit Data Apps

Build responsive, maintainable Python data and ML exploration apps with proper caching, isolated session state, and clean multipage structure.

## Inspect First

Before writing or refactoring a Streamlit app, inspect:

- `pyproject.toml` / `requirements.txt` and installed `streamlit` version (modern APIs like `st.navigation`, `st.fragment`, and `st.cache_data` depend on version)
- Data sources (local CSV/Parquet, DuckDB, PostgreSQL, BigQuery, APIs) and secrets setup (`.streamlit/secrets.toml`, environment variables)
- Existing `.streamlit/config.toml` and multipage layout

## Core Principles & Workflow

1. **Understand the Top-Down Rerun Model:** Every widget interaction reruns the script top to bottom. Keep heavy data loading and model initialization out of uncached top-level code.
2. **Cache Correctly:**
   - Use `@st.cache_data(ttl=...)` for serializable data transforms, API responses, and DataFrame queries.
   - Use `@st.cache_resource` for non-serializable singletons (DB connection pools, ML models, tokenizers).
   - Never mutate cached objects in place—copy before mutating or return fresh frames.
3. **Manage State Explicitly:** Initialize keys in `st.session_state` before reading (`if "key" not in st.session_state:`), bind widgets cleanly via `key=`, and use `st.fragment` for localized interactive sections so a filter change does not rerun unrelated expensive panels.
4. **Design Clear Layouts & Navigation:** Place global filters in `st.sidebar`, group summary metrics in `st.columns` with `st.metric`, keep tables scannable with `st.dataframe(..., width="stretch")` (verify column config for current version), and organize multi-view apps with `st.Page` / `st.navigation`.
5. **Security & Secrets:** Read credentials from `st.secrets` or environment variables; never commit `.streamlit/secrets.toml` or display raw exception tracebacks containing connection strings to end users.

See [caching-state-patterns.md](references/caching-state-patterns.md) for caching, `st.fragment`, `st.form`, and `st.chat_message` reference patterns.

## Verification Checklist

- [ ] App launches cleanly (`streamlit run app.py`) with zero `StreamlitAPIException` or duplicate widget ID errors
- [ ] Expensive I/O wrapped in `@st.cache_data` or `@st.cache_resource` with appropriate TTL
- [ ] Empty/filtered-out data states handled gracefully without crashing charts or `st.metric`
- [ ] No hardcoded secrets or local absolute file paths

## Reference

Adapted for this repository's standards with reference to official Streamlit documentation and `sverzijl/streamlit`.
