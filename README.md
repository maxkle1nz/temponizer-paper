# TEMPONIZER

AI agents don't know how fast they are. This is the paper that measures the gap and proposes a correction.

## What this is

A preprint. It reports a bias in LLM-based autonomous agents: asked how long a task will take, they answer in human time — hours, days — while they finish in minutes. The paper names the bias **Temporal Inheritance Bias (TIB)** and proposes the **TEMPONIZER rule** — divide the estimate by 20, then spend the recovered time on more deliverables instead of waiting. The ÷20 is a starting point; the paper refines it into a factor that shifts by project phase.

The observation came out of long build sessions with a coordinator agent. The correction was then embedded into the system the paper describes, to see whether the theory held under its own weight.

## The core observation

An agent estimates "about 3 hours" and finishes in 8 minutes. Across the first hand-timed tasks the ratio ran 15–60×. The direction never flips — the agent overestimates its own time. It learned human planning language from training data and never recalibrated for how it actually runs.

The fix is one line: divide by 20, floor at one minute, and turn the recovered time into real output. Later phases run slower, so the paper maps the factor to phase — IGNITION ÷20, WIRING ÷10–15, HARDENING ÷5–10, and down from there.

## Status — honest

This is an observation report, not a controlled experiment, and the paper says so on every page.

- Genuine agent self-estimates: N=4 (Dataset A), read from transcripts against git timestamps.
- One continuous post-correction session (Dataset B): 58 minutes, git-timestamped.
- 76 machine-recorded task completions — but they use a fixed 60-second default estimate, not the agent's own words. The median ratio there is 5.8, not 20. That number is foregrounded, not buried.
- Meta-recursive validation: the correction was built into a multi-agent system (22,824 lines, ~8 hours, ~$35 in API cost). The system auto-detected its own phase shift and produced a 17KB self-diagnosis — 7 failure modes, 8 proposed mutations.
- The holes are named in the paper: one human-agent pair, no control condition, self-referential validation (circularity), and zero automated tests in the built system. Lines of code is used as a volume proxy, nothing more.

A survey of 14 agent frameworks (February 2026) found no equivalent for temporal self-calibration. The paper calls that gap real but fragile — the idea is easy to copy.

## Read it

| File | What it is |
|---|---|
| `TEMPONIZER-PAPER.md` | The full paper in Markdown. Start here. |
| `temponizer.pdf` | Compiled PDF. |
| `temponizer.tex` | LaTeX source, shaped as an arXiv `article`. |
| `TEMPONIZER-PHASES.md` | The six phases and their ratio ranges. |
| `submission-ready.md` | arXiv prep notes: category, related-work gaps, an honest self-review of what a reviewer will attack. |

The empirical data comes from ROOMANIZER — a separate multi-agent orchestration system, built and analyzed in the paper.

## Cite it

```bibtex
@article{kleinschmidt2026temponizer,
  title={Temporal Self-Estimation Distortion in Autonomous AI Agents: The TEMPONIZER Correction},
  author={Kleinschmidt, Max Elias},
  year={2026},
  note={Preprint}
}
```

Contact: kleinz@cosmophonix.com

## Continue from here

CC BY 4.0 — see `LICENSE`. Share it, argue with it, build on it with attribution. The paper names its own next attacks, and they are the honest ones:

- **Run the clean experiment.** Have the agent state its estimate before each task, then measure. That is the direct test of TIB; everything here is the observation that motivates it.
- **Add a control.** Build a comparable system without the correction and compare output, quality, and time.
- **Replicate off one pair.** Other models, other operators, a blind timer. Single-operator data is the paper's largest weakness — and the cheapest to fix.

---
<p align="center">
  <img src="assets/deviance-prism-icon.png" width="44" alt="DEViance Intelligence">
  <br>
  <sub>A <b>DEViance Intelligence</b> prototype — <i>beyond the edge</i> · by <a href="https://github.com/maxkle1nz">Max Kle1nz</a></sub>
</p>
