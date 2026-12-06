# Architecture

**Status: design, in development.** This document describes the target architecture. Sections are
updated as each part is built.

## 1. Goal

Keep the learner doing the thinking while giving support that adapts to each learner. The single-agent
Minimalist relies on one prompt to follow the task, run the dialogue, judge progress and respect its own
rules. Splitting those responsibilities lets each be built with the right tool (an LLM where judgement is
needed, plain code where correctness is needed), tested on its own, and audited.

## 2. Design principles

1. **The learner owns the content.** No agent writes ideas, themes or the synthesis for the learner.
   The Artefact agent only reuses the learner's own words, and the learner confirms every map change.
2. **Deterministic where correctness matters.** Quote checking, move-rule checks and state updates are
   plain code, not LLM judgements.
3. **Every decision is logged with its evidence.** Why the step changed, why a draft was rejected, which
   passages were used: all of it is stored with the session, for research and for accountability.
4. **One job per agent.** Each agent has a narrow input and output, so it can be tested and replaced
   alone.
5. **Model-agnostic.** Agents call models through one interface, so providers can be swapped and compared.

## 3. Components

```mermaid
flowchart TB
    U[Learner message or concept-map action] --> O[Orchestrator]
    O <--> S[(Shared session state<br/>step · concept map · learner model<br/>dialogue · evidence · audit log)]
    O --> R[Retrieval and Evidence agent]
    O --> C[Competence Assessment agent]
    O --> T[Dialogic Tutor agent]
    O --> G[Guardrail agent]
    O --> A[Artefact agent]
    R --> V[(Vector store<br/>learner's sources)]
    T -.draft reply.-> G
    G -.pass / revise.-> T
    A -.proposed map entries.-> U
```

### Shared session state
The single source of truth for a session. Only the Orchestrator writes to it, after each agent returns.

| Field | Holds |
| --- | --- |
| `step` | Current task step (1 to 10, from the Minimalist-S3 task steps) |
| `concept_map` | Ideas and quotes (Selecting), macro-themes (Organising), super-theme (Constructing), with evidence status |
| `learner_model` | Per-step competence estimate and the evidence behind it |
| `dialogue` | Messages with their discourse-move annotations |
| `audit_log` | Every agent call: inputs, outputs, decision, timing |

### Agents

**Retrieval and Evidence.** Embeds the learner's sources, retrieves passages for each turn (with priority
for sources the learner names) and flags off-topic messages. Verifies quotes by exact, then fuzzy,
string matching. Ported from Minimalist-RAG.

**Competence Assessment.** After each learner turn, estimates progress on the current step from the
dialogue and the concept map, and records the evidence (for example, "two ideas with verified quotes from
three sources"). It decides one of: stay, advance, revisit an earlier step, or check readiness when the
learner jumps ahead. This replaces the single-agent design's reliance on the model remembering to write a
step marker.

**Dialogic Tutor.** Writes the reply from the Minimalist-S3 Discourse Architecture: IRF exchanges,
annotated moves (PE, I, F-I, F-A, F-In, F-E, F-Ex, F-SR, EE, DE) and the move rules. It receives the step
decision and the passages; it does not decide progress itself.

**Guardrail.** Checks every draft before the learner sees it:
- rule checks in code: at most three moves, Initiating Move alone, one Follow-up per response, closing
  open question, no long spans copied from sources;
- judgement checks with an LLM: non-evaluative acknowledgement, no answer-giving.

A failed draft goes back to the Tutor with the reasons, up to a set number of revisions, and every
rejection is logged.

**Artefact.** When the learner states an idea or picks a quote in the dialogue, proposes a concept-map
entry using their exact wording. The learner accepts, edits or rejects it; nothing is added without
confirmation.

**Orchestrator.** Runs the turn as a fixed graph (planned implementation: LangGraph), handles retries and
failures, and writes all results to the shared state.

## 4. One turn

```mermaid
sequenceDiagram
    participant L as Learner
    participant O as Orchestrator
    participant R as Retrieval & Evidence
    participant C as Competence Assessment
    participant T as Dialogic Tutor
    participant G as Guardrail
    participant A as Artefact
    L->>O: message
    O->>R: retrieve passages, off-topic check
    R-->>O: passages, flags
    O->>C: dialogue + map + passages
    C-->>O: step decision + evidence
    O->>T: step decision + passages + state
    T-->>G: draft reply
    G-->>T: revise (with reasons), if a check fails
    G-->>O: approved reply
    O->>A: learner's latest statements
    A-->>L: proposed map entries (to confirm)
    O-->>L: reply
```

## 5. Evaluation plan

Compare single-agent Minimalist-RAG with this system on the same scripted learners and readings:

- **Design adherence:** move-rule compliance, open questions, non-evaluative acknowledgement, no source
  leakage (the same checks as Minimalist-RAG).
- **Step tracking:** agreement between the Competence Assessment agent's step decisions and human coding
  of the same transcripts.
- **Artefact fidelity:** share of proposed map entries that use the learner's own wording.
- **Cost and latency:** model calls, tokens and response time per turn, since multi-agent designs trade
  quality for cost.

## 6. Relationship to the thesis

This project implements a future direction proposed in the thesis *Augmenting Discourse Synthesis through
Scaffolding with Dialogic AI Assistants* (University of Technology Sydney): distributing the scaffolding
across coordinated agents, including competence assessment to set pacing and an artefact agent for the
concept map.
