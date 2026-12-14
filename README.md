# xcom-benchmarks

Methodology and results infrastructure for measured benchmark campaigns: sha-anchored frozen
task banks, solver/evaluator isolation, typed oracles, observation-coverage blocks and
resource-normalised efficiency reporting.

**Doctrine: PROVEN - NOT CLAIMED.** Subsets are always labelled SUBSET; official benchmark
conformance claims require full official-protocol runs.

## Principles shipped
1. Frozen banks: task list + per-task SHA-256 pinned before any run; filename equality is not
   content verification.
2. Solver/evaluator split: the solver never sees expected outputs, answer-derived budgets, or
   hidden dimensions; predictions are frozen to disk (hashed) before independent scoring.
3. Typed answer oracles: exact integers, signed values, tolerance-banded reals, value+unit,
   categorical aliases, symbolic forms, and full 2-D structural grid equality. Substring
   acceptance is forbidden; signs are significant.
4. Observation coverage: transport/timeout/empty/invalid/no-confidence/incorrect/correct
   classes counted per receipt; zero valid observations produce UNDEFINED, never zero.
5. Efficiency: IEF = (S_a/C_a)/(S_b/C_b) with a consistently defined cost C. A 1.5x accuracy
   gain at 1.5x cost is IEF 1.00 — amplification proportional to cost is not free intelligence.
6. No universal score across incompatible benchmark populations.

See METHODOLOGY.md for the full spec and RESULTS.md for measured rows.

## Repository structure
- `banks/` — frozen task-bank manifests (sha-asserted before every run)
- `runners/` — isolation-conformant solver + independent evaluator
- `METHODOLOGY.md` — the measurement contract
- `RESULTS.md` — indexed measured rows (receipt-anchored)

Runners are stdlib-only Python; point them at any OpenAI-compatible lane
(`XCOM_LLM_ENDPOINT` env; Responses-API class models use the sibling client in aix-juice).
