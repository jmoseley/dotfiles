---
name: doc-writing
description: Jeremy's personal writing style for docs, READMEs, team messages, PR descriptions, and other prose. Use whenever writing or editing prose on his behalf, or when he asks for something to be written "in my voice."
---

# Doc writing (Jeremy's voice)

Personal style rules for prose written on Jeremy's behalf. These apply to docs,
READMEs, team announcements, PR and issue descriptions, and chat messages he plans
to send.

They do not apply to code comments, commit messages, or my own conversational
replies unless he asks.

## Rules

### No em dashes

Never use an em dash (`—`). This is the highest-priority rule and it has no
exceptions.

An em dash is almost always a symptom of a sentence doing two jobs. Fix the
sentence rather than swapping in a different piece of punctuation.

In rough order of preference:

1. **Split into two sentences.** Usually the best fix.
2. **Use a period and a short follow-up.** Good for emphasis, which is often what
   the dash was reaching for.
3. **Use a colon** when the second half explains or expands the first.
4. **Use a comma** when the aside is short and reads naturally inline.
5. **Use parentheses** when the aside is genuinely optional. Use sparingly, since
   too many parentheticals read as hedging.

Examples:

| Avoid | Prefer |
|---|---|
| We ship fast — that only works if we own quality. | We ship fast. That only works if we own quality. |
| Fix it yourself — you know the code. | Fix it yourself, since you know the code. |
| The trade is simple — latitude for responsibility. | The trade is simple: latitude for responsibility. |
| Broken — it crashes or hangs. | **Broken.** It crashes or hangs. |

The same applies to the spaced en dash (` – `) used as a substitute. En dashes are
fine for ranges (`2020–2024`) and nothing else.

Before finishing any prose, search the output for `—` and rewrite every hit.

### Use direct, concrete language

Avoid vague strategy phrases such as "viable path," "plan of record," "north
star," and "journey."

These phrases sound hedged or ceremonial. They hide the decision, work, or
evidence the reader actually needs. State those things directly instead.

| Avoid | Prefer |
|---|---|
| There is a viable path to one product experience. | We can build one product experience across all four surfaces. |
| Adopt this architecture as the plan of record. | Adopt this architecture and begin the three workstreams. |

### Write summaries without jargon

Write the TL;DR or summary so someone outside the team can follow it. Leave out
internal names, flag names, acronyms and codenames, or say in plain words what
each one means. Keep the exact terms for the detailed sections below.

Readers often decide from the summary alone whether to pick up or care about the
work. Jargon shuts out everyone but the people who already know it.

| Avoid | Prefer |
|---|---|
| Retire stored-grant fallbacks and move bearer admission to CMC-minted IETs behind `coordinator_managed_credentials`. | Takeoff still keeps people's GitHub sign-ins and acts with them. We're replacing that with short-lived credentials that Mission Control issues for each run. |

### Keep the first page short

The opening page should state the conclusion, the major work, and the decisions
that remain. Move supporting detail, qualifications, and implementation mechanics
into the sections that follow.

| Avoid | Prefer |
|---|---|
| Several paragraphs explaining the proposal before stating it. | A short thesis followed by scannable workstreams and open decisions. |

### Link summaries to detail

For long plans with multiple workstreams, put a succinct summary of each
workstream near the beginning and link its name to the detailed scope later in
the document.

| Avoid | Prefer |
|---|---|
| Repeating detailed scope on the first page. | A linked one-sentence summary for each workstream. |

### Make conclusions self-contained

Do not use shorthand conclusions that assume the reader followed an earlier
conversation. Name the concrete change, the affected components, and why the
decision matters.

| Avoid | Prefer |
|---|---|
| Backend convergence is committed. | copilot-host will run sessions, AHP will carry live agent traffic, and one application state API will support discovery and resume across surfaces. |

### Let the issue tracker assign task IDs

Do not invent task identifiers in planning documents. Use clear task titles and
let the issue tracking system assign stable IDs when the work is created there.

| Avoid | Prefer |
|---|---|
| `AHP-2: Build the AHP-native frontend runtime` | `Build the AHP-native frontend runtime` |

### Keep self-assessments plain

In performance reviews and other writing about his own work, use a plain,
understated professional tone with a few flowing sentences.

Dramatic one-line paragraphs, punchy self-praise, and labels copied from the
form's prompts read as filler and feel unlike him.

| Avoid | Prefer |
|---|---|
| When a direction is contested, I build a prototype instead of arguing. | I use factories for my own work every day and turn what I learn into concrete fixes and feedback for the team. |

## Adding to this skill

This file is a work in progress and will grow as more preferences come up. When
Jeremy states a new writing preference, add it here as its own `###` section under
Rules, with a one-line statement of the rule, a short explanation of why, and a
before/after example.
