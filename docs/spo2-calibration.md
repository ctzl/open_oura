# SpO2: turning the ring's R-ratio into a percentage

> This path uses **no model file** — just the small calibration constants below
> (read from the decompiled app). Unlike the activity/sleep/CVA runners, it needs
> none of Oura's proprietary `.pt` models (which are never committed — see
> [`docs/model-assets.md`](model-assets.md)).

The ring's **`spo2_r_pi_event`** (tag `0x8b`) carries, per sample, an `r`
(ratio-of-ratios) and a perfusion index (`pi`) — **not** an SpO2 percentage. Two
paths convert it:

1. **Production nightly feature** — uses `API_SPO2_EVENT` (0x6f) /
   `API_SPO2_SMOOTHED_EVENT` (0x70), which are **percentages already computed in
   the ring firmware**. We don't capture those, and that R→% math lives in firmware.
2. **"SpO2 Simple" path** — converts the `r` of `spo2_r_pi_event` in-app with a
   per-hardware quadratic. **This is the one we can reproduce** from our data.

## The formula

```
SpO2(%) = a·r² + b·r + c          clamped to [85, 100]
```

The polynomial runs inside `libecore` (`EcoreWrapper.nativeCalculateSpO2Simple`),
but the **coefficients are in the app** (`com/ouraring/oura/workitem/data/items/d.java`),
selected by ring hardware type:

| hardware | a | b | c |
| --- | --- | --- | --- |
| gen4 / oreo | −13.4 | −5.1 | 105.2 |
| cooper | −12.1 | −6.9 | 106.3 |

`pi` (perfusion index) is passed to the native algo as a quality input; there is no
in-app PI threshold. The daily value is clamped to integer **85–100**.

**Ring 5 caveat:** its exact hardware→coefficient mapping isn't pinned down in the
decompiled app (the capture in `docs/android-app-reversing.md` is manifest 7.15.0,
which predates Ring 5 in that table); the two sets differ by <1% on
our data, so the result is robust either way. Default is gen4/oreo.

## The quadratic, ported in Rust

The polynomial itself is ported in this repo — `crates/oura-analysis/src/ported/spo2.rs`,
`spo2_simple(r, a, b, c)` = `a + b·r + c·r²` under ecore's own clamp `[0, 120]`
(`spo2_simple_calculate @ 0x22ad50`; tracked in `docs/algorithms/README.md`). That
signature is **constant-first**, so the gen4/oreo row above is called as:

```rust
spo2_simple(r, 105.2, -5.1, -13.4).clamp(85.0, 100.0)
```

The `85–100` clamp is the app's, applied by the caller — the ported function keeps
ecore's wider `[0, 120]`. Nothing in this repo calls it (`oura-cli` has no summary
pipeline); in the sibling [`open_health`](https://github.com/Th0rgal/open_health)
dashboard the same call is folded into the Rust summary as `spo2_pct`
(`crates/oura-summary/src/lib.rs`, since commit `4373a47`), feeding its per-night SpO2
lane, `spo2_mean`/`spo2_min`, sub-90% episodes and the perfusion-index keys. Here the
standalone runner below is the path we actually use.

## Running it

```
python tools/run_spo2.py [DB] [--hw gen4|cooper] [--night]
```

On a representative night the distribution is **centred in the low 90s** (mean and
median a few points above 90), with **a few percent of samples below 90%** and a
floor pinned at the 85% clamp. (A crude generic `110−25·r` gives ~91%, which is
wrong — use the calibrated quadratic.)
