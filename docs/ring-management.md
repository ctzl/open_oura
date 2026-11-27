# Ring management — multi-device support (spec)

Status: written 2026-11-07 as a spec; **implemented** and re-checked against the
code on 2026-11-26. The design below is what shipped, with the places where the
implementation differs marked inline as *shipped:*.
Repos touched: `open_oura` (store + CLI) and `open_health` (summary + dashboard,
https://github.com/Th0rgal/open_health).

## Why

The offline stack currently assumes exactly one ring per `oura.db`. The plan is to
run the (unbanned, better-battery) second ring alongside the banned one, and to be
able to browse either ring's history from the same dashboard.

## Known device identities (from tools/captures/android, verified 2026-11-07)

| role | serial | public MAC | fw | notes |
|---|---|---|---|---|
| banned ring | `40160B2500000002` | `AA:BB:CC:00:00:01` | 2.12.3 | already in `oura.db` (973k events) |
| second ring | `40160B2500000001` | `AA:BB:CC:00:00:02` | 2.12.13 | `enforcement_status: unlocked`; not yet synced |

*Update 2026-11-26:* both rings are registered and synced into the shared
`oura.db` (`oura rings` lists them with per-serial event counts); the event
counts and "not yet synced" above are the 2026-11-07 snapshot.

Source: `app-live.log` / `appdata-files/app.log` (`Set RingConfiguration` lines),
`client_config.json`, `shared_prefs/sweetblue_qurhzpoc.xml` (BLE names
`Oura <serial>`), `live-assa-store.realm`. The btsnoop log contains the daily
ring's public address as an advertiser. Both rings share `hardware_type: Oreo,
design: OreoOriginal, size 11, Silver` — serial is the only discriminator.

## Requirements (from user)

1. Manage at least 2 rings.
2. Frontend shows data for the **currently selected ring only** — filter DB data
   by the device's unique id (serial).
3. Each ring can be given a **custom name** to tell them apart.

## Design

### 1. Identity = serial (already the de-facto key)

`events.serial`, `readings.serial`, `device.serial`, `sync_state.serial` all exist
and are indexed (`idx_events_serial_tag`). No schema change to event storage.
The gap is that nothing *enumerates* devices and nothing downstream *filters* by
them.

### 2. Registry table (open_oura / oura-store)

```sql
CREATE TABLE IF NOT EXISTS rings (
  serial        TEXT PRIMARY KEY,     -- 16 hex chars, from device/info
  name          TEXT NOT NULL,        -- user-set label
  added_unix    INTEGER NOT NULL,
  last_seen_unix INTEGER,             -- updated on every successful auth/sync
  note          TEXT                  -- optional free text (e.g. "banned")
);
```

- Auto-upsert a row whenever a `device` row is written (pair/sync/info), with
  default name `Ring <last4 of serial>` so nothing is ever anonymous.
- Bump `store_meta.ring_registry_version = 1`; `decoder_version` untouched.
- *Shipped:* the table additionally carries `auth_key_hex`/`key_source`, a
  convenience mirror of `oura-<serial>.key` (the key file stays authoritative).
  `open_health` keeps a vendored copy of this crate (`vendor/oura-store`), so a
  schema change here has to be mirrored there.

### 3. CLI (open_oura / oura-cli)

- `oura rings` — list registry + per-serial event counts and last sync.
- `oura ring-name <serial> <name>` — set the label (also `--note`).
- Pairing a second ring needs no new code: key files already default to
  `oura-<serial>.key`; both rings live in the same `oura.db` (or separate DBs —
  the registry makes the shared-DB path the supported one).
- Never run two `oura.exe` processes concurrently (unchanged constraint).
- *Shipped:* both commands exist; `<serial>` also resolves by unique prefix so a
  full 16-char serial isn't required. This CLI still selects a ring to talk to by
  `--name`/`--address` only — pinning by serial is done on the caller side
  (§6, *Shipped:*).

### 4. Summary filtering (open_health / oura-summary + oura-core)

- `build_summary(db, tz, serial: Option<&str>)`; `None` = single-device DB
  (auto-detect: if the registry has exactly one serial, use it; if more, require
  the parameter).
- Every event/reading query gains `AND serial = ?` when a serial is given —
  including `clock_rows`/`RingClock::from_events` (each ring has its own clock
  anchors; mixing them is the correctness bug this whole feature prevents),
  night detection, `events_json` (raw browser), `api/live-hr`, and
  `research_export`.
- Summary JSON gains `"serial"` + `"ring_name"` fields (the device row already
  leaks `serial` today — formalize it).

- *Shipped:* implemented. `resolve_summary_serial` implements the auto-detect
  exactly as specced (single registered serial → use it; more than one → require
  the parameter; unknown serial → error rather than an empty payload).
- *Shipped:* the dashboard's summary cache is one file per serial
  (`summary_cache.<serial>.json`) instead of a serial-keyed entry inside one
  cache, which achieves the same isolation.

### 5. Model cache keying (open_health / tools)

`nssa_cache.json` and the CVA cache are keyed by night window only. Two rings can
produce the same window (overlap days, or a future backfill), so the cache key
must become `serial|window`. *Shipped:* the model-cache fingerprint hashes `[cache version, serial, demo,
inputs]` (`fingerprint_text`), so a night window can never be reused across
rings, and the CVA per-user profile is a serial-keyed map in `profile.json`.
Bump the cache format version; old entries migrate
under the single existing serial.

### 6. Dashboard (open_health / dashboard/web)

- Header: a small device switcher (dropdown) listing
  `<name> · <serial last4> · last sync <when>`, default = most recently synced.
- Selection persists in `localStorage` and is sent as `?serial=` on every
  `/api/*` call; the server validates it against the registry (unknown serial →
  400, not silent empty).
- Rename inline from the switcher (PUT `/api/rings/<serial>` → writes `rings`
  table). Keep the CLI as the fallback.
- With exactly one registered ring the switcher renders as a static label
  (name + rename affordance), not a dropdown.
- Summary cache key in `dashboard.rs` must include the serial.

*Shipped (checked 2026-11-26), with these deltas from the spec:*

- The switcher and rename are live. The selection persists in an `oura_ring`
  **cookie** (path=/, 1-year, SameSite=Lax) rather than `localStorage` — that is
  client-side state only; the server never reads cookies, it takes `?serial=` on
  the data calls (`/api/summary`, `/api/hourly-hr`). Registry validation is as
  specced: `resolve_summary_serial` rejects a serial that isn't registered
  ("unknown ring serial … — not in the registry") instead of returning an empty
  summary, and a multi-ring DB with no serial is an explicit error.
- Rename is `POST /api/rings {serial, name, note}`, not
  `PUT /api/rings/<serial>`: absent `note` leaves it alone, an empty string
  clears it (SQL `NULLIF`), an unregistered serial returns `{ok: false}`. There
  is no uniqueness guard on names — two rings can share a label.
- With one registered ring the button stays hidden and the client sends no serial
  at all (the server auto-detects). The dialog lists name + full serial + known
  MAC + event count + last sync, with inline rename and note saved together.
- Default selection is not "most recently synced": with no cookie (or one naming
  a ring that no longer exists) the client picks the first ring **sorted by
  name** and writes that choice to the cookie.
- Extra surface the spec didn't ask for: a `/ring` diagnostics page backed by
  `GET /api/ring-diagnostics` (registry rows joined with `ring_macs`,
  `rings.auth_key_hex`, device info and recent sync anchors).
- BLE targeting does **not** use `--expect-serial` in this repo: our CLI selects a
  ring by `--name`/`--address` only. `open_health` carries its own CLI build with
  a global `--expect-serial`, which scans every Oura advertiser, connects
  strongest-first and confirms the serial over GATT (readable pre-auth) — the
  only reliable way to aim at one ring when several advertise at once.

### 7. Migration / compat

- Existing DBs: first open auto-registers every serial found in `device`/
  `events`; the banned ring gets its default name and the user renames it.
- *Shipped:* the migration runs on store open (`ensure_ring_registry`) and adopts
  every serial found in `device`/`events`, auto-naming them `Ring <last4>`; both
  paths are covered by unit tests in `oura-store`
  (`ring_registry_auto_names_and_preserves_renames`,
  `ring_registry_adopts_existing_serials_on_open`).
- Old dashers/CLIs that ignore the registry keep working (they just don't
  filter — acceptable until the switcher lands).

## Non-goals (explicitly out)

- No merging/averaging of two rings' data into one night. One ring per view.
- No simultaneous BLE sessions (one `oura.exe` at a time stays true).
- No cross-ring diff/comparison view yet — the switcher is the prerequisite.

## Test plan

- Unit: registry upsert + default naming; `build_summary` with serial filter
  returns byte-identical output to today's single-ring result for the banned
  ring (regression guard).
- Fixture: import a small slice of the second ring (it has no local data yet —
  first sync will create it) or synthesize a second serial in a test DB. *Now
  moot:* the second ring is synced for real, so the two-serial fixture is just
  the live DB.
- Manual: switch rings in the UI, confirm every panel (hypnogram, HR, battery,
  raw browser, live-hr) follows the selection and the model cache doesn't
  cross-contaminate.

## Sequencing

1. `rings` table + auto-register + `oura rings` / `oura ring-name` (open_oura).
2. `serial` param through `build_summary` + all queries + cache keys (open_health).
3. `/api/rings` + switcher + rename UI (open_health dashboard).
4. Sync the second ring once, verify its panels end to end.

*Status 2026-11-26:* all four landed, in this order, plus the `/ring`
diagnostics page. Step 1's unit tests are the `oura-store` registry tests named
above; the event/reading/clock/research queries all take the serial filter. Step
4's data side is in place (both rings are synced with their own rows per serial)
— the per-panel check stays a manual habit, there is no UI test for it.
