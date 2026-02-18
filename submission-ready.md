# TEMPONIZER: arXiv Submission Preparation Guide

**Prepared:** 2026-02-18  
**For:** Max Elias Kleinschmidt  
**Status:** Ready for review before submission

---

## 1. arXiv Category Recommendation

### Primary: **cs.AI** (Artificial Intelligence)
### Secondary: **cs.MA** (Multi-Agent Systems), **cs.SE** (Software Engineering)

**Rationale:**

| Category | Fit | Notes |
|----------|-----|-------|
| **cs.AI** ✅ | **Best fit** | Core contribution is about AI agent cognition — specifically, a meta-cognitive bias (Temporal Inheritance Bias). This is fundamentally an AI/LLM behavior paper. |
| **cs.MA** | Strong secondary | The multi-agent orchestration (Storm Mode, parallel sub-agents, phase detection) makes this relevant to multi-agent systems research. |
| **cs.SE** | Tertiary | While the empirical data comes from software engineering tasks, the contribution isn't about SE methodology — it's about AI behavior during SE. |
| cs.HC | Weak | The "companion" framing is interesting but secondary. This isn't primarily a human-computer interaction study. |

**Recommended submission:** `cs.AI` with cross-list to `cs.MA`.

---

## 2. Title Check

### Current Title
> "Temporal Self-Estimation Distortion in Autonomous AI Agents: The TEMPONIZER Correction"

### Assessment: **Good, but could be punchier**

**Pros:**
- Clear technical claim ("Temporal Self-Estimation Distortion")
- Names the phenomenon AND the solution (TEMPONIZER)
- Discoverable via temporal/AI agent searches

**Cons:**
- 12 words — slightly long for maximum memorability
- "Distortion" is passive; doesn't convey the magnitude (15–60×)
- "Correction" undersells the meta-recursive validation

### Alternative Titles (choose one)

1. **"AI Agents Don't Know How Fast They Are: Temporal Inheritance Bias and the TEMPONIZER Correction"**
   - More provocative/memorable
   - Risk: slightly informal for arXiv

2. **"Temporal Inheritance Bias in LLM Agents: Measuring and Correcting 15–60× Self-Estimation Distortion"**
   - Includes the quantitative claim
   - More academic tone

3. **"TEMPONIZER: Phase-Aware Temporal Self-Calibration for Multi-Agent LLM Systems"**
   - Leads with the solution
   - Better for searchability on "TEMPONIZER"

**Recommendation:** Keep current title — it's solid. Option 2 is the strongest alternative if you want something with more quantitative punch.

---

## 3. Abstract (Polished for arXiv)

**Word count:** 248 words (under 250 ✓)

---

Large language model (LLM)-based autonomous agents consistently overestimate task completion times by factors of 15–60×. We term this phenomenon **Temporal Inheritance Bias (TIB)** — the tendency of LLMs to inherit human temporal heuristics from training data without recalibrating for their actual execution capabilities. When asked to estimate how long a task will take, agents generate plausible human timelines ("about 3 hours") while actually completing work in minutes.

We introduce the **TEMPONIZER** correction — a phase-dependent heuristic that recalibrates agent time estimates based on empirical measurements. Unlike fixed correction factors, TEMPONIZER automatically adjusts its calibration ratio as projects transition through development phases (IGNITION ÷20, WIRING ÷10–15, HARDENING ÷5–10), reflecting the observation that temporal self-estimation distortion varies with task complexity.

We validate TEMPONIZER through **meta-recursive validation**: the correction was embedded into a multi-agent orchestration system (22,824 lines, 8 hours, $35 total cost), which then auto-detected its own phase transitions, calibrated its own temporal ratios, and performed architectural self-diagnosis — demonstrating emergent temporal meta-cognition. Telemetry from 76 machine-recorded task completions across multiple LLM providers (Claude, Gemini, GPT-4, Qwen) confirms the phenomenon with a median observed ratio of 5.8× (range: 0.5–118×).

