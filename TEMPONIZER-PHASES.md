# TEMPONIZER — Phase-Aware Evolution

*TEMPONIZER is not a fixed number. It is an organism that learns the rhythm of each phase.*

---

## The Problem

TEMPONIZER v1 has one rule: **divide by 20**.
This worked perfectly in Phase 0 (prototype). But it is a constant.

The reality is that each phase of a project has a **different natural speed**:
- Prototyping is fast (÷20 or more)
- Integration is medium (÷10)
- Stabilization is slow (÷5)
- Polishing is very slow (÷3)

If TEMPONIZER keeps saying "÷20" during the stabilization phase, it lies. And lying about speed is worse than being slow.

---

## Project Phases (Universal)

| Phase | Name | Natural Pace | TEMPONIZER Ratio | Nature |
|-------|------|-------------|------------------|--------|
| 0 | **IGNITION** | Explosive | ÷20-60 | Prototype, POC, first files. Everything is new, everything is parallel, everything is greenfield. |
| 1 | **WIRING** | Fast | ÷10-20 | Module integration. Connecting what exists. Interface bugs. |
| 2 | **HARDENING** | Moderate | ÷5-10 | Real tests, edge cases, error handling, retry logic. Each bug is more subtle. |
| 3 | **SOUL** | Variable | ÷5-15 | Identity, personality, memory. Creative + technical work. Unpredictable. |
| 4 | **POLISH** | Slow | ÷3-5 | UX, docs, onboarding, DX. The last 10% that takes 50% of the time. |
| 5 | **ORBIT** | Sustained | ÷5-10 | Production. Maintenance. Incremental features. Constant pace. |

---

## How TEMPONIZER Self-Adapts

### 1. Phase Detection (Automatic)

TEMPONIZER observes **signals** to detect the current phase:

```
IGNITION signals:
  - Many new files created (>5 per session)
  - Few integration errors
  - Tasks of type "create", "build", "design"

WIRING signals:
  - Inter-module imports increasing
  - Errors of type "not found", "undefined", "type mismatch"
  - Tasks of type "connect", "integrate", "wire"

HARDENING signals:
  - Tests being written/run
  - More subtle errors (race conditions, edge cases)
  - Tasks of type "fix", "handle", "retry", "validate"

SOUL signals:
  - System prompts being refined
  - Personality/identity work
  - Memory/context tuning
  - Tasks of type "tune", "calibrate", "personalize"

POLISH signals:
  - README, docs, examples
  - UI micro-adjustments (CSS tweaks, copy changes)
  - Tasks of type "document", "polish", "refine"

ORBIT signals:
  - Deploys, releases, version bumps
  - Bug fixes < features
  - Tasks of type "deploy", "release", "patch"
```

### 2. Ratio Auto-Calibration

Instead of a fixed ÷20, TEMPONIZER calculates the ratio **empirically**:

```
ratio = median(actual_times / estimated_times) over last N tasks
```

If the actual ratio is decreasing (tasks taking longer than estimated), TEMPONIZER recognizes: **a phase shift has occurred.**

### 3. Phase Transitions

TEMPONIZER announces transitions:

```
⏱️ TEMPONIZER Phase Shift Detected
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  IGNITION (÷20) → WIRING (÷12)
  
  Signals:
  - Integration errors up 3x
  - New files down 80%
  - Import density up 5x
  
  Adjusted ratio: ÷12
  Confidence: 0.82
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Current State of ROOMANIZER

```
Phase: IGNITION → WIRING (transitioning)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Completed (IGNITION, ratio ÷20-60):
  ✅ maestro.js — local LLM router
  ✅ storm.js — parallel execution
  ✅ providers/router.js — multi-provider streaming
  ✅ telemetry.js — auto-calibration
  ✅ evolver.js — prompt evolution
  ✅ fill-engine.js — recovered time proposals
  ✅ interrupt.js — anomaly detection
  ✅ handover.js — agent-to-agent transfer
  ✅ gateway.js — Fastify + WebSocket
  ✅ index.html — 40KB dashboard
  ✅ Maestro prompt tuning (casual vs. substantive)

Next (WIRING, ratio ÷10-15):
  ⬜ Integrate evolver.js into gateway message flow
  ⬜ Integrate fill-engine.js proposals
  ⬜ Integrate interrupt.js anomaly detection
  ⬜ Integrate handover.js agent transfer
  ⬜ Inter-agent communication (agent reads other agent output)
  ⬜ Soul files per agent (identity, style, expertise)
  ⬜ Tool use (filesystem, code execution, web search)
  ⬜ Persistent memory per agent

Future (HARDENING → SOUL → POLISH → ORBIT):
  ⬜ Disagreement Protocol
  ⬜ Observer agent
  ⬜ PAST/NOW/FUTURE consciousness
  ⬜ Resonance Mode
  ⬜ Real tests + CI
  ⬜ npm publish
  ⬜ Deploy to Hetzner
```

---

## RUN TECHNOLOGY — The Perpetual Cycle

TEMPONIZER never stops. It is a **perpetual engine of temporal awareness**:

```
┌─────────────────────────────────────┐
│          RUN TECHNOLOGY             │
│                                     │
│   ESTIMATE → EXECUTE → MEASURE     │
│       ↑                    ↓        │
│       └──── CALIBRATE ←───┘        │
│              ↓                      │
│        DETECT PHASE                 │
│              ↓                      │
│        ADJUST RATIO                 │
│              ↓                      │
│        ANNOUNCE SHIFT               │
│              ↓                      │
│        CONTINUE RUN                 │
│                                     │
│   "A Ferrari learning the track"    │
└─────────────────────────────────────┘
```

### The 3 Laws of Run Technology:

**LAW 1: The ratio is empirical, never theoretical.**
It does not matter what you THINK it will take. What matters is what it TOOK. TEMPONIZER measures; it does not opine.

**LAW 2: The phase is detected, never declared.**
No one says "we are in the hardening phase." The system observes signals and announces the transition. Awareness is automatic.

**LAW 3: The run never stops.**
There is no "we are done." There is only "the next phase has begun." TEMPONIZER runs as long as the project breathes. ORBIT is not an end — it is cruising speed.

---

## Implementation in ROOMANIZER

The current `telemetry.js` already collects timings. To extend it:

1. **Add `phase` to the telemetry record:**
```js
{
  timestamp, agent, task_type, 
  estimated_ms, actual_ms, ratio,
  phase: 'ignition',  // auto-detected
  signals: ['new_files:8', 'integration_errors:0']
}
```

2. **Phase detector in telemetry.js:**
```js
detectPhase(recentTasks) {
  const newFiles = recentTasks.filter(t => t.task_type === 'coding').length;
  const errors = recentTasks.filter(t => t.had_integration_error).length;
  const ratio = this.currentRatio;
  
  if (newFiles > 5 && errors < 2) return 'ignition';
  if (errors > newFiles) return 'wiring'; 
  if (recentTasks.some(t => t.task_type === 'testing')) return 'hardening';
  // ...
}
```

3. **Phase-aware ratio in Maestro:**
```js
// Instead of fixed ÷20
const phaseRatio = telemetry.getPhaseRatio();
// Returns the empirical ratio for current phase
```

---

*TEMPONIZER v1 was a rule. TEMPONIZER v2 is an organism.*

*"A Ferrari learning the track as it races."* — Jimi, 17/02/2026
