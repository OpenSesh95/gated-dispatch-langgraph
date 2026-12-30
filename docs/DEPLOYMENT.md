# Deployment — gated-dispatch-langgraph

🎯 **TL;DR** — Nothing to host. This is a local Python package and command-line demo: install it, run the offline example or the tests, and read the ledger file it writes.

## 📦 Install

Requires Python ≥ 3.11. Dependencies (`langgraph`, `langchain-core`) are declared in `pyproject.toml`.

```bash
git clone https://github.com/OpenSesh95/gated-dispatch-langgraph.git
cd gated-dispatch-langgraph
pip install -e .
```

That provides the `gated-dispatch-graph` command; `python -m gd_graph.cli` works equivalently.

## ▶️ Run

```bash
# offline demo: stub provider, explicit gate opt-in
python -m gd_graph.cli --prompt "say lane live" --class qr-coding-burst \
    --provider local --model qwen3:14b --require "lane live" --yes

# without --yes the run pauses at the approval gate and books nothing
python -m gd_graph.cli --prompt "say lane live" --class qr-coding-burst \
    --provider local --model qwen3:14b --require "lane live"
```

Each completed run prints its status and ticket id and appends one row to `ledger.jsonl` (override with `--ledger`). Blocked and rejected runs are rows too.

## 🧪 Verify an install

```bash
python -m unittest discover -s tests -v
```

Seven offline tests, stub provider, no API key and no network. CI runs the same suite on every push and pull request; `main` is protected and requires the test check plus a review.

## 🔌 Going live

The CLI runs the stub provider. To dispatch for real, build the graph in code with the HTTP transport from `gd_graph/provider.py` (any OpenAI-compatible endpoint; base URL and API key are constructor arguments, so keep keys in your environment, never in code):

```python
from gd_graph.graph import build_graph, run_once
from gd_graph.provider import HttpProvider

graph = build_graph(provider=HttpProvider(base_url, api_key))
out = run_once(graph, prompt="...", routing_class="qr-coding-burst",
               provider="local", model="qwen3:14b",
               required_terms=["lane live"], approve=None)  # pause at gate
```

## 🐳 Docker

The image installs the package and runs it as an unprivileged user, with `gated-dispatch-graph` as the entry point.

```bash
docker build -t gated-dispatch-langgraph .
docker run --rm gated-dispatch-langgraph --help
```

Pass arguments after the image name exactly as you would to `gated-dispatch-graph`. `docker-compose.yml` builds the same image and reads `.env`.
