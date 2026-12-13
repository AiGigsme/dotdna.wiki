# How DotDNA works

- **Dots:** every meaningful action emits a dot, a span carrying one constant trace ID.
- **Policy:** a policy engine decides **pass / skip / lock / inhibit / bit-toss / shunt / fake / tap**.
- **Enforcement:** wrapped calls enforce the decision physically — a blocked call never runs.
- **Ledger:** everything lands in a hash-chained ledger you can verify, report on, and replay after a restart.

## How a program opts in (its code stays its own)

DotDNA is standalone. Other programs are untouched; they join by sending dots from their own launcher/code:

- **Python / any language:** drop in `clients/report_dot.py`, set `DOTDNA_URL`, `DOTDNA_TOKEN` (and optionally actor-token/HMAC-signed dots), call `report(...)`. See the README.
- **Rust:** wrap the call with the fence (see README) — blocked means the closure never runs.
- **External supervision:** `dotdna watch their-log.jsonl --budget 5 ...` (see README).

Engineering detail lives in the repo: `docs/BLUEPRINT.md`, `SECURITY.md`, and the containment map served at `/containment` while serving.

Back to [[Home]].
