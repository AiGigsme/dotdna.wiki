# Architecture

## Controls

| Control | Meaning |
|---|---|
| pass | log, allow (always-on baseline) |
| skip | refuse the action |
| lock | freeze one actor until released |
| inhibit | disable a whole capability (e.g. all `network`) |
| bit_toss | drop with probability `p` (deterministic, auditable roll) |
| shunt | redirect to an alternate target |
| plausibility | return a canned fake result; real call never runs |
| tap_dump | mirror the full payload (secrets redacted) to a forensic store |

Every rule scopes by actor / event / cap / cpu / fields. Rules can be **armed-but-inert** first — globally off, but evaluated, so you watch `pass(armed)` in the stream before committing to blocking. Budgets are reserve-then-settle per actor; the loop guard counts *attempts*, including failures, so retry storms can't hide.

## Auth and configuration

- Shared secret: `DOTDNA_TOKEN`, header only, never in a URL. Per-actor: `DOTDNA_ACTOR_TOKENS` (`actor:token,...`), optionally required for all actors (`DOTDNA_REQUIRE_ACTOR_TOKENS=1`) or HMAC-signed per dot (`DOTDNA_REQUIRE_SIGNED=1`).
- Bind: `DOTDNA_HOST` / `DOTDNA_PORT` (default `127.0.0.1:8787`). A non-loopback bind without a token is refused outright (fail-closed).
- Config file: copy `dotdna.example.json` to `dotdna.json` next to `serve` (or set `DOTDNA_CONFIG`) for per-actor budgets, loop guard, global gates, and extra rules. Applied at startup; ledger-recorded operator actions win on replay.
- Ledger: `DOTDNA_STORE` (default `dots.jsonl`, hash-chained, `0600`).

## Honest limits

- A dot only governs paths routed through it. In-process `guard()` is enforcement; a fire-and-forget `report()` client is observation unless the host honors the decision.
- The hash chain makes tampering *evident*, not impossible.
- No eBPF/kernel sensor and no ClickHouse scale path yet — both are designed-for swaps behind the `Store` trait, not built claims.
- The live dashboard is a stdlib HTTP server: demo-grade, meant to sit behind your platform's TLS/access control when exposed.

Full review, bypass taxonomy, and roadmap: `docs/BLUEPRINT.md` in the repo. Threat model: `SECURITY.md`.

![DotDNA containment map](https://raw.githubusercontent.com/AiGigsme/dotdna/main/assets/containment.jpg)

Back to [[Home]].
