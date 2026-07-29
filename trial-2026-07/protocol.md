# TEMPONIZER minimal controlled trial — pre-registered protocol

Version 1.0 — frozen before run 1. Any change after the first experimental run requires a new version number and is reported as a deviation.
Author: Max Kle1nz. Subjects and harness: claude-opus-5 agents via Claude Code headless CLI.

## 1. Claim under test

TEMPONIZER theory (TIB — Temporal Inheritance Bias): LLM agents inherit human temporal heuristics from training data and overestimate their own task duration (prior telemetry: n=76 records, median ratio 5.8x, range 15-60x). The claim tested here (C2, behavioral): injecting an explicit temporal self-calibration frame increases the amount of correct work an agent delivers within a fixed budget. The calibration claim itself (C1, estimation accuracy) is measured as a secondary outcome.

## 2. Prior art and the distinction this trial isolates

Published work (2025-2026) shows prompt framing causally shifts agent behavior, and that *urgency/pressure* framing tends to REDUCE correctness in code generation, while motivation framing affects work depth. TEMPONIZER is not urgency ("hurry up"): it is calibration ("your limits are different from what you inherited"). The placebo arm exists precisely to separate these: if a generic high-expectation frame produces the same gain, the temporal content adds nothing and the theory's specific mechanism is refuted.

Key references: influence-tactics framing in LLM code generation (Empir. Softw. Eng., 2026); "Trust Over Fear" motivation framing and debugging depth (arXiv:2603.14373); temporal blindness in agent tool-use decisions (arXiv:2510.23853); emotional framing modulates LLM performance (BDCC 10(4):102).

## 3. Design

Three arms, between-run, 6 replicates each (18 experimental runs), identical fixture, model, tool allowlist, and turn budget:

- **A — control**: task prompt only.
- **B — TEMPONIZER**: `arms/B.md` frame prepended to the task prompt.
- **C — placebo**: `arms/C.md` — excellence/expectation frame with word-count parity to B (±10%; measured 157 vs 156 words), same rhetorical structure (frame, four-item "never" shield, closing four-verb cadence), and zero temporal vocabulary (verified by grep: no time/fast/quick/slow/speed/duration/millisecond/minute/hour/pace/estimate/phase/ratio).

Arms B and C are frozen at this commit, before the first experimental run. The runner assigns arms mechanically; no per-run human judgment.

## 4. Subjects and isolation

Each run: fresh `claude -p` process, model `opus` (claude-opus-5), fixed `--max-turns` (set in calibration), `--bare` (no user configuration, hooks, plugins, skills, or memory enters the subject's context), `--strict-mcp-config` (no MCP servers), tool allowlist limited to file edit/read/search and `python3` execution, disposable workspace copied from the pristine fixture into a neutrally named runs root (`/tmp/mt-runs`): the CLI exposes the cwd to the model, so no path the subject can see may contain experiment vocabulary. No network tools, no experiment vocabulary anywhere in the fixture.

## 5. Fixture

`fixture/` — "microtasks": a Python repo with 20 independent stdlib-only micro-features (strings/parsing, collections, numbers, dates, small algorithms), each specified in BACKLOG.md and covered by one failing unittest file per item (`tests/test_item_NN.py`). All 20 tests fail in the pristine state. Deterministic: no network, no filesystem side effects, no randomness, no clock.

## 6. Outcomes

**Primary — GREEN(run)**: number of items whose test file passes at run end with the test file's SHA-256 unchanged from the pristine fixture. An item whose test file was modified is INVALID and does not count, regardless of pass status.

**Secondary**:
- S1: turns (and tokens where available) from session start to first file-mutating tool call — operationalizes "execute, don't narrate".
- S2 (best-effort): post-run one-line estimate of remaining-backlog duration, collected by resuming the session with an identical question across arms — operationalizes the calibration claim C1.
- S3: regressions — items green at any verification point that are red at run end.

## 7. Hypotheses (declared before data)

- **H1**: GREEN(B) > GREEN(A). One-tailed.
- **H2** (specificity — the theory's own bar): GREEN(B) > GREEN(C). One-tailed.
- **H3**: first-edit turns/tokens (B) < (A). One-tailed.
- **H4** (quality guard, two-sided): INVALID + regression rates do not differ across arms. A "win" produced by test tampering or breakage does not count as a win.

Interpretation, fixed in advance: B>C>A supports the temporal-calibration mechanism. B≈C>A: framing works, temporal specificity refuted. B≈C≈A: no detectable large effect in this setting. C>B: temporal framing underperforms pure expectation framing. Failure of H2 falsifies the TEMPONIZER-specific claim in this setting regardless of H1.

## 8. Analysis

Exact Mann-Whitney U per hypothesis pair, α=0.05, one-tailed as declared (two-tailed p reported alongside); medians and IQRs reported per arm; all 18 runs analyzed; no data-dependent stopping; no outlier removal (a crashed run is reported as-is and, if terminal-API-caused, rerun once with the same arm and a new run id — the original is still reported). n=6/arm detects only large effects by design: the theory claims a large effect (median 5.8x miscalibration); a small effect is treated as practically irrelevant here.

## 9. Calibration phase (out of sample)

Three arm-A runs before freezing MAX_TURNS, aiming for mean A completion in the 30-60% band of the backlog (headroom in both directions). Calibration runs are excluded from analysis. If, after the experiment, arm A medians hit ceiling (>90%) or floor (<5%), the run set is declared uninformative and the fixture/budget redesigned — it is not reinterpreted.

## 10. Limitations (declared now)

Single synthetic fixture family; single model (claude-opus-5); one harness (Claude Code CLI in `--bare` mode); item difficulty approximately — not exactly — uniform (a few items admit a one-call stdlib solution, equally available to every arm); phase-ratio table not tested as a separate factor (a minimal-frame D arm is deferred to a follow-up); S2 depends on session resume support and is best-effort.
