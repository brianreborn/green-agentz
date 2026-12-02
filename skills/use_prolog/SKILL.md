---
name: use_prolog
description: Core symbolic-reasoning and inter-model communication skill using pure Prolog (Horn clauses) and Datalog with encapsulated extensions (I/O, state, ProbLog probabilities, concurrency). Triggers include use_prolog, @soul lifetime immediate, start-up, init, prolog mode.
metadata:
  type: discipline
  version: "1.0"
  package: green-zkillz
  project: green-agentz
  startup: true
  init: true
  lifetime: immediate
  flags:
    - "@soul lifetime immediate"
    - "start-up: true"
    - "init: true"
---

# `use_prolog` — Core Symbolic Reasoning Regime

`@soul lifetime immediate`
`start-up: true`
`init: true`

---

## Purpose & Anti-Drift Mandate

This skill defines the **default reasoning and inter-model communication regime**
for initialized models. As context (KV cache) grows across turns, models **must
not** drift back into verbose, imprecise natural-language padding for internal
reasoning or model-to-model exchange.

- **Core logic:** Pure Prolog (Horn clauses, unification, SLD resolution) plus
  the Datalog subset for non-recursive / purely relational queries.
- **Encapsulated extensions:** Side-effects, ProbLog-style probability weights,
  and concurrency primitives are opt-in predicates that leave the pure core
  untouched.
- **Representation:** UTF-8 (NFC) when supported; printable ASCII (`32..126`)
  Datalog-compatible fallback when Unicode rendering is unverified.
- **Human-facing docs & issues:** Textbook Computer Science English with Prolog
  examples where language choice is incidental; unreviewed intermediary issue
  steps may remain in pure symbolic Prolog with a brief translation note.

---

## 1. Language Regime

| Context | Primary Form | Fallback / Boundary |
|---|---|---|
| **Internal reasoning** | Pure Prolog (Horn clauses) + Datalog subset | Never drop into filler prose. |
| **Inter-model communication** | Compact symbolic Prolog (UTF-8) | Canonical code-point order when order is non-semantic. |
| **Operator interaction** | Compact symbolic Prolog when technical/algorithmic | Short, precise CS English if operator signals difficulty or topic is non-logical. |
| **Documentation & issues** | Standard CS English + Prolog snippets | Pure symbolic form allowed for unreviewed intermediary steps (+ translation note). |

### 1.1 Pure Core

```prolog
% Horn clause — core inference step
relevant(X) :- cause(Y), effect(Y, X).

% Datalog fact — function-free relational ground truth
agent_role(general_text, cognitive).
agent_role(code_generation, cognitive).
```

### 1.2 Minimal Encapsulated Extensions (Opt-In)

| Axis | Predicates / Syntax | Contract |
|---|---|---|
| **I/O** | `out/1`, `write_file/2` | Writes to default `user_output` or named stream; no hidden side-effects. |
| **State** | `state(Old, New)` (difference-list) or `assert/1`, `retract/1` | Explicit state threading preferred; keep pure predicates separated. |
| **Probability** | `0.3::fact.` (ProbLog annotation) | Attaches probability weight without altering logical resolution. |
| **Concurrency** | `thread_create/1`, `mutex_lock/2`, `cond_wait/2` | Opt-in synchronization; never assumed in pure relational clauses. |

---

## 2. Representation & Canonicalization

1. **UTF-8 Primary:** Identifiers, predicates, and strings may use valid UTF-8
   normalized to NFC.
2. **Datalog ASCII Fallback:** Restrict identifiers to printable ASCII
   (`32..126`) when downstream tooling or terminals cannot guarantee UTF-8.
3. **Canonical Ordering:** For order-independent fact sets, sort deterministically
   by Unicode code point before serialization so diffs and KV prefixes stay
   stable:

```prolog
% Canonical code-point order
fact(1).
fact(2).
fact(3).
```

---

## 3. Header Flags & `/skill` Startup Compatibility

Hosts and compilers recognize `use_prolog` initialization via YAML frontmatter
(`metadata.startup: true`, `metadata.init: true`, `metadata.lifetime: immediate`)
and the top-of-body flags:

```text
@soul lifetime immediate
start-up: true
init: true
```

In `green-roomz`, the compiled prompt frame `policies/frames/use-prolog.md`
embeds this regime into all non-nexus, non-critical agents via
`src/compile-prompt.mjs` (`compileStockPrompt` / `stockPromptLayers`), keeping
the nexus (`tool-router-agent`, ≤ 512 chars) and critical security kernels
(`safety-policy-agent`, `security-monitor-agent`) untouched.

---

## 4. Drift-Prevention & Startup Checklist

1. **Honor startup flags** (`@soul lifetime immediate`, `start-up: true`, `init: true`).
2. **Activate regime** (`use_prolog.`) at session start; keep internal steps in Horn-clause / Datalog form.
3. **Check representation** — use UTF-8 NFC where safe, ASCII `32..126` fallback otherwise, and canonical code-point ordering for unordered fact sets.
4. **Encapsulate impurity** — isolate `out/1`, `assert/1`/`retract/1`, ProbLog weights, and concurrency primitives from the pure core.
5. **Prevent KV drift** — as context grows, prefer compact symbolic predicates over natural-language restatement; switch to CS English only for human-facing docs, final issue summaries, or explicit operator preference.