A competitive analysis of 14 agent frameworks reveals that temporal self-calibration is unaddressed in the current landscape. The TEMPONIZER contribution is not that AI agents are fast — that is well-documented. The contribution is that AI agents **do not know how fast they are**, and that this meta-cognitive gap is measurable, correctable, and phase-dependent.

**Keywords:** temporal self-estimation distortion, LLM agents, meta-cognition, multi-agent systems, TEMPONIZER, temporal inheritance bias, meta-recursive validation, agent orchestration

---

## 4. Author & Affiliation

```
Max Elias Kleinschmidt¹

¹ COSMOPHONIX Production, Mantova, Italy
  Contact: kleinz@cosmophonix.com
  ORCID: [Add if you have one — creates for free at orcid.org]

AI Contribution Declaration: JIMI (Claude Opus 4.6) contributed to literature review,
data compilation, drafting, and formatting. All intellectual contributions, hypotheses,
and experimental design are the work of the human author.
```

**Note on affiliation:** "COSMOPHONIX Production" is non-academic. This is fine for arXiv — independent researchers publish there regularly. If you want more credibility, consider:
- Adding "Independent Researcher" as a secondary affiliation
- If you have any university connections (advisor, collaborator), co-authorship would help

---

## 5. Keywords for Discovery

**Primary keywords (must include):**
1. temporal self-estimation distortion
2. LLM agents
3. TEMPONIZER
4. temporal inheritance bias
5. meta-recursive validation

**Secondary keywords (maximize discovery):**
6. multi-agent systems
7. AI meta-cognition
8. agent orchestration
9. temporal calibration
10. autonomous AI agents

**Search-optimized alternative set:**
- LLM time estimation
- AI agent productivity
- temporal reasoning LLM
- multi-agent coordination
- self-correction AI
- metacognitive bias AI

---

## 6. Missing Sections Check

### What arXiv Expects vs. What the Paper Has

| Expected Section | Present? | Status |
|-----------------|----------|--------|
| **Abstract** | ✅ | Excellent — quantitative, clear claim |
| **Introduction** | ✅ | Strong — clear research question |
| **Related Work** | ⚠️ | **NEEDS EXPANSION** — currently 1 page, should be 2-3 pages |
| **Methodology** | ✅ | Good — Datasets A, B, telemetry described |
| **Results** | ✅ | Extensive — Tables 1-15, empirical data |
| **Discussion** | ⚠️ | Merged with results — consider separating |
| **Limitations** | ✅ | Excellent — unusually honest and thorough |
| **Future Work** | ✅ | Good |
| **Conclusion** | ✅ | Strong |
| **References** | ⚠️ | 13 references — on the thin side for a 30+ page paper |

### Critical Gaps to Address

#### 1. **Related Work Depth** (HIGH PRIORITY)
The current Related Work section is ~500 words. For a paper of this length with novel claims, it should be 1,500–2,000 words covering:

**Missing topics to add:**
- **Planning fallacy literature** (Kahneman & Tversky 1979) — the human cognitive bias analog to TIB
- **LLM calibration research** — overconfidence in LLMs (Kadavath et al. 2022, "SelfCheckGPT")
- **Metacognition benchmarks** — AutoMeco, MIRA frameworks
- **Time horizon papers** — METR's task completion horizon work
- **Temporal reasoning benchmarks** — TRAM, BEDTime, TimE, TReMu
- **Agent planning literature** — ReAct, Reflexion, Chain-of-Thought with self-reflection

#### 2. **Statistical Rigor** (MEDIUM PRIORITY)
The paper acknowledges small N but could add:
- Confidence intervals on the median ratio (5.8)
- Effect size calculation
- Power analysis for what N would be needed for significance

#### 3. **Formal Experiment Design** (LOW PRIORITY — but reviewers will note)
Dataset A was opportunistically collected. Dataset B was a single session. The telemetry uses fixed estimates.

**Mitigation:** The paper already flags this in Threats to Validity. Consider adding:
- A "Future: Controlled Experiment Design" appendix showing the ideal RCT
- Pre-registration intention for follow-up work

