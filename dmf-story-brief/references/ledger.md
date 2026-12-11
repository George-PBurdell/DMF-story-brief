# The Brief Ledger

`DMF_Brief_Ledger.md` is `dmf-story-brief`'s record of every run and the DMF
publishing queue. It records **which** topics and sparks are spent, **how**
each story was made (engine, form, cast, voice, place), so the freshness score
and the monthly Review can read them, and **where each story stands** on its
way to publication.

**Governing rule: a field no step reads is dead weight.** Every column below
exists because a numbered step, the queue or the Review consumes it.

## Where it lives

In the DMF working folder, beside the slate, the forecasts and
`DMF_Continuity.md`. Not in the tracker workbook, which this skill never
opens; not in a slate or forecast, which are regenerated monthly; not in this
skill's `references/`, which is a read-only synced cache.

**The ledger is the only record of spending.** No run edits a slate or a
forecast. Strikethroughs and `Spent:` lines older runs left in forecasts are
history.

## Format

The file holds, in order: a short preamble, `## Runs (v3–v5, frozen)`,
`## Runs (v6)`, `## Theses`, and any older sections (history, read by
nothing).

### Migration (the first v6.0 run)

When the file has a `## Runs` heading and no `## Runs (v6)`:

1. Rename `## Runs` to `## Runs (v3–v5, frozen)`. Its rows keep their nine
   columns and their Status cells stay live.
2. Insert `## Runs (v6)` and its header row directly below the frozen table,
   above `## Theses`.
3. Replace the preamble with one line: "Run record and publishing queue for
   `dmf-story-brief`; schema in that skill's `references/ledger.md`."

### Runs (v6)

| # | Column | Values | Read by |
| --- | --- | --- | --- |
| 1 | Date | `YYYY-MM-DD` | Spent topics; spark windows; lapses |
| 2 | Topic | `#12 grid storage` (a slate row); `[spark] Reward Hacking` (no slate row); `[override] cats`; `[off-cycle] …` | Spent topics; the keyword |
| 3 | Engine | A token from `engines.md` | Freshness; Review |
| 4 | Form | A token from `dmf-story`'s `forms.md` | Freshness; Review |
| 5 | Cast | `Claude (roster, protagonist); Vera (roster, rival)`; unnamed figures left out | Due list; names check; freshness; Review |
| 6 | Spark | The spark's URL, or `-` | Spent sparks; Review |
| 7 | Arc | `R1-2/4`, or `-` | Arc cadence; publish order |
| 8 | Brief | The brief's filename | Reconciliation; the queue |
| 9 | Status | `briefed` / `drafted` / `scheduled YYYY-MM-DD` / `published` / `unrecoverable` | The queue; archiving |
| 10 | Lens | A lens for `critique` and `antagonist`, or `-` | Review |
| 11 | Ending | An ending token from `engines.md`, with `/outside` appended when the last act breaks the rule | Freshness; Review |
| 12 | Voice | Person and tense from `dmf-story`'s Pre-Draft line: `1st present` | Freshness; Review |
| 13 | Place | Region and year: `Dayton OH 2039` | Freshness; Review |
| 14 | Family | The claim's thesis family, below: `proxy`, or one word for another hinge | Freshness; Review |

### Family

One question classifies every claim, asked of the claim's hinge alone (its
lens, engine and topic play no part): **does the claim turn on a measure, test, score,
rule, form, certification or criterion diverging from the thing it stands
for?** Yes is `proxy`. This is Goodhart's law and its relatives, and it was the
default of the first 64 theses. When in doubt, `proxy`: a label that can be
argued away is the one the column exists to catch.

Any other claim takes one lowercase word for its hinge: `incentive`, `scale`,
`consent`, `power`, `inheritance`, `attachment`, `loyalty`, `survival`,
`belief`, or a new word when none fits. Only `proxy` is read by a rule; the
rest feed the Review.

**Migration (the first v7.0 run).** When the Runs (v6) header ends at Place,
append a `Family` header cell and its separator, then a Family cell to every
existing v6 row, classified from that row's verbatim thesis in `## Theses` (matched by date,
in order where a date holds two).
The new column sits last, so Brief and Status stay at `$9` and `$10`. The
frozen table gains no column; the Review classifies its rows from their
theses when it needs them.

No cell may contain a `|`. With the leading pipe, `awk -F'|'` reads Brief as
`$9` and Status as `$10` in **both** tables, so `dmf-substack-publish`'s queue
commands run unchanged. The frozen table's columns are Date, Rank / topic,
Lens, Protagonist function, When, Ending, Mach, Brief, Status.

### Spent topics

- **Slate row.** A slate row is spent when a row in either table dated on or
  after the slate's date (the `YYYYMMDD` in its filename) logs **its number
  and its tag** in the Topic column. Numbers are compared because a slate may
  list one tag in several rows, each with its own seed: `foom` usually holds
  several, and each is spent separately, so one slate can carry several
  automated `foom` stories.
