# Learning Record Format

Learning records live in `./learning-records/` and use sequential numbering: `0001-slug.md`, `0002-slug.md`, etc. Create the directory lazily — only when the first record is written.

They are the teaching equivalent of ADRs: they capture non-obvious lessons, key insights, and stated prior knowledge that will steer future sessions. They are used to calculate the zone of proximal development.

## Template

```md
# {Short title of what was learned or established}

`{YYYY-MM-DD}`

{1-3 sentences: what was learned (or what prior knowledge was established), and why it matters for future sessions.}
```

That is the whole format. A learning record can be a single paragraph plus a date. The value is recording _that_ this is now known and _why_ it changes what to teach next — not in filling out sections.

**The date is not decoration.** It is the only thing in the workspace that makes spacing executable: without it, "distribute practice over time" has no notion of time, and quietly degrades into "revisit whatever came up last". Records are read oldest-first at the start of a session precisely because the date is there. One line, and it buys the retention half of the method.

## Optional sections

Only include these when they add genuine value. Most records won't need them.

- **Status** frontmatter (`active | superseded by LR-NNNN`) — useful when an earlier understanding turns out to be wrong and is replaced.
- **Evidence** — how the user demonstrated the understanding (a question answered, an exercise completed, prior experience cited). Useful when the claim might be revisited.
- **Implications** — what this unlocks or rules out for future sessions. Worth recording when non-obvious.

## Numbering

Scan `./learning-records/` for the highest existing number and increment by one.

## When to write a learning record

Write one when any of these is true:

1. **The user demonstrated genuine understanding of something non-trivial** — not just exposure, but evidence they can use the concept correctly. This sets a new floor for what to teach next.
2. **The user disclosed prior knowledge** — "I already know X." Record it, with the _depth_ claimed, as **Claimed** rather than Demonstrated (see below), so future sessions know both what was asserted and that it has not yet been tested.
3. **A misconception was corrected** — the user previously believed something wrong and now sees why. These are high-value: they predict future stumbling blocks for related topics.
4. **The mission shifted in response to learning** — the user discovered they cared about something different than they thought. Cross-link to [[MISSION.md]] and update it.

### What does _not_ qualify

- Material that was merely covered. Coverage is not learning. Wait for evidence.
- Anything already captured tersely in [[GLOSSARY.md]] as a term definition. Don't duplicate.
- Session-by-session activity logs. Learning records are not a journal — they are decision-grade insights.

## What closes a concept

"Coverage is not learning" is unenforceable without saying what _is_. A concept leaves the open set **iff exactly one** of these holds. They sit on two axes.

**Axis 1 — the user now knows it (evidence required):**

1. **Demonstrated** — recalled unprompted, or used correctly on a case they had not seen. Record the evidence, not the impression.
2. **Dissolved** — the concept turned out not to exist as framed, or rested on a false assumption now corrected. What to teach next changed; say how.

**Axis 2 — proceeding without it (a named consequence required):**

3. **Deferred** — explicitly not now. **Removes** it from the near-term plan. Name what it blocks and when it comes back.
4. **Accepted-gap** — proceeding knowing it is missing. **Keeps** it in play, eyes open. Name what will be shakier because of it.

Deferred and Accepted-gap are the pair a careless method merges. They differ by effect on the plan: defer removes the topic, accept keeps it as known-weak ground you will have to walk on.

**And two states that do _not_ close anything:**

5. **Claimed** — the learner says they already know it. Record the claim and the _depth_ they claimed, because it is real information and it changes what you probe first. It is **not** evidence: Iron Rule 1 says recall decides, and a self-report is not a recall. Ask one boundary question or one novel application, then promote **only the part they demonstrate** and leave the rest claimed. A claim is usually accurate about the centre of a topic and optimistic at its edges, about version-specific behaviour, and about knowledge that has quietly decayed — and the edge is exactly where you were about to build.

   Do not use this as licence to march a competent learner through basics. The probe is small, aimed at the boundary, and the normal outcome is that most of the claim is promoted in one question and the lesson shrinks or dissolves.

6. **Unverifiable here** — it cannot be settled at a desk. Some understanding only shows up in real-world contact: whether a technique holds under pressure, whether a judgement call is sound, whether a skill survives an audience. Mark it, name the probe that _would_ settle it (try it for real, take it to the community, revisit after N sessions), and leave the concept **open**.

This state exists because the four above are all decisions, and an agent with only decisions available will round an unsettled concept up to Demonstrated. That is guessing wearing a taxonomy. A marked unknown is worth more than a confident wrong entry, because the confident entry silently becomes the floor for everything taught next.

Anything else is **none of these**. In particular, a session that went well is not evidence, and "that makes sense" is acknowledgement rather than understanding — the reliable test is whether it survives a question they have not already been asked.

| What happened | Closed? | Your move |
|---|---|---|
| Nodded along, said it was clear | No | Ask for it back in their own words, applied to a case you have not shown them |
| Answered correctly, immediately after being told | No | Fluency, not storage. Re-test it next session before recording anything |
| Recalled it unprompted a session later | Yes (Demonstrated) | Record it with the evidence; raise the floor |
| "I already know this from {prior experience}" | No — **Claimed** | Record the claim and its depth, ask one boundary question, promote only what is demonstrated |
| "I was wrong about how that works, it's actually…" | Yes (Dissolved) | High value. Record what the misconception predicted elsewhere |
| "Skip it, I don't need it for the mission" | Deferred | Name what it blocks; note when it returns |
| "Move on, I'll be shaky there" | Accepted-gap | Name what gets harder; expect to pay for it later |
| Correct in principle, never done for real | Unverifiable here | Name the probe — do it in the world, then record |
| "I'll get to it eventually" | No | Not a decision. Leave it open and bring it back |

## Supersession

When a later record contradicts an earlier one (the user's understanding deepened or corrected), mark the old record `Status: superseded by LR-NNNN` rather than deleting it. The history of how understanding evolved is itself useful signal.

**A record falsified by retrieval is superseded too, and it is the important case.** When something a record claims was Demonstrated does not come back — see the retrieval grades in [SKILL.md](./SKILL.md) — the record was wrong or the knowledge decayed, and either way it has been acting as a floor that was not there. Mark it `Status: falsified by LR-NNNN (retrieval, YYYY-MM-DD)`, write the new record with what actually came back, and reopen the concept.

Do not quietly leave it standing. Re-teaching feels like lost ground, which is exactly why this gets skipped — and every lesson built on that floor inherits the error. The learner is the witness; when the record and the learner disagree, the record is what is wrong.
