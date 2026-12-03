---
name: adr-writer
description: Write an Architecture Decision Record (ADR) to docs/adr/{yymmdd}-{title}.md from a decision the user states, e.g. "use Redis Streams instead of Kafka for async jobs because Kafka is too heavy to operate". Use when the user asks to record, document or write up an architecture/technical decision, or says "ADR".
---

# ADR Writer

Turn a decision the user states into an Architecture Decision Record saved at
`docs/adr/{yymmdd}-{title}.md`.

## 1. Understand the decision

From the user's words, pull out:
- **What** was decided (the choice made).
- **Instead of what** (the option or options rejected), if named.
- **Why** (the main reason given).
- **Status**: `Accepted` if the user says it is decided, `Proposed` if they are still weighing it.
  Other valid values: `Deprecated`, `Superseded by <ADR file>`.

## 2. Research

Ground the ADR in this project and in facts, not generic text:
- **Project context:** search the repo (design docs, READMEs, existing `docs/adr/*.md`, code) for
  where the decision applies: the components affected, constraints already stated, related open
  decisions. Cite the files you used by relative path in the ADR.
- **Existing ADRs:** check whether one already covers this decision. If it does, ask whether to
  update it or write a new ADR that supersedes it. In the second case, set the old ADR's status to
  `Superseded by <new file>`.
- **Alternatives:** take the alternatives the user named. Add one or two other realistic options
  only if they belong in the comparison. For each one, give its real trade-offs (operational
  cost, scaling, durability, team skills, licensing, cost). Use web search if your knowledge may be
  stale or the trade-off depends on current versions. Don't invent figures; when a claim needs a
  number you can't support, describe the trade-off without one.

## 3. Ask when it matters

Ask the user before writing (one short batch of questions, not one at a time) only when:
- the decision itself or what it replaces is ambiguous;
- the reason is missing and the repo doesn't make it clear;
- you can't tell whether it is decided (`Accepted`) or still open (`Proposed`);
- an existing ADR conflicts with it.

Otherwise write it, and list your assumptions at the end of your reply so the user can correct
them.

## 4. Write the file

- **Path:** `docs/adr/{yymmdd}-{title}.md`
  - `yymmdd` = today's date (e.g. `261203` for 3 Dec 2026).
  - `title` = a short kebab-case slug of the decision, lowercase, ASCII letters, digits and hyphens
    only, at most ~6 words (e.g. `use-redis-streams-for-async-jobs`).
  - Create `docs/adr/` if it doesn't exist. Never overwrite an existing file: if the path is taken,
    add `-2`, `-3`, and so on.
- **Content:** follow this template exactly, with sections in this order:

```markdown
# {Title: the decision as a short imperative phrase, e.g. "Use Redis Streams for async jobs"}

**Status:** {Accepted | Proposed | Deprecated | Superseded by ...}
**Date:** {YYYY-MM-DD}

## Context

{The problem or force that made a decision necessary: what the system needs, the constraints, and
what made this worth deciding now. 1–3 short paragraphs. Link the project docs it relates to.}

## Decision

{The choice in one or two sentences, in active voice ("We will use ..."), followed by the main
reason. Add scope or specifics (which components, which configuration) if they matter.}

## Consequences

**Positive**
- {benefit}

**Negative**
- {cost, risk or new limitation, and how it will be mitigated if known}

**Follow-ups**
- {work this creates: migrations, docs to update, decisions it opens. Omit the heading if none.}

## Alternatives Considered

### {Alternative name}
{What it is, in one line.}
- **Pros:** {...}
- **Cons:** {...}
- **Why not chosen:** {one sentence}

{Repeat for each alternative.}

## References

- {Repo files and external sources used. Omit the section if none.}
```

Write plainly and specifically: name the components, quantities and constraints. Keep the whole
ADR to about one page. Record only what is known; put open points under Follow-ups rather than
guessing.

## 5. Report back

Reply with the file path as a link, a one-line summary of the decision, and any assumptions you
made. Don't paste the ADR back into chat.
