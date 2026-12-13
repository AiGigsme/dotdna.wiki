# DotDNA

**A tracking, reviewable, auto-lockdown fence for your own agents.**

Every meaningful action emits a *dot* — a span carrying one constant trace ID. A policy engine decides pass / skip / lock / inhibit / bit-toss / shunt / fake / tap. Wrapped calls enforce the decision physically: a blocked call never runs. Everything lands in a hash-chained ledger you can verify, report on, and replay after a restart.

DotDNA controls only what routes through it on machines you operate — your agents, your model calls, your spend.

## Start here

- [[Getting-Started]] — demo, serve, report, tests
- [[How-DotDNA-Works]] — dots, policy decisions, the ledger, how programs opt in

Source and canonical description: https://github.com/AiGigsme/dotdna (README.md, `docs/BLUEPRINT.md`)

## Screenshots

![DotDNA dashboard](https://raw.githubusercontent.com/AiGigsme/dotdna/main/assets/dashboard.jpg)
