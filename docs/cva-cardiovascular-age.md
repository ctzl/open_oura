# Cardiovascular age from raw PPG (`cva_ppg` → `cva_raw_ppg_data` → CVA model)

> **Models are not included in this repo.** The decrypted `cva_1_3_0.pt` (and every
> other `.pt`) is Oura's proprietary IP; it is **not committed** (gitignored under
> `notes/models/`). Decrypt them from `split_oura_models.apk` with the model key
> (see [`docs/model-assets.md`](model-assets.md) and `docs/algorithms/sleepnet.md`
> → "Resolved"). Run this against your own locally-decrypted copy.

When the **`cva_ppg`** feature (`CAP_CVA_PPG_SAMPLER`, id `0x0d`) is enabled, the
ring records short raw-PPG bursts overnight and emits them as **`cva_raw_ppg_data`**
events (BLE tag **`0x81`**). This is the raw photoplethysmography waveform the
cardiovascular-age (CVA) model needs — the one signal the PPG-gated models used to
be blocked on. With it captured, we can run Oura's own CVA model offline.

## Decoding tag `0x81`

Each event body is a stateful delta stream. Byte `0x80` marks the next three bytes
as a signed 24-bit **absolute** ADC sample; every other byte is a signed int8 delta
from the previous sample. The Rust decoder (`oura-protocol`,
`decode_cva_raw_ppg`) now understands these absolute markers and emits
`{"ppg_samples": [...], "n": N, "absolute_markers": M}` per event.

A full measurement spans a *burst* of consecutive events **<2 s apart** (~1500
samples ≈ 30 s at **50 Hz** — measured ~50.0–50.3 Hz directly from
`ring_timestamp` deltas across Ring 4 bursts; the model's own validator
hard-requires `sampling_rates == 50`). For exact waveform
continuity, concatenate the burst while carrying the last absolute value across
adjacent `0x81` records; the generic event-body decoder is intentionally
stateless and restarts from zero for records that do not contain an absolute
marker.

Validation that the decode is correct: the reconstructed waveform is pulsatile and
its **pulse rate was cross-checked against the independent IBI-derived heart rate
computed over the same window** — the two agree.

## The model (`cva_1_*`, the raw-PPG v1 pipeline)

The runner picks the **newest decrypted `cva_1_*.pt`** in `notes/models/`
(`find_model()` in `tools/run_cva_model.py`). The newer `cva_2_1_5.pt` in the same
asset set is a **`cva-from-emb` variant**: it takes **128-dim embeddings** from an
upstream embedding model we don't have — feeding it raw PPG fails its validator
(error 112) — so nothing here calls it.

```
forward(ppg_segments [n, 1500] f32, sampling_rates [n, 1] f32,
        timestamps [n, 1] f32, demographics [1, 4] f32)
  -> (daily_cva, quality, variance, daily_pwv, ppg_segment_metrics[n, 11])
```

- **`ppg_segments`**: groups of **exactly 1500** raw samples (the app drops any
  group that isn't 1500). No filtering/normalization in the app — preprocessing is
  inside the `.pt`. Feed raw reconstructed samples.
- **`sampling_rates`**: one rate per segment; must be **50** (the validator rejects
  anything else) — which is the rate the ring streams this feature at.
- **`timestamps`**: shape-validated only — verified that deciseconds/seconds/ms all
  produce identical output.
- **`demographics` = `[sex, height_m, age_years, ring_size]`** — four values, where
  **sex = −1 female / +1 male / 0 other**. The runner accepts a `--weight` flag for
  CLI parity with the other model runners, but the v1 model never consumes weight.
  These come from `profile.json`, not from the ring. The ring's `user_information`
  event (tag `0x5c`) *does* carry an anthropometric profile — four bytes read as
  age / weight kg / sex / height cm (`decode_user_information`, `oura-protocol`),
  emitted with `_status: "inferred"` because those field meanings were inferred
  rather than recovered from a native parser — but the captured sample read as
  firmware defaults, so the runner keeps sourcing demographics from `profile.json`.

### Outputs
- **`daily_cva`** = **vascular age (years)**. It is *anchored to the input age* and
  adjusted by PPG morphology, so it lands within roughly a year of the
  chronological age on our data. Any younger figure attributed to the `cva_2_*`
  asset is not reproducible here — that path cannot run on our inputs.
  **Pass real demographics for a meaningful absolute number.**
- **`daily_pwv`** = **pulse-wave velocity (m/s)**, PPG-only (lower = less arterial
  stiffness).
- **`quality`** = integer signal-quality score and **`variance`** = model variance;
  there is no `raw_quality` output. `ppg_segment_metrics` = 11
  per-segment features.
- `tools/run_cva_model.py --json` emits the machine-readable object
  (`segments`, `measurements`, `vascular_age`, `chronological_age`, `pwv_ms`,
  `quality`, `variance`) that the sibling repo's Rust runner mirrors.

## Running it

```
python tools/run_cva_model.py [DB] --sex M --age 30 --height 1.78 --ring 10
```

Those flags are the runner's built-in defaults — substitute your own. Without them it
reads `profile.json` next to the DB (editable, gitignored), and the CLI values win.
The ring is **not** a demographics source (see the `user_information` note above).
On one night of Ring 4 data the run produced a full set of valid 1500-sample segments
and a vascular age within about a year of chronological; the per-night counts and
values are personal, so this doc keeps them qualitative.

The sibling [`open_health`](https://github.com/Th0rgal/open_health) repo runs the same
`forward()` natively (`oura-models cva … --json` in `crates/oura-models/src/cva.rs`,
and in-process in a `--features torch` dashboard build) — that recipe is **not
runnable here**: this repo has no model crate and no torch feature, so the Python
runner above is the oracle.

## Caveats
- Absolute `daily_cva` is only meaningful with the user's real demographics.
- We segment by a 2 s event-gap heuristic; the app groups by the protobuf
  `measurementStartTimestamp` (decoded by the native lib we don't run), so a borderline
  burst could be split differently. The model still produces a stable value.
- The 50 Hz rate is confirmed by the model's own validator and by measured
  `ring_timestamp` deltas, but the exact *training* rate isn't confirmed from the
  Java; segments are fed as raw samples (the model bakes in its canonical rate).
  See `tools/run_cva_model.py`.
