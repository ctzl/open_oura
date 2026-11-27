# Architecture

The Rust client is split by concern into three layers - **fetch → interpret →
apply** - across a small workspace of focused crates. The rule of thumb: each
crate owns one job and depends only "downward".

```
                ┌───────────────────────────────────────────────┐
   FETCH        │ oura-link   BLE transport, connect+auth, sync   │
                │             drain, live HR/ACM, features, RData │
                └───────────────┬───────────────────────────────┘
                                │ raw frames / events
                ┌───────────────▼───────────────────────────────┐
   INTERPRET    │ oura-protocol  framing · commands · auth crypto │  (low level)
   (decode)     │                device parsers · event decoders  │
                │                bytes → typed samples            │
                └───────────────┬───────────────────────────────┘
                                │ typed samples
                ┌───────────────▼───────────────────────────────┐
   INTERPRET    │ oura-analysis  ecore-ported algorithms:         │  (high level)
   (compute)    │                HRV, SpO2, baselines, sleep      │
                │                summary, sleep/readiness/activity │
                │                scores, metabolic (bmr/vo2max)    │
                └───────────────┬───────────────────────────────┘
                                │ daily metrics (JSON) - consumed
                                │ by the open_health app layer
                ┌───────────────▼───────────────────────────────┐
   APPLY        │ oura-store   SQLite: raw events (lossless),     │
                │              readings, ring registry, cursor    │
                └────────────────────────────────────────────────┘

   oura-cli  orchestrates protocol/debug flows: fetch → store(raw) → decode
             (it links protocol+link+store only; it does not link oura-analysis)
```

## Crates and what goes where

| Crate | Layer | Owns | Depends on | I/O? |
| --- | --- | --- | --- | --- |
| `oura-protocol` | interpret (decode) | packet framing, request builders, app-auth AES, `device` parsers, `events` decoders + typed sample/event structs | - | none (pure) |
| `oura-link` | fetch | `Transport` trait, `btleplug` `BleTransport`, `OuraClient` (firmware/battery/auth/sync/live/features/rdata) | oura-protocol | BLE, async (the btleplug backend sits behind the default `ble` feature; the `Transport` trait is the seam a non-btleplug backend plugs into) |
| `oura-analysis` | interpret (compute) | ecore-derived metric algorithms (`ported::{hrv, spo2, baseline, sleep, sleep_debt, temperature, metabolic}`), daily-metric structs | oura-protocol | none (pure compute) |
| `oura-store` | apply | SQLite schema + read/write (`events`, `readings`, `device`, `sync_state`, `rings`), sync cursor, ring registry, `redecode` | oura-protocol | SQLite |
| `oura-cli` | wiring | protocol/debug command dispatch | oura-protocol, oura-link, oura-store | BLE, SQLite |

`oura-analysis` has no consumer inside this workspace: the crates that call it
(`oura-core`, `oura-summary`, `oura-ffi`) live in
[`open_health`](https://github.com/Th0rgal/open_health) and link it from git or a
sibling path. Keep it free of BLE/SQLite so that stays true.

**Where to add things**
- A new **wire decoder** (new event body) → `oura-protocol::events::decode_body`
  (+ a test with captured bytes). Never needs a re-sync; run `oura redecode`.
- A new **BLE command / capability** → `oura-protocol::protocol` (request builder)
  + a method on `OuraClient` in `oura-link`.
- A new **metric/algorithm** (score, sleep, baseline…) → a module in
  `oura-analysis`, with a doc under `docs/algorithms/` (see below).
- A new **persisted table / query** → `oura-store::storage`.
- A new **protocol/debug command** → `oura-cli`.
- Product UI, dashboard APIs, DNA/blood, and iOS app work live in
  [`open_health`](https://github.com/Th0rgal/open_health).

## Errors

Each layer carries its own error type (no shared god-enum): `oura-link::Error`
(BLE/auth/protocol), `oura-store::Error` (SQLite). `oura-protocol` decoders are
infallible (return `Option`). `oura-cli` collapses everything to `anyhow`.

## Data flow (a sync)

1. `oura-link` connects, authenticates, and drains history events (raw frames).
2. `oura-protocol` decodes each event body into typed samples (or leaves it raw).
3. `oura-store` commits each batch's raw events **and** its advanced cursor in one
   transaction (`commit_batch`; the bookmark is `cursor`/`set_cursor`), so an
   interrupted sync resumes instead of restarting. `oura-cli` stops here.
4. The metric tier runs in the consumers: `oura-core`/`oura-summary`/`oura-ffi` in
   open_health read the stored events and call `oura-analysis` for the ecore-ported
   metrics (HRV, scores, …); open_health's Rust model runners wrap the PyTorch models
   there, and this repo's `tools/run_*.py` do the same offline.
5. Those derived summaries are cached next to the database as JSON sidecars
   (`summary_cache.<serial>.json`, written by the open_health dashboard), **not**
   written into `oura-store` - it carries no metrics table. Re-running step 4 is
   cheap and deterministic, so the cache is disposable.

## Maintaining algorithm docs

Every ported algorithm in `oura-analysis` is documented one-file-per-metric under
`docs/algorithms/`, each recording: **source** (ecore function `@ addr` or model
file + version), **inputs**, the **formula/constants**, the **Rust impl location**,
and a **status/confidence + validation** note. The module's doc-comment links to
its markdown. `docs/algorithms/README.md` holds the index + status table. Update
the status when an algorithm moves from best-effort → validated (e.g. against the
trends CSV or captured data).
