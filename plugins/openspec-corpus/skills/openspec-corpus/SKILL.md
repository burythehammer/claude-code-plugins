---
name: openspec-corpus
description: Document what an existing app does today as an OpenSpec corpus, one capability spec at a time, marking known gaps and flagging where its sources disagree.
argument-hint: "outline | <capability name>"
disable-model-invocation: true
---

A **corpus** is a snapshot of what the app does _today_, written as OpenSpec
capability specs in `openspec/specs/<capability>/spec.md`. It describes the app
as it is, as grounding for a redesign or a newcomer. Nothing in it is a
proposal.

Each run does one of two things. An argument of `outline` (or no corpus yet)
**charts the outline**. A capability's name **drafts that capability**. Draft
one capability per session: a spec takes a full session's reading.

## Chart the outline

1. Read the app's entry points, docs and glossary until you can name every
   area of behaviour a user or caller can see.
2. Split it into **capabilities** by behaviour, never by module, file or
   command. One command may feed several capabilities, and one capability may
   span several commands. Give these their own capabilities:
   - the domain model (the things the app manages and the rules between
     them), since every other capability cites it;
   - each integration axis that varies on its own (a tracker, a code host, a
     payment provider), as one backend-neutral capability whose backends are
     variants.
3. Under each capability, list its requirement titles. Each title is one
   sentence of behaviour: `An epic closes once nothing in it is open`.
4. Mark the core loop (what the app cannot ship without) to draft first, and
   the second tier after. Name what is left out of the corpus, and why.
5. Present the outline to the user and revise it until they approve it. Then
   save it where they say (a ticket, or a file on a throwaway branch). Never
   save it in `openspec/specs/`.

Done when the user has approved an outline that places every user-visible
behaviour in exactly one capability, or names it as left out.

## Draft a capability

1. Read the approved outline's entry for the capability, and every landed spec
   under `openspec/specs/`. Use the strongest existing spec as your model for
   shape and tone.
2. Read every source of the capability's behaviour: the docs or prompts that
   describe it _and_ the code that does it. Where two sources disagree, you
   have found a **flag**.
3. Search the issue tracker's open tickets for each requirement the app falls
   short of. A shortfall with an open ticket is a **known gap**. For a
   shortfall with no open ticket, tell the user and let them decide whether to
   file one. Never file it yourself.
4. Write `openspec/specs/<capability>/spec.md` by the rules and template below.
5. Check it, and fix it until every check passes:
   - `npx -y @fission-ai/openspec@2.2.0 validate <capability> --type spec --strict --no-interactive`
   - each requirement's body (header to first scenario) under 500 characters
   - the repo's own markdown linter, where it has one
6. Stop for the user's review. Commit, raise a PR or edit a tracker only when
   the user asks.

Done when the spec validates strictly and every requirement title in the
outline is covered, or its absence is explained to the user.

## Rules

- **Boundary, not mechanics.** A requirement states what a user or caller can
  observe: what is asked, shown, written or refused. It omits file names,
  function names, flags and internal state, unless they are the interface.
- **Variants, not forks.** Where backends differ, the requirement states the
  shared behaviour, and each difference is a scenario titled
  `Variant: <backend> ...`.
- **Cite, never restate.** Behaviour another capability owns gets a citation by
  name (`` `payments`' ``), never a copy. That covers its known gaps
  and flags too. The Purpose section names what each neighbour owns.
- **Known gap**: the app does not meet the requirement today. Write the
  requirement as the app _should_ behave, and add `**Known gap**:` with what
  falls short and the open ticket fixing it, plus its parent epic where the
  tracker has one.
- **Flag**: the sources disagree. Add `**Flag**:` naming both sides and where
  each is written, and pick neither.
- **Concrete scenarios.** Use real ids, real commands and quoted output lines.
  Each scenario is one case, in `WHEN` / `THEN` / `AND` bullets.
- **Normative words.** Every requirement body uses `SHALL` or `MUST`, which
  strict validation checks.

## Template

```markdown
# <capability> Specification

## Purpose

<What this capability covers, in a paragraph. Then what each neighbouring
capability owns, ending: "This capability cites them and does not restate
them.">

Two markers recur. **Known gap**: the tool does not meet the requirement today,
and the open epic or spec that repairs it is named. **Flag**: the docs and the
code disagree, and this draft does not pick a side.

## Requirements

### Requirement: <one sentence of behaviour>

<The rule, using SHALL, under 500 characters, with any Known gap or Flag.>

#### Scenario: <one case>

- **WHEN** <the trigger>
- **THEN** <what is observed>
- **AND** <more of it>

#### Scenario: Variant: <backend> <difference>

- **WHEN** <the trigger, on that backend>
- **THEN** <what differs>
```

Leave `openspec init` unrun: it installs OpenSpec's own agent skills into the
repo. The validator needs only `openspec/specs/`.
