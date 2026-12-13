# Getting started

Requires Rust ≥ 1.88 (see `rust-version` in `Cargo.toml`). First build downloads three crates (`serde`, `serde_json`, `sha2`); after that everything runs offline — the dashboard and containment map are served from the binary itself, with no CDN or font dependencies.

```sh
cargo run -- demo                  # S1–S10 live scenarios; exits non-zero on any failure
DOTDNA_TOKEN=<long-secret> cargo run -- serve
# dashboard  http://127.0.0.1:8787/
# explainers http://127.0.0.1:8787/containment
cargo run -- report [dots.jsonl]   # ledger report: verify, counts, replayed locks/spend
cargo test
```

Back to [[Home]].
