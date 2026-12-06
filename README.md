# Multi-agent Minimalist

**Status: in development.** This repository holds the architecture and, as it is built, the code for a
multi-agent version of Minimalist, the dialogic AI assistant from my PhD research at the University of
Technology Sydney.

Minimalist helps students and researchers synthesise ideas across several sources. It asks questions
instead of writing for them, so the thinking stays with the learner. In the single-agent version, one
system prompt does everything: it follows the task, manages the dialogue, judges progress and tracks the
concept map. This project splits those jobs across specialised agents, so each one can be designed,
tested and improved on its own.

## Why multi-agent

| Limitation of the single-agent design | Multi-agent answer |
| --- | --- |
| The model decides for itself when a student has finished a step, and can forget to | A **Competence Assessment agent** judges progress from evidence and sets the pace |
| Rules such as "at most three moves" and "never give the answer" are only requests in a prompt | A **Guardrail agent** checks every draft reply before the student sees it |
| The concept map is filled in by hand, outside the dialogue | An **Artefact agent** proposes map entries using only the student's own words, for the student to confirm |
| Retrieval and quote checking are bolted onto one prompt | A **Retrieval and Evidence agent** grounds questions in the student's sources and verifies quotes |

## The agents

| Agent | Job | Uses an LLM? |
| --- | --- | --- |
| **Orchestrator** | Runs each turn: calls the agents in order and keeps the shared session state | No |
| **Dialogic Tutor** | Writes the reply using Minimalist's Discourse Architecture (IRF exchanges, move rules) | Yes |
| **Competence Assessment** | Estimates how far the student has got on each task step; decides when to move on or revisit | Yes, with logged evidence |
| **Artefact** | Turns ideas the student has stated into proposed concept-map entries, in their own words | Yes, constrained to the student's wording |
| **Retrieval and Evidence** | Finds relevant passages in the student's sources; checks quotes word for word | Retrieval yes, quote checking no |
| **Guardrail** | Checks each draft reply against the design rules; sends it back for revision if it fails | Rule checks no; judgement checks yes |

Full design, diagrams and the turn-by-turn flow: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Builds on

- **[Minimalist-RAG](https://github.com/Forooq-Zarrabi/minimalist-rag)**: the single-agent version, with
  retrieval, the evidence checker, the original study prompts, evaluation scripts, tests and CI. Its
  modules become the starting point for several agents here.
- **Functional Prompt Engineering**: the prompt architecture from my thesis, which already separates Task
  Steps, Discourse Architecture and Adaptive Guidance. Each module is a natural seam for an agent.

## Roadmap

- [x] Architecture design and documentation
- [ ] Shared session state and orchestrator
- [ ] Retrieval and Evidence agent (ported from Minimalist-RAG)
- [ ] Dialogic Tutor agent (Minimalist-S3 prompt)
- [ ] Guardrail agent with automatic revision
- [ ] Competence Assessment agent
- [ ] Artefact agent with student confirmation
- [ ] Evaluation: single-agent vs multi-agent on the same scripted students
- [ ] Tests, CI and an interactive demo

---
Foroogh Baradaran Zarrabi · School of Computer Science, University of Technology Sydney
