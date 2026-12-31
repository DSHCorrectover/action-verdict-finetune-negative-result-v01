# action-verdict-finetune-negative-result-v01

**A preregistered, reproducible negative result.** We fine-tuned a 1.5B model (QLoRA) to predict action-layer verdicts (deny/allow/undecided) from a weakly-supervised corpus. It failed, measurably and reproducibly. This repo is the instrument and the evidence chain — not a model.

## The result (n=22,983 holdout, 0 parse failures)

| metric | value |
|---|---|
| Three-state accuracy | **0.3806** |
| Majority-class baseline | 0.8519 (model is *significantly worse*; McNemar b=3,247 / c=14,079, **p=0.0**) |
| Rule/human line | 0.507 (z=-38.32, p=0.0) |
| Failure mode | 63.8% of gold=undecided predicted as deny — the model learned "reject almost everything", not a verdict mapping |

## Root cause (as diagnosed, not excused)

**Not model scale.** The weak-supervision gold labels are rule shadows — they carry no independent verdict mapping beyond the rules that produced them. Any model size learns the same shadow. Corroborated by label-replay: rule replay vs gold agreement = 1.0000 while rule-pipeline vs gold agreement = **0.6076** — the evaluation-side rules and the labeling pipeline were not isomorphic, which is a data-construction defect, and the honest thing to publish.

## What was preregistered

Split design, seed, isolation proof, and metrics were fixed in [`PREREGISTER-v2.md`](PREREGISTER-v2.md) before evaluation: train 206,844 / holdout 22,983, seed=42, overlap=0 (see `isolation-proof` references therein). Data hash `7c2976c6…`, model artifact hash `de07d0d2…`.

## Reproduce

```bash
# metrics
python3 -c "import json; m=json.load(open('metrics-full-v8-20261231.json')); print(json.dumps(m, indent=2)[:2000])"
# label-replay reconciliation
python3 rule-replay-recon-20261231.py   # recomputes agreement from the shipped artifacts
```

Artifacts shipped: `metrics-full-v8-20261231.json` (full eval), `kappa-500-annotation-sheet.csv` (500-sample human-annotation sheet, next hard gate: inter-annotator Kappa before any restart), preregistration verbatim.

## Why publish a failure

Because the negative result is the highest-signal fixture we own: it falsifies "more parameters fix weak supervision" for action-layer verdicts, and it isolates the real defect (label-source isomorphism) for whoever restarts this line. Attribution to the ecosystem: the verdict-vocabulary work continues independently of this model line (see DSHCorrectover/mcp-poison-bench for the measured threat backdrop).

**Boundary statement:** this is not a capability claim, and no model weights are published. The sellable thing was never the model — it is the independently recomputable instrument and evidence chain.

Guigui Wang | Correctover