- **Forecast fallback**, until the first slate exists. A forecast row is spent
  when a row dated on or after the forecast's date logs the same tag, compared
  case-insensitively, ignoring bold, backticks, rank and any `[override]` or
  `[off-cycle]` prefix. A house tag the forecast's slot math gives several
  slots (the 2 Nov 2026 forecast gives `foom` three) stays eligible until that
  many rows have logged it.
- **`[spark]` rows** spend no slate or forecast row.
- **`cats`** is never eligible for an automated run (the slate carries no
  `cats` row; a forecast's `cats` row is skipped). The editor may name it.

### Spent sparks

A spark is spent when its URL sits in the Spark column of a Runs (v6) row
dated within the last 60 days.

### Names check

An original may not reuse a first name, surname or invented organization that
appears in the last 30 rows of the Cast column (Runs (v6), then the frozen
table's briefs if fewer than 30 v6 rows exist), and may not take a roster name
or a name on `dmf-story`'s overused list in `casting-priority.md`. This is the
check that stops a second Dolores Pruitt.

### Status: the queue

Status is the only column more than one skill writes, and each writer sets
only its own values:

| Value | Set by | When |
|---|---|---|
| `briefed` | `dmf-story-brief` step 13 | The run saved a brief and no draft |
| `drafted` | `dmf-story-brief` step 13, or `dmf-substack-publish` | A draft file sits beside the brief |
| `scheduled YYYY-MM-DD` | `dmf-substack-publish` | The post is scheduled for that date's 8:00 AM slot |
| `published` | `dmf-story-tracker-update` | The newsletter for the story has been read into the tracker |
| `unrecoverable` | `dmf-substack-publish` | The brief cannot be found or rebuilt |

Edit a Status cell in place, finding the column by its header in whichever
table holds the row, change nothing else, and re-stage the file with its
`mtimeMs` as the commit guard. A **blank** Status marks a row logged before
v3.0; `dmf-substack-publish` resolves it.

### Theses

One bullet per run, `YYYY-MM-DD — <the claim, verbatim>`, for every engine.
**Never compressed.** The 20 Sep 2026 brief restated the 13 Sep brief and
passed review because the check ran against a label rather than the sentence.

## Read and write points

**Read once, at step 1**, and hold for the run: the last ten Runs (v6) rows
(fewer while the table is new, topped up from the frozen table where a column
exists in both), the last ten theses, the last 30 rows' casts, and the spent
topics and sparks.

**Write once, at step 13**, after the brief (and the draft, when there is one)
is on disk and confirmed: one row and one thesis. Then `DMF_Continuity.md`.

## What replaced the gates

Until v5.0 seven gates read the last two to four rows and pushed away from
them: the interleave (every third run outside the AI cluster), lens rotation,
the paraphrase gate on three theses, the device cap (`Mach`), the protagonist
check, the distance quota and the shape cap, plus v4.0's mix rule. A quota met
at its minimum became a metronome: present-day settings fell on exactly every
fourth row. v6.0 retires six of them and the mix rule. What took over:

| Old gate | Now |
| --- | --- |
| Interleave | The slate's Curiosities lane, wildcard sparks and the Steer note |
| Lens rotation | Three different engines per run; freshness |
| Paraphrase, three theses | **Kept and widened** to ten theses, by sentence and by family (`thesis-derivation.md`) |
| Device cap; protagonist check | Freshness reads the Cast column |
| Distance quota | Freshness reads the Place column |
| Shape cap | Engine ending sets; freshness |
| Mix rule | The antagonist engine competes in pitching |

**The splint ladder.** When the monthly Review flags the same collapse two
months running, the matching old gate returns for one month as a splint, and
the Change Log records it. The `proxy` flag has no retired gate; its splint is
a cooldown: for one month, no `proxy` row directly after another. It retires
again the month after unless the flag shows a third time, which makes it a
design problem for the editor.

## Failure modes

**The file is missing.** Create it with the v6 layout and seed rows from the
brief files on disk, reading each brief's Frame and five sections. Seed the
theses verbatim.

**A run died between the brief and the row.** At step 1, list the brief files
dated after the newest row in either table. A brief with no row is backfilled
from its own Frame and sections, with Status `drafted` if its `DMF_Story_`
file sits beside it and `briefed` if not, before anything else. Preview
briefs live in `_preview/` and are never backfilled.

**The slate was regenerated.** The ledger carries over and the new slate
starts with nothing spent, since the spent-topic rule is scoped by the slate's
date.

**Off-cycle and user-named briefs.** Logged like any other row. An override
skips intake and pitching and still faces the paraphrase gate.

## Growth

When the two tables together pass 60 rows, roll the oldest rows whose Status
is `published` or `unrecoverable` into `DMF_Brief_Ledger_Archive.md`, oldest
first across both tables, down to 40 rows, always keeping the newest 30 rows
whatever their Status, since the due list and the names check read 30. A `briefed`, `drafted`, `scheduled` or blank row never leaves, since
it is still in the queue. Leave the theses list intact. When the frozen table
empties, delete its heading.

## Variety counts

The monthly Review in `writing-topic-generation`'s Slate mode counts this
file's columns and writes them into the slate's Variety section. The ledger's
old Distribution heading is history.
