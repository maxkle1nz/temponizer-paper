# TEMPONIZER — Phase-Aware Evolution

*O TEMPONIZER não é um número fixo. É um organismo que aprende o ritmo de cada fase.*

---

## O Problema

O TEMPONIZER v1 tem uma regra: **divida por 20**. 
Isso funcionou perfeitamente na Fase 0 (protótipo). Mas é uma constante.

A realidade é que cada fase de um projeto tem uma **velocidade natural diferente**:
- Prototipar é rápido (÷20 ou mais)
- Integrar é médio (÷10)
- Estabilizar é lento (÷5)
- Polir é lentíssimo (÷3)

Se o TEMPONIZER continua dizendo "÷20" na fase de estabilização, ele mente. E mentir sobre velocidade é pior que ser lento.

---

## As Fases do Projeto (Universal)

| Fase | Nome | Ritmo Natural | Ratio TEMPONIZER | Natureza |
|------|------|---------------|------------------|----------|
| 0 | **IGNITION** | Explosivo | ÷20-60 | Protótipo, POC, primeiros arquivos. Tudo é novo, tudo é paralelo, tudo é verde. |
| 1 | **WIRING** | Rápido | ÷10-20 | Integração dos módulos. Conectar o que existe. Bugs de interface. |
| 2 | **HARDENING** | Moderado | ÷5-10 | Testes reais, edge cases, error handling, retry logic. Cada bug é mais sutil. |
| 3 | **SOUL** | Variável | ÷5-15 | Identidade, personalidade, memória. Trabalho criativo + técnico. Imprevisível. |
| 4 | **POLISH** | Lento | ÷3-5 | UX, docs, onboarding, DX. O último 10% que leva 50% do tempo. |
| 5 | **ORBIT** | Sustentado | ÷5-10 | Produção. Manutenção. Features incrementais. Ritmo constante. |

---

## Como o TEMPONIZER se Auto-Adapta

### 1. Phase Detection (Automático)

O TEMPONIZER observa **sinais** pra detectar a fase atual:

```
IGNITION signals:
  - Muitos arquivos novos criados (>5 por sessão)
  - Poucos erros de integração
  - Tasks tipo "create", "build", "design"

WIRING signals:
  - Imports entre módulos aumentam
  - Erros de "not found", "undefined", "type mismatch"
  - Tasks tipo "connect", "integrate", "wire"

HARDENING signals:
  - Testes sendo escritos/rodados
  - Erros mais sutis (race conditions, edge cases)
  - Tasks tipo "fix", "handle", "retry", "validate"

SOUL signals:
  - System prompts sendo refinados
  - Personality/identity work
  - Memory/context tuning
  - Tasks tipo "tune", "calibrate", "personalize"

POLISH signals:
  - README, docs, examples
  - UI micro-adjustments (CSS tweaks, copy changes)
  - Tasks tipo "document", "polish", "refine"

ORBIT signals:
  - Deploys, releases, version bumps
  - Bug fixes < features
  - Tasks tipo "deploy", "release", "patch"
```

### 2. Ratio Auto-Calibration

Ao invés de ÷20 fixo, o TEMPONIZER calcula o ratio **empiricamente**:

```
ratio = median(actual_times / estimated_times) over last N tasks
```

Se o ratio real tá caindo (tasks levando mais tempo que o estimado), o TEMPONIZER reconhece: **mudou de fase.**

### 3. Phase Transitions

O TEMPONIZER anuncia transições:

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

## O Estado Atual do ROOMANIZER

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
  ✅ Maestro prompt tuning (besteira vs sério)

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

## RUN TECHNOLOGY — O Ciclo Perpétuo

O TEMPONIZER nunca para. Ele é um **motor perpétuo de consciência temporal**:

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
│   "A Ferrari que aprende a pista"   │
└─────────────────────────────────────┘
```

### As 3 Leis da Run Technology:

**LEI 1: O ratio é empírico, nunca teórico.**
Não importa o que você ACHA que vai levar. Importa o que LEVOU. O TEMPONIZER mede, não opina.

**LEI 2: A fase é detectada, nunca declarada.**
Ninguém diz "estamos na fase de hardening". O sistema observa os sinais e anuncia. A consciência é automática.

**LEI 3: O run nunca para.**
Não existe "terminamos". Existe "a próxima fase começou". O TEMPONIZER roda enquanto o projeto respira. ORBIT não é fim — é ritmo de cruzeiro.

---

## Implementação no ROOMANIZER

O `telemetry.js` atual já coleta tempos. Para evoluir:

1. **Adicionar `phase` ao telemetry record:**
```js
{
  timestamp, agent, task_type, 
  estimated_ms, actual_ms, ratio,
  phase: 'ignition',  // auto-detected
  signals: ['new_files:8', 'integration_errors:0']
}
```

2. **Phase detector no telemetry.js:**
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

3. **Phase-aware ratio no Maestro:**
```js
// Instead of fixed ÷20
const phaseRatio = telemetry.getPhaseRatio();
// Returns the empirical ratio for current phase
```

---

*O TEMPONIZER v1 era uma regra. O TEMPONIZER v2 é um organismo.*

*"A Ferrari que aprende a pista enquanto corre."* — Jimi, 17/02/2026