#### 4. **References** (MEDIUM PRIORITY)
13 references is thin. Aim for 25-40. Easy additions:
- Brooks (1975) — already cited in limitations, add to References
- Dijkstra letter on LOC — classic
- ReAct paper (Yao et al. 2023)
- Reflexion paper (Shinn et al. 2023)
- AutoGPT original paper/repo
- CrewAI/LangGraph documentation (as technical reports)
- The METR paper (appears to be 2025) — verify it's citable

---

## 7. LaTeX Requirements & Structure Plan

### arXiv LaTeX Requirements
- **Format:** PDF compiled from LaTeX source (`.tex` + any images)
- **Engine:** pdflatex, XeLaTeX, or LuaLaTeX all work
- **Template:** Use standard `article` class or arXiv-style templates
- **No proprietary fonts** — stick to Computer Modern or TeX Gyre

### Section Mapping (Markdown → LaTeX)

```latex
\documentclass[11pt,a4paper]{article}
\usepackage{arxiv}  % or use standard article with tweaks
\usepackage{booktabs}  % for tables
\usepackage{graphicx}  % for figures
\usepackage{hyperref}
\usepackage{amsmath}

\title{Temporal Self-Estimation Distortion in Autonomous AI Agents: 
       The TEMPONIZER Correction}
\author{Max Elias Kleinschmidt\\
        COSMOPHONIX Production\\
        Mantova, Italy\\
        \texttt{kleinz@cosmophonix.com}}
\date{February 2026}

\begin{document}
\maketitle
\begin{abstract}
% ... polished abstract from Section 3 above
\end{abstract}

\section{Introduction}
\section{Related Work}
\subsection{Temporal Reasoning in LLMs}
\subsection{AI Productivity Measurement}
\subsection{Metacognitive Calibration}
\subsection{Multi-Agent Systems}

\section{Methodology}
\subsection{Experimental Setup}
\subsection{Dataset A: Initial Observations}
\subsection{Dataset B: Post-Correction Session}
\subsection{Automated Telemetry}

\section{The TEMPONIZER Correction}
\subsection{The Rule}
\subsection{Phase-Dependent Refinement}

\section{Empirical Results}
\subsection{ROOMANIZER Build Telemetry}
\subsection{Phase Evolution Data}
\subsection{Telemetry by Model and Role}

\section{Meta-Recursive Validation}

\section{Competitive Analysis}

\section{Discussion}

\section{Threats to Validity}

\section{Limitations}

\section{Future Work}

\section{Conclusion}

\section*{Acknowledgments}

\bibliographystyle{plain}
\bibliography{temponizer}  % temponizer.bib file

\end{document}
```

### Figures & Tables Needed

| Table/Figure | Purpose | Current Format | LaTeX Needs |
|--------------|---------|----------------|-------------|
| Table 1 | Dataset A observations | Markdown | Convert to `booktabs` |
| Table 2 | Dataset B timeline | Markdown | Convert to `booktabs` |
| Tables 3-15 | Telemetry data | Markdown | Convert to `booktabs` |
| Phase diagram | IGNITION→ORBIT phases | Text description | **CREATE figure** — simple flowchart |
| RUN cycle | ESTIMATE→CALIBRATE loop | ASCII art | **CREATE figure** — cycle diagram |
| Architecture | ROOMANIZER system | Implicit | **CREATE figure** — system diagram |

**Figure creation tools:**
- TikZ (native LaTeX)
- draw.io → export PDF
- Excalidraw → export SVG → inkscape → PDF

---

## 8. Submission Checklist

### Before You Start
- [ ] Create arXiv account at https://arxiv.org/user/register (if you don't have one)
- [ ] Get ORCID at https://orcid.org (free, takes 2 minutes)
- [ ] Verify your email is institutional OR get endorsement (see below)

### Prepare Files
- [ ] Convert markdown → LaTeX (use structure from Section 7)
- [ ] Create BibTeX file (`temponizer.bib`) with all references
- [ ] Generate figures as PDF/PNG
- [ ] Compile locally — ensure no errors
- [ ] Create `arxiv.zip` containing:
  - `main.tex`
  - `temponizer.bib`
  - `figures/` folder
  - Any custom `.sty` files

