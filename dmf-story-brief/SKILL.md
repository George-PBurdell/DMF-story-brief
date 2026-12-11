---
name: dmf-story-brief
description: "The daily DMF story run: reads the monthly topic slate, the ledger and the continuity file, pulls fresh sparks (the newest XKCD, rising LessWrong posts, a rotating wildcard source), writes three pitches in different story engines and forms that collide a topic, a spark and a due roster character, keeps the one with the most heat, builds a brief with a Frame block and five sections, hands it to dmf-story, saves the draft beside it, and logs the run in the ledger, which is the record of spent topics and sparks and the publishing queue. Use for the scheduled daily brief, for an off-cycle brief, or when the user asks for a DMF brief, a preview run or a brief on a named topic."
---

# DMF Story Brief

Turn the world's week into one DMF story. Each run reads fresh inputs (sparks
from outside sources, the monthly slate, the characters who are due and the
threads earlier stories left open), writes three pitches that collide them,
keeps the one with the most heat, writes a brief, hands it to `dmf-story`,
saves the brief and the draft, and logs the run.

Variety comes from what goes into each run and from three different engines
competing for it. The ledger measures the result; the monthly Review in
`writing-topic-generation` acts on what it measures. Until v5.0 seven gates
steered by subtraction and the route converged on one voice: seventeen
October drafts with one shape underneath, and one roster appearance among
them. `references/ledger.md` records what replaced each gate.

## Position in the pipeline

```
tracker-update -> writing-topic-generation (Slate) -> dmf-story-brief -> dmf-story
                                                         |    ^
                                       DMF_Brief_Ledger.md    intake sources
                                       DMF_Continuity.md
```

This skill reads the slate (or, until the first slate exists, the newest
forecast), the ledger, the continuity file and the intake sources. It writes
the brief, the draft, one ledger row and the continuity file. It never edits a
slate or a forecast and never opens the tracker workbook.

All files live in the **DMF working folder**: the folder the scheduled task
attaches, or, in a hand-run session, the path
`dmf-substack-publish/references/queue.md` records. No other file names a
path. Write the continuity file beside the ledger the run read.

## Style rules

`dmf-story`'s Style Rules section governs the brief and everything this skill
says in conversation.

## Reference files

| Steps | Load |
| --- | --- |
| 1, 3, 7, 13 | `references/ledger.md` |
| 1, 3, 13 | `references/continuity.md` |
| 2 | `references/intake.md` |
| 3, 4, 5 | `references/pitching.md` |
| 4, 9, 10 | `references/engines.md` |
| 6 | `references/thesis-derivation.md` |
| 7 | `dmf-story`'s `references/character-selection.md` |
| 8, 9, 10 | `references/story-shape.md` |
| 4 | `dmf-story`'s `references/forms.md`, the form table only |

## Procedure

### 1. Read state

Stage `DMF_Brief_Ledger.md`, `DMF_Continuity.md` and the newest
`DMF_Topic_Slate_<YYYYMMDD>.md` from the working folder. Until the first slate
exists, the newest `DMF_Topic_Forecast_<N>_<YYYYMMDD>.md` stands in and its
rows count as the Core lane. A ledger without a `## Runs (v6)` table, or
without its Family column, is migrated as `references/ledger.md` describes; a
missing continuity file is created as `references/continuity.md` describes.
Reconcile first: backfill any brief file that has no ledger row.

Hold for the run: the last ten rows, the last ten theses, the last 30 rows'
casts, spent topics and sparks, open threads, the arc switch and any open
arc, and the slate's Steer note. List the eligible slate rows. If none is left,
say so and pitch from sparks and the cast; the slate is regenerated monthly.

**A user-named topic** wins outright: log it `[override]`, skip steps 2 to 5,
pick the engine and form that fit it, and run steps 6 to 13. It still faces
the paraphrase gate. The user may name `cats`.

### 2. Intake

Pull sparks under `references/intake.md`: the newest XKCD if under ten days
old and unspent, up to three LessWrong posts from the last seven days, and the
day's wildcard, falling back once to the next. Record each with source, URL,
date and a one-sentence paraphrase. A failed or stale fetch never stops the
run.

### 3. Find who is due

From the ledger's Cast column and the continuity file, under
`references/pitching.md`: roster characters absent from the last 30 rows,
characters holding open threads, and those `casting-priority.md` names next in
line for promotion. With the arc switch on, note whether an episode is due or
overdue.

### 4. Pitch three

