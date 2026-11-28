# Streamlit Caching, State & Fragment Reference

## 1. Caching Data vs. Resources

```python
import pandas as pd
import streamlit as st

@st.cache_data(ttl=600)
def load_dataset(path: str) -> pd.DataFrame:
    return pd.read_parquet(path)

@st.cache_resource
def get_db_engine(dsn: str):
    from sqlalchemy import create_engine
    return create_engine(dsn, pool_pre_ping=True)
```

## 2. Batching Inputs With `st.form` & Partial Reruns With `st.fragment`

- Wrap multi-input filter or parameter forms in `with st.form("query_form"):` + `st.form_submit_button("Run")` so changing one slider does not trigger intermediate queries.
- Decorate self-contained chart/table exploration sections with `@st.fragment` so inner widget interactions rerun only that fragment.

## 3. Session State Initialization & Chat Pattern

```python
if "messages" not in st.session_state:
    st.session_state.messages = []

for msg in st.session_state.messages:
    with st.chat_message(msg["role"]):
        st.markdown(msg["content"])

if prompt := st.chat_input("Ask about the dataset..."):
    st.session_state.messages.append({"role": "user", "content": prompt})
    with st.chat_message("assistant"):
        reply = generate_answer(prompt)
        st.markdown(reply)
    st.session_state.messages.append({"role": "assistant", "content": reply})
```
