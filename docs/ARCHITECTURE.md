# Architecture — gated-dispatch-langgraph

🎯 **TL;DR** — One LangGraph state machine carries a dispatch from intake to ledger. Routing and verification decisions are deterministic code; the framework provides state, conditional edges, checkpointing, and the human-approval interrupt.

## 🔁 The graph

```text
START ──► intake ──► route ──► dispatch ──► verify ──► gate ──► ledger ──► END
                       │                      │
                       │ blocked              │ checks failed
                       └──────────┬───────────┘
                                  ▼
                               ledger ──► END
```

- **intake** — records the prompt as a message and opens the ticket state.
- **route** — asks the routing table whether this provider/model may run under this class and sensitivity. Blocked requests skip straight to the ledger with a named reason.
- **dispatch** — calls the provider (offline stub by default, OpenAI-compatible HTTP when wired) and records the completion plus the provider's own token-usage figures.
- **verify** — deterministic checks: non-empty, size bounds, anchored required terms. Failure skips the gate and goes to the ledger as `rejected-verification`.
- **gate** — a LangGraph `interrupt()`. The graph pauses with the verified completion in state and resumes only on an explicit human decision. No decision, no booking.
- **ledger** — appends exactly one JSONL row: ticket id, prompt hash (never the prompt), model requested vs served, tokens, cost at published list rates, status, checks, and the routing stamp.

## 🧩 State

`TicketState` is the whole ticket in one typed dict: the request (prompt, class, sensitivity, provider, model, required terms), the routing outcome, the dispatch outcome, verification results, and the final status and ticket id. The checkpointer holds this state across the gate pause; the ledger row is the durable receipt written at the end. The two records serve different readers and neither replaces the other.

## 🗂️ Routing rules

The table (`gd_graph/routing.py`) is a representative slice of the original system's, with the same rules:

- A provider/model outside the class's admitted chain stops as a named class-mismatch block.
- Local-only classes refuse external providers by name.
- Inputs at the highest sensitivity level are confined to local models, with no fallback to cloud.
- An unknown class falls back to the default class and is stamped unclassified, so the fallback is visible in the record.
- Local models are admitted on every class.

## 🔗 Relationship to gated-dispatch

This repo is a mapping study of [gated-dispatch](https://github.com/OpenSesh95/gated-dispatch), not a replacement. Verification and ledger behavior are ported; budget envelopes, failover chains, throttling, and masking remain in the original. Where the two disagree, the original is the system of record.