### Submission Process
1. Go to https://arxiv.org/submit
2. Select **cs.AI** as primary category
3. Add **cs.MA** as cross-list
4. Upload your `.zip` file
5. Fill in metadata (title, abstract, keywords)
6. Add author(s)
7. Preview the compiled PDF
8. Submit

### Endorsement (You May Need This)
arXiv requires endorsement for first-time submitters in a category. If you've never published in cs.AI:
- Ask a researcher who HAS published in cs.AI to endorse you
- OR submit to a category you've published in before
- OR arXiv may auto-endorse based on your affiliation email

**Timeline:**
- Submission → moderation → posting: typically 1-3 business days
- If rejected by moderation: you get feedback, can resubmit

### Post-Submission
- [ ] Share arXiv link on Twitter/X, LinkedIn
- [ ] Submit to relevant AI/ML newsletters (The Batch, Import AI)
- [ ] Consider Hacker News post ("Show HN: TEMPONIZER...")
- [ ] Cross-post to r/MachineLearning, r/LocalLLaMA

---

## 9. Competing Papers Search

### What Already Exists

#### A. Temporal Reasoning in LLMs (CLOSE BUT DIFFERENT)
| Paper/Benchmark | What It Does | Relation to TEMPONIZER |
|-----------------|--------------|----------------------|
| **TRAM** (Tan et al., ACL 2024) | Benchmarks temporal order, arithmetic, duration understanding | Tests LLM reasoning about *external* events, NOT self-estimation |
| **BEDTime** (2025) | Temporal reasoning benchmark for time-series | About prediction accuracy, not execution time |
| **TimE** (2025) | Temporal reasoning evaluation | External event reasoning, not self-calibration |
| **TReMu** (2025) | Multi-session temporal reasoning | Dialogue context, not task duration |
| **Memory-T1** (2025) | Temporal window filtering | For retrieval, not execution awareness |

**Gap confirmed:** NO existing benchmark includes AI agent self-estimation of execution time.

#### B. LLM Calibration & Metacognition (RELATED)
| Paper | What It Does | Relation to TEMPONIZER |
|-------|--------------|----------------------|
| **Kadavath et al. (2022)** | LLM confidence calibration | About answer confidence, not time estimation |
| **SCoRe** (2025) | Self-correction via RL | Error correction, not temporal awareness |
| **AutoMeco** (2025) | Metacognition evaluation framework | Could potentially include TIB as a test |
| **MIRA** (2025) | Intrinsic reward for metacognition | Methodology, not phenomenon identification |

**Gap confirmed:** Calibration literature focuses on answer correctness confidence, NOT temporal self-perception.

#### C. AI Productivity Studies (DIFFERENT QUESTION)
| Study | What It Measures | Relation to TEMPONIZER |
|-------|------------------|----------------------|
| **GitHub Copilot study** (2024) | Human-with-AI vs human-without-AI | Measures human productivity, not AI self-perception |
| **METR (2025)** | Developers thought AI helped but were actually slower | Inverse of TIB — HUMAN misperception of AI |
| **McKinsey (2025)** | 2× productivity claims | Marketing, not scientific measurement |

**Key finding:** METR's result is the INVERSE of TIB — humans overestimate AI's benefit to them. Together, these findings suggest a bidirectional temporal perception gap.

#### D. Multi-Agent Temporal Coordination (ORTHOGONAL)
- Research exists on coordinating agent actions over time
- NO research on agents estimating their own execution duration
- NO research on phase-dependent correction factors

### Conclusion: Genuine Novelty Confirmed

**No existing paper addresses:**
1. AI agent self-estimation of execution time
2. Temporal Inheritance Bias as a named phenomenon
3. Phase-dependent correction factors
4. Meta-recursive validation (embedding temporal awareness, then observing emergence)

The TEMPONIZER paper fills a real gap.

---

## 10. Honest Assessment

### Is This Paper Strong Enough for arXiv?

**YES** — with caveats.