Under `references/pitching.md`, write three pitches that collide two or three
inputs: an eligible slate row, a spark, a due character or a thread. Each
names an engine (`references/engines.md`), a form (`dmf-story`'s `forms.md`),
a cast marked roster or original, a keyword, a one-sentence premise and its
edge: who will be uncomfortable, and why the story is right to make them so.
The three use different engines and different main sources, at least one leads
with a roster character, and a due arc episode is one of them.

### 5. Choose by heat

Score each pitch 1 to 5 on stakes, surprise, edge, specificity, cast fit and
freshness, one sentence per score in conversation, under
`references/pitching.md`. The highest total wins; a tie goes to the engine
used least recently. Say what the winner beat and why.

### 6. Thesis

Under `references/thesis-derivation.md`. `critique` and `antagonist` write a
mechanism (up to 40 words) and a claim, and pass their route test. Every other
engine writes a story question and a claim. Every claim is 25 words or fewer,
faces the paraphrase gate against the last ten theses by sentence and by
family, names who pays and what the protagonist must choose (the
choice-and-price test), and passes the inevitability test: name in
conversation one element of the story the thesis does not predict.

### 7. Cast

A roster character leading the pitch takes `character-selection.md`'s GATE 0
path for named roster characters: profile, GATE 3 continuity, GATE 4 miscast
warnings and continuity conflicts, GATE 5 anchor and voice. Other casts run
the flow as written. Cast one to three named characters within GATE 4's
ceiling, mark each **roster** or **original** with its anchor, and run the
names check in `references/ledger.md`. A character from the One-appearance
index is an original carrying its canon. Cats appear in automated runs as
supporting characters only (`references/pitching.md`).

### 8. Setting

Under `references/story-shape.md`: where the consequence lands, one sensory
fact and the constraint, written as facts. The future is the default; the
engine and the spark may call for the present or for no date at all.

### 9. Beats

Three to five, one sentence each, from the engine's template in
`references/engines.md`. A recognition happens in an act or an object, never
in a sentence of narrated insight.

### 10. Ending

From the engine's ending set, two sentences at most, caused by what the
characters did. The protagonist's last act may break the rule; note
`/outside` for the ledger when it does. Then re-read the claim: it must explain
the last act, and it is revised if the story found a better one.

### 11. Write the brief

Save as `DMF_Story_Brief_<topic-slug>_<YYYYMMDD>.md` in the working folder,
with a Frame block and the five sections in this order and nothing else:

```markdown
# DMF Story Brief — <Topic>
## Frame
Engine: <token> (standalone | arc R1, episode 2 of 4)
Form: <token>; <the layout in a few words, for non-prose forms>
Spark: <source>, "<title>", <date>, <url> | none
Arc: <R1-2/4> | none
Thread out: <one line, or none>
## Thesis
<Mechanism and claim, or story question and claim.>
## Characters
<Per character: roster or original, function in the conflict, the strength
that carries the thesis, the anchor detail.>
## Setting and atmosphere
<Where, when, the sensory fact, the constraint stated as a fact.>
## Plot beats
<Numbered, one sentence each.>
## Ending
<One or two sentences.>
```

**350 to 450 words**, headings excluded, with the Frame at 60 or fewer. Count
and report. Selection reasoning, the three pitches and their scores, the
casting trail and the unpredicted element stay in conversation.

Commit the brief, then confirm it with `ls` of that exact filename. If the
listing misses it, commit again and list again; do not move on without it.

### 12. Hand off and save the draft

Invoke `dmf-story` with the Frame and the five sections as its inputs and let
it draft in the same run; the marked Characters section sends it to its
pre-cast check. Report the keyword, engine, form, spark, cast and word count
first. `dmf-story` owns its Pre-Draft choices; record the person and tense it
states for the ledger's Voice column.

Save the draft it delivers, after its audit, as
`DMF_Story_<topic-slug>_<YYYYMMDD>.md` beside the brief (same slug and date),
story text only, since `dmf-substack-publish` builds the post body from it.
Commit it and confirm with `ls`. If no draft came back, save nothing; the row
logs as `briefed`.

### 13. Log the run

Append one Runs (v6) row and one verbatim thesis to `DMF_Brief_Ledger.md`
under `references/ledger.md`, Status `drafted` or `briefed`. Then update
`DMF_Continuity.md` under `references/continuity.md`: threads opened, touched,
closed or lapsed (written from the saved draft's ending), an arc seeded,
opened or advanced. Re-stage each file immediately before editing and pass its
`mtimeMs` as the commit guard; the ledger goes first. Deliver the brief and the
draft with `SendUserFile`. When a promotion candidate made a second
appearance, say so in the report; the roster edit is a `dmf-story` release.

## Preview runs

When the request says **preview**, run steps 1 to 12 and skip step 13. Save
the brief and draft in a `_preview/` subfolder of the working folder and send
them with `SendUserFile`; write nothing to the ledger or the continuity file.
A preview brief at the folder's root would be backfilled as a real row by the
next run, so it never goes there. Report the three pitches and their scores in
full, so the editor can compare them with what the run chose.

## Invariants

- **Read-only on the tracker**; never edits a slate or a forecast.
- **Nothing is logged before it is on disk.** The brief, and the draft when
  there is one, are committed and confirmed with `ls` before the ledger row.
- **One ledger row per brief**, off-cycle and user-named briefs included; one
  story per run.
- **`cats` is never the keyword of an automated run**, and is reachable only by
  the user naming it. Cats may join automated casts as supporting characters.
  `foom` is eligible like any other keyword, as often as the slate offers it.
- **A failed fetch never stops a run.** With no sparks, pitch from the slate
  and the cast, and say so.
- **Sparks are paraphrased.** The brief quotes nothing beyond a source's
  title, another writer's fiction is never a spark, and real people stay
  offstage (`references/intake.md`).
- **The thesis is no paraphrase** of the last ten, by sentence or by family.
- **The brief holds the Frame and the five sections and nothing else**, with no
  story prose.
- **The cast comes from the gates and the due list**, never from intuition.

## Version control and maintenance

This skill is versioned. The current version is **v7.0**, recorded on the first
line of `VERSION` in the root directory; the history is `CHANGELOG.md`, also in
the root. On any modification, bump one whole number and add a `CHANGELOG.md`
entry with the version, the date, what changed and why; a bump with no entry is
an incomplete change. **SKILL.md has a hard ceiling of 250 lines**, and anything
past it moves to a `references/` file. `dmf-story`'s pre-cast check reads this
skill's Characters format and its Inputs read the Frame block; change either
only in a release that updates `dmf-story`. The slate's row format is read at
step 1; change it only with `writing-topic-generation`'s `slate.md`.
