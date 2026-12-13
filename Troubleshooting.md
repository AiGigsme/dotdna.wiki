# Troubleshooting

## `401 {"error": "token required"}`

The endpoint needs the shared secret. Send `DOTDNA_TOKEN` as a header (never in a URL) — the token is header-only by design. For `serve`, set a long random `DOTDNA_TOKEN` in the environment.

## `403` — actor token or signature problems

- `actor token required for this actor` — that actor has a per-actor token configured (`DOTDNA_ACTOR_TOKENS`); present it (header `X-DotDNA-Actor-Token` via the client config).
- `unknown actor (actor tokens required)` — `DOTDNA_REQUIRE_ACTOR_TOKENS=1` is on and the actor is not configured. Add it to `DOTDNA_ACTOR_TOKENS` or name a configured actor.
- `valid X-DotDNA-Signature required` — `DOTDNA_REQUIRE_SIGNED=1` is on (or a signature was presented) and the HMAC-SHA256 signature over the raw body, keyed by the actor's token, is missing/wrong.

## Server refuses to start: "refusing to bind ... without DOTDNA_TOKEN"

Fail-closed by design: binding beyond loopback requires a token. Either bind `127.0.0.1` (default) or set `DOTDNA_TOKEN` for a non-loopback bind.

## A blocked action still happened / nothing was blocked

A dot only governs paths routed through it. `report()` from a fire-and-forget client is observation unless the host honors the decision; use the in-process `fence.guard(...)` wrapper in Rust (or the supervising `dotdna watch` path) for enforcement. Also check the rule is not merely armed-but-inert (`pass(armed)` in the stream means evaluated but globally off).

## Verify the install itself

```sh
cargo run -- demo     # S1-S10 live scenarios; exits non-zero on any failure
dotdna status         # server health + store + heartbeat age
dotdna alert-test     # prove alert wiring end-to-end (real blocked dot)
```

Back to [[Home]].
