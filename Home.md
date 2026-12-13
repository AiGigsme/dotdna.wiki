# DotDNA

A tracking, reviewable, auto-lockdown fence for your own agents.

Every meaningful action emits a dot - a span carrying one constant trace ID. A policy engine decides pass / skip / lock / inhibit / bit-toss / shunt / fake / tap. Wrapped calls enforce the decision physically: a blocked call never runs. Everything lands in a hash-chained ledger you can verify, report on, and replay after a restart.

## Start here

- Quickstart: cargo run -- demo (S1-S10 live scenarios); DOTDNA_TOKEN=<secret> cargo run -- serve; cargo run -- report; cargo test.
- Dashboard at http://127.0.0.1:8787/ and explainers at /containment when serving.
- Full details: https://github.com/AiGigsme/dotdna (README.md, docs/)
Welcome to the dotdna wiki!
