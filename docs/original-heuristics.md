# Original heuristics (retired)

open_oura used to ship its own logic under `crates/oura-analysis/src/original/`
for things Oura computes in its cloud. The only such module was
`activity_session` — a threshold-based workout/swim/sauna/cold detector built on
MET, motion, skin temperature and HR.

**It has been removed.** Activity detection now runs Oura's *own* decrypted
`automatic_activity_detection` model instead of our heuristic. In this repo that model
is driven by `tools/run_activity_model.py` (it resolves the newest
`automatic_activity_detection_3_1_*.pt` by prefix and feeds its gait features from
`steps_motion_decoder_2_0_0`); printing sessions is a Python step here — `oura-cli`
has no model runner. The app-layer integration lives in the sibling
[`open_health`](https://github.com/Th0rgal/open_health) repo: its `oura sessions`
command shells out to that runner, and in a `--features torch` build it runs the ported
model **in-process** through LibTorch (`crates/oura-cli/src/activity_model.rs` +
`crates/oura-models`); see its
[`activity-model-runner.md`](https://github.com/Th0rgal/open_health/blob/main/docs/activity-model-runner.md).

Why the switch: the heuristic classified purely by temperature, so it mislabeled
a morning run as a "Swim" (the ring's skin-temperature reading tripped the
swim/water branch) and emitted spurious short "Swim" blips from warm-water hand
contact. The model labels the same run `running` with high confidence from
MET/motion/HR.

Everything Oura-derived (faithfully ported from the on-device `ecore` engine,
citing `ecore function @ address`) still lives under
`crates/oura-analysis/src/ported/`.
