---
name: design-doc
description: >-
  Structured big-feature design workflow adapted from the Elephant-Goldfish
  Model: brainstorm concepts brief, section-by-section design doc, and
  fresh-context Goldfish review with explicit checkpoint questions between
  stages.
disable-model-invocation: true
license: Apache-2.0
---

# Design Doc

<!-- Adapted from google/elephant-goldfish-model (Apache-2.0) for cross-platform use in Claude Code and Antigravity. -->

Build a rigorous design document for a large or multi-component feature before writing code. Balance high-context design construction (**Elephant**) with zero-context, read-only critique (**Goldfish**).

## Checkpoint Gate Rule

At the end of **every** stage and section, pause and ask the user what to do next using the harness's interactive question tool (`ask_question` in Antigravity, `AskUserQuestion` in Claude Code; fall back to a numbered prompt only if no question tool exists). Never skip ahead to the next stage or start implementing until the user explicitly chooses to proceed.

## Stage 1: Brainstorm & Concepts Brief

1. Read the relevant codebase files first so you do not ask the user for facts already on disk.
2. Drill into the problem statement, constraints, edge cases, and non-goals with crisp clarifying questions (using the question tool, recommendation first).
3. Produce a concise **Concepts Brief** covering:
   - **Problem & Context:** what is broken or missing and why now.
   - **Goals vs. Non-Goals:** explicit scope boundary.
   - **Key Decisions & Open Risks:** settled choices and unknowns to validate.
4. **Gate:** Ask the user via the question tool:
   - Proceed to Stage 2 (Draft Design Doc) *(Recommended)*
   - Run a Goldfish critique on this Concepts Brief first
   - Revise the Concepts Brief

## Stage 2: Section-by-Section Design Doc

Save the design doc to a sensible location (match the repo's docs convention, or an artifact/scratch path if the user prefers keeping it out of git). Draft **one section at a time**, pausing with the question tool (*Approve & continue / Revise this section / Run Goldfish review now*) after each:

1. **Overview, Problem & Goals / Non-Goals** — concise summary, success criteria, explicit scope boundaries.
2. **Technical Plan** — architecture, data models/schemas, interfaces/contracts, failure modes, and security/performance considerations.
3. **Implementation Plan** — ordered, verifiable milestones/steps, migration/rollout safety, and verification strategy.

Do **not** add an Alternatives section. Keep every section concrete and grounded in actual file paths and symbols from the repo.

## Stage 3: Goldfish Fresh-Eyes Review

Before finalizing the doc (or whenever the user picks Goldfish review at a gate):

1. Read [references/goldfish-lenses.md](references/goldfish-lenses.md) for the exact reviewer briefs.
2. Spawn **2 read-only subagents in parallel** with **fresh, zero-history context windows** (do not pass your conversation history—pass only the design doc path/content and repo root):
   - **Design Critic Goldfish** — hunts flawed assumptions, scaling/security/failure risks, and unstated constraints.
   - **Readiness & Comprehension Goldfish** — checks clarity for a newcomer, missing contracts/edge cases, and whether an engineer can implement straight from the doc without guessing.
3. Synthesize findings into one clean list tagged `[Blocker | Major | Nit]` with section/line references. Verify each claim against the codebase before proposing a fix.
4. **Gate:** Present the verified findings and ask via the question tool:
   - Apply proposed fixes for Blockers & Majors *(Recommended)*
   - Discuss / select specific findings to address
   - Accept doc as-is and finish

After applying approved fixes, ask via the question tool whether to run one final Goldfish check or mark the design doc ready for implementation.
