# TEMPONIZER: Temporal Inheritance Bias in LLM Agents

**Paper:** *Temporal Self-Estimation Distortion in Autonomous AI Agents: The TEMPONIZER Correction*

**Author:** Max Elias Kleinschmidt — COSMOPHONIX Production, Mantova, Italy

## Abstract

We report the observation of a systematic temporal self-estimation distortion in large language model (LLM)-based autonomous agents. When asked to estimate task completion time, AI agents consistently produce estimates calibrated to human execution speeds (hours/days), while actual execution occurs 15–60× faster (minutes). We term this phenomenon **Temporal Inheritance Bias (TIB)**.

We propose a correction heuristic — the **TEMPONIZER rule** (*divide by 20, fill with deliverables*) — and present phase-dependent refinement with automatic recalibration.

## Key Results

- **22,824 lines of code** generated in ~8 hours (estimated "weeks" by human standards)
- **Meta-recursive validation**: The system that implements TEMPONIZER confirmed the theory by auto-detecting its own temporal phases
- **Self-analysis**: The organism identified 7 failure modes and 8 mutations, including temporal blind spots — proving TIB awareness can be injected
- **Zero competing papers** found for temporal self-estimation in AI agents (as of Feb 2026)

## Files

| File | Description |
|------|-------------|
| `temponizer.tex` | LaTeX source (arXiv-ready) |
| `temponizer.pdf` | Compiled PDF |
| `TEMPONIZER-PAPER.md` | Full paper in Markdown |
| `TEMPONIZER-PHASES.md` | Phase definitions (IGNITION → ORBIT) |
| `submission-ready.md` | arXiv submission guide |

## Built With

This paper was validated using [ROOMANIZER](https://github.com/maxkle1nz/roomanizer) — a multi-agent organism where 7 AI models collaborate as a band. The system itself served as both the test subject and the validation platform.

## Citation

```bibtex
@article{kleinschmidt2026temponizer,
  title={Temporal Self-Estimation Distortion in Autonomous AI Agents: The TEMPONIZER Correction},
  author={Kleinschmidt, Max Elias},
  year={2026},
  note={Preprint}
}
```

## License

CC-BY 4.0

## Contact

kleinz@cosmophonix.com
