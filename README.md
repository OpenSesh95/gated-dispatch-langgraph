# gated-dispatch-langgraph

**The same approval-gated AI dispatch loop as gated-dispatch, rebuilt as a LangGraph state machine — to see exactly what the framework changes and what it leaves alone.**

🎯 **TL;DR** — [gated-dispatch](https://github.com/OpenSesh95/gated-dispatch) is a hand-rolled, standard-library-only pipeline: every model call is routed by class, checked by deterministic verification, stopped at a fail-closed human approval gate, and metered into a cost ledger — including the failures. This repo re-expresses that loop node for node in LangGraph. The mapping is unusually clean, and the places where it is not clean are the interesting part.

## 🧭 What it does, and why

The original was built without a framework on purpose: the control loop was the point. Routing rules enforced at one chokepoint, verification before any human saw output, a gate that could not pass silently, a ledger that kept the failures.

Then the same loop was mapped to LangGraph. Three findings carry the repo:

- 🚪 **The gate is an interrupt.** LangGraph's `interrupt()` plus checkpointing matches the fail-closed rule exactly: the run pauses with the verified completion in state, and nothing is booked until a human resumes it with an explicit decision. An unanswered gate books nothing.
- 🧾 **The ledger is not the checkpoint.** Checkpoints hold resumable state; the JSONL ledger holds the publishable receipt — prompt hashes, never raw prompts, usage from the provider's own response fields. The graph keeps both, for different readers.
- 🗂️ **Routing stays a table, not a prompt.** The router is a deterministic class table with named blocks. LangGraph conditional edges carry the decisions; they do not make them.

## 🏗️ Architecture

`gd_graph.cli` builds the `StateGraph` in `gd_graph/graph.py` and runs one ticket through it. Conditional edges send blocked and failed runs straight to the `ledger` node; the `gate` node pauses on `interrupt()` and books nothing until a human resumes it.

```mermaid
flowchart LR
    CLI["python -m gd_graph.cli<br/>run_once()"] --> S((START))
    S --> I["intake<br/>HumanMessage"]
    I --> R["route<br/>routing.route()"]
    R -->|admitted| D["dispatch<br/>StubProvider / HttpProvider"]
    R -->|blocked| L
    D <-->|"prompt / usage tokens"| P["model endpoint<br/>stub or OpenAI-compatible HTTP"]
    D --> V["verify<br/>verify_completion()"]
    V -->|passed| G{"gate<br/>interrupt()"}
    V -->|failed| L
    H["human<br/>Command(resume=yes/no)"] -.->|resume| G
    G --> L["ledger<br/>ledger.append_row()"]
    L --> E((END))
    L --> J[("ledger.jsonl")]
    G -.->|paused state| C[("MemorySaver<br/>checkpoint")]
```

- Graph, state schema and nodes: `gd_graph/graph.py` (`TicketState`, `build_graph`, `run_once`)
- Routing table: `gd_graph/routing.py` · Provider: `gd_graph/provider.py`
- Verification: `gd_graph/verify.py` · Ledger: `gd_graph/ledger.py` · CLI: `gd_graph/cli.py`

### Plain-text view

```text
START ──► intake ──► route ──► dispatch ──► verify ──► gate ──► ledger ──► END
                       │                      │         ▲
                       │ blocked              │ failed  │ interrupt():
                       └──────────────────────┴─────────┘ pauses until a
                              (straight to ledger)        human resumes
```

Blocked, rejected, and failed runs are ledger rows too — exactly one row per completed run, and no row at all while the gate sits unanswered.

## 🔧 How it is implemented

- **Language/runtime:** Python ≥ 3.11 with `langgraph` and `langchain-core` (the only dependencies, declared in `pyproject.toml`).
- **Graph:** a `StateGraph` over a typed ticket state (`gd_graph/graph.py`), compiled with an in-memory checkpointer so the gate interrupt can pause and resume.
- **Routing:** a representative four-class table (`gd_graph/routing.py`) with the original rules: class-mismatch blocks, local-only classes, highest-sensitivity inputs confined to local models, and an unclassified fallback that is stamped as such.
- **Provider:** an offline stub by default; an OpenAI-compatible HTTP transport (`gd_graph/provider.py`, standard library) for real endpoints.
- **Verification and ledger:** ported from the original — anchored required terms, hash-only prompt records, usage-field metering, one JSONL row per run.
- **Where it runs:** anywhere Python runs. It is a framework-mapping study, not a hosted service; the ledger is a local file.

Deeper reading: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) · [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) · [docs/SECURITY.md](docs/SECURITY.md)

## 🗺️ The mapping

| gated-dispatch (custom) | This repo (LangGraph) |
|---|---|
| Hand-rolled control loop | `StateGraph` — `gd_graph/graph.py` |
| Routing table chokepoint | `route` node + conditional edge |
| Class chains, named blocks | `gd_graph/routing.py` |
| Provider transports (stub / HTTP) | `gd_graph/provider.py`, called by the `dispatch` node |
| Deterministic verification | `verify` node — `gd_graph/verify.py` |
| Approval gate, explicit yes or rejection | `gate` node — `interrupt()` + resume command |
| Cost ledger, one row per run | `ledger` node — `gd_graph/ledger.py` |
| Ticket fields | `TicketState`, the graph's state schema |
| Offline test suite | `tests/test_graph.py` — the chokepoint's decisions as graph behavior |

## 🧪 Worked example (synthetic, offline)

The stub provider returns a fixed completion ("lane live", 19 tokens in, 5 out). This run routes a coding-class request to a local model, requires the term "lane live", and approves at the gate with the explicit `--yes` opt-in:

```bash
pip install -e .
python -m gd_graph.cli --prompt "say lane live" --class qr-coding-burst \
    --provider local --model qwen3:14b --require "lane live" --yes
# prints: approved GD-YYYYMMDD-0001
```

Drop `--yes` and the run pauses at the gate interrupt and books nothing — the fail-closed rule, in framework idiom. The seven offline tests pin the same behaviors: approval books one row, gate rejection is a row, an unanswered gate books nothing, class mismatch and sensitivity confinement block by name, and a verification failure never reaches the gate.

## 🗂️ Folder map

```text
gated-dispatch-langgraph/
├── gd_graph/           the package: graph, routing, provider,
│                       verification, ledger, CLI
├── tests/              offline golden-case suite (stub provider)
├── docs/               architecture, deployment, security
├── .github/workflows/  CI (tests) and a security scan on pull requests
├── pyproject.toml      package metadata; console entry point
└── CHANGELOG.md        release history
```

## ▶️ Run and test

```bash
pip install -e .
python -m unittest discover -s tests -v
python -m gd_graph.cli --prompt "say lane live" --class qr-coding-burst \
    --provider local --model qwen3:14b --require "lane live" --yes
```

## 🚧 What this slice leaves out

The original routing table is larger; this repo ships a representative four-class table with the same rules. Budget envelopes, provider failover chains, and personal-data masking stay in the original system. This is the framework mapping, kept deliberately small enough to audit in one sitting.

## 📜 Version history (summary)

- **v0.1.0** (2026-11-17) — initial slice: the full loop as a LangGraph state graph, four-class routing table, ported verification and ledger, seven offline tests.

Full detail in [CHANGELOG.md](CHANGELOG.md).

## 📄 License

MIT — see [LICENSE](LICENSE).