arXiv is a preprint server, not a peer-reviewed journal. Standards are:
- Novel contribution: ✅ Yes
- Methodologically sound enough to not be embarrassing: ⚠️ Borderline but acceptable with current limitations section
- Written clearly: ✅ Yes
- Not spam/crackpot: ✅ Yes

### What Would Make It Stronger

| Improvement | Effort | Impact |
|-------------|--------|--------|
| **Expand Related Work** to 2,000+ words | 2-3 hours | HIGH — signals you know the field |
| **Add 15+ more references** | 1-2 hours | MEDIUM — looks more thorough |
| **Create 2-3 figures** (architecture, phase diagram, cycle) | 2-3 hours | HIGH — visual memory |
| **Run one controlled experiment** (same task with/without TEMPONIZER) | 4-8 hours | VERY HIGH — would upgrade from "observation report" to "experiment" |
| **Get a co-author** with academic affiliation | Relationship | MEDIUM — adds credibility |
| **Add confidence intervals** to statistics | 1 hour | LOW — but shows rigor |

### What Reviewers Will Criticize

If this goes to a proper venue (NeurIPS workshop, AAAI, etc.):

1. **"N is too small"** — Dataset A is N=4. Telemetry is N=76 but with fixed estimates.
   - *Your defense:* Honest about it. This is phenomenon identification, not hypothesis testing.

2. **"No control condition"** — You never measured what happens without TEMPONIZER.
   - *Your defense:* Future work. This is an observation report.

3. **"Self-reported timings"** — Dataset A times came from conversation transcripts.
   - *Your defense:* Dataset B has git timestamps. Telemetry is machine-recorded.

4. **"Single operator"** — All data from one human-AI pair.
   - *Your defense:* Acknowledged in Threats to Validity. Call for replication.

5. **"Lines of code is a bad metric"** — Classic critique.
   - *Your defense:* Paper already cites Brooks and Dijkstra. Used as volume proxy, not quality.

6. **"The system has no tests"** — 22,824 lines, 0 automated tests.
   - *Your defense:* Paper explicitly states this. Productivity claims are for first-draft output.

### The Meta-Narrative

The paper's greatest strength is also its greatest weakness: **it was written using the phenomenon it describes**.

- Strength: The 22,824-line build in 8 hours IS the evidence
- Weakness: Self-referential validation raises circularity concerns

**How to frame this:** "We acknowledge the meta-recursive nature of this validation creates potential circularity. However, the artifacts are independently verifiable (git history, telemetry logs), and the phenomenon was observed BEFORE being embedded in the system (Dataset A)."

### Final Verdict

| Aspect | Rating | Notes |
|--------|--------|-------|
| Novelty | ⭐⭐⭐⭐⭐ | Genuine gap. No competing paper. |
| Methodology | ⭐⭐⭐ | Observational, not experimental. Honest about it. |
| Writing | ⭐⭐⭐⭐ | Clear, well-structured, occasionally too long |
| Evidence | ⭐⭐⭐ | Abundant but self-generated. Verifiable artifacts help. |
| Impact | ⭐⭐⭐⭐ | Practical implications for anyone using AI agents |

**Recommendation:** Submit to arXiv as-is after expanding Related Work and adding figures. This is a solid preprint that establishes priority. For a peer-reviewed venue, run one controlled experiment first.

---

## Quick Start for Max

**Minimum viable submission (2-3 hours):**
1. Create arXiv account + ORCID
2. Expand Related Work by 1,000 words (add planning fallacy, calibration papers)
3. Add 10+ references
4. Convert to LaTeX (use basic template)
5. Submit

**Better submission (1 day):**
All of above PLUS:
6. Create 2 figures (architecture diagram, phase cycle)
7. Add confidence intervals to median ratio
8. Have someone else proofread

**Best submission (1 week):**
All of above PLUS:
9. Run one controlled experiment (same task, with/without TEMPONIZER)
10. Get academic collaborator review
11. Submit to NeurIPS workshop instead of just arXiv

---

*Generated 2026-02-18 by arxiv-prep subagent*
