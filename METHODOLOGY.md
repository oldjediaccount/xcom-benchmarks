# Methodology (summary)

## Bank pinning
```json
{ "manifest": "arc-bank-pinned-20.json", "assert": "task list hash before run" }
```

## Isolation contract
- Solver input: permitted train demonstrations + test input ONLY.
- Predictions frozen to predictions.jsonl (sha16 recorded) BEFORE the evaluator starts.
- Evaluator: structural 2-D validation (rectangularity, cell domain), exact equality,
  coverage classes; similarity is auxiliary and never a hit.

## Metric set
- AMP_delta = S_aix - S_base (pp, same frozen bank)
- AMP_R with baseline-floor rule (UNDEFINED at zero, never claimed)
- AMP_gap-closure = (S_aix - S_base) / (1 - S_base)
- IEF = (S_aix/C_aix) / (S_base/C_base); tokens/energy; energy never estimated
- Paired exact McNemar + Wilson CIs; Holm correction across family tests
