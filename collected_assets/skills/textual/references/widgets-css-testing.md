# Textual App, Workers & Pilot Testing Reference

## 1. App Structure + Non-Blocking Worker

```python
from textual import work
from textual.app import App, ComposeResult
from textual.reactive import reactive
from textual.widgets import Footer, Header, Static

class StatusApp(App):
    CSS_PATH = "status.tcss"
    BINDINGS = [("r", "refresh", "Refresh"), ("q", "quit", "Quit")]
    status_text: reactive[str] = reactive("Ready")

    def compose(self) -> ComposeResult:
        yield Header()
        yield Static(id="status")
        yield Footer()

    def watch_status_text(self, value: str) -> None:
        self.query_one("#status", Static).update(value)

    def action_refresh(self) -> None:
        self.status_text = "Loading..."
        self.fetch_status()

    @work(exclusive=True, thread=True)
    def fetch_status(self) -> None:
        result = "OK"  # perform blocking I/O here
        self.call_from_thread(setattr, self, "status_text", result)
```

## 2. Async `Pilot` Test Pattern

```python
import pytest

@pytest.mark.anyio
async def test_refresh_binding():
    app = StatusApp()
    async with app.run_test() as pilot:
        await pilot.press("r")
        await pilot.pause()
        assert app.status_text in ("Loading...", "OK")
```
