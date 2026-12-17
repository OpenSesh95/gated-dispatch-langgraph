# Security — gated-dispatch-langgraph

🎯 **TL;DR** — The same fail-closed posture as the original system, expressed in framework idiom: routing blocks by name, verification before review, a gate that books nothing until a human decides, and a ledger that stores hashes instead of prompts.

## 🛡️ Trust assumptions

- The operator is trusted; provider output is not assumed well-formed or correctly attributed.
- The ledger is meant to be shareable, so nothing sensitive may be written to it.
- This repo is a mapping study with a representative routing table. The production controls (budget envelopes, masking, approval register, throttling) live in [gated-dispatch](https://github.com/OpenSesh95/gated-dispatch); do not treat this slice as the production boundary.

## 🔒 Controls in this slice

- **Fail-closed gate.** The gate node is a LangGraph interrupt. Only an explicit resume decision books an approval; an unanswered gate leaves the run paused and unbooked. The CLI's `--yes` is an explicit, recorded opt-in, never a default.
- **Routing containment.** Provider/model pairs outside their class stop with a named block. Local-only classes refuse external providers, and highest-sensitivity inputs are confined to local models with no cloud fallback.
- **Verification before review.** Deterministic checks (non-empty, size, anchored required terms) reject bad output before it reaches the gate.
- **Prompt privacy.** Ledger rows store the prompt's SHA-256 and length, never its text. Checkpoints hold resumable state in memory only (in-memory checkpointer); nothing prompt-shaped is persisted by default.
- **Metering from usage fields.** Token counts come from the provider response; cost uses published list rates for the slice's models. Unknown models price at $0 in this slice — one of the gaps the original system closes by refusing unpriced models outright.
- **Secrets handling.** The HTTP transport takes its API key as a constructor argument; the CLI demo needs no key at all. Keep keys in environment variables, never in code or committed files.
- **CI checks.** Tests run on every push and pull request, a security scan runs on pull requests, and `main` requires the test check plus a review.

## ⚠️ Known limits

- In-memory checkpointing means a paused gate does not survive a process restart. That is safe (nothing books) but not durable.
- The ledger is a plain append-only file: an audit trail, not tamper-proofing.
- The four-class routing table is representative. Extending it without the original's budget and masking controls would widen exposure, not just coverage.

## 📬 Reporting

Found a problem? Open an issue on the repository. Please do not include real prompts or API keys in reports.
