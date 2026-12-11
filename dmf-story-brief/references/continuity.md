# The Continuity File

`DMF_Continuity.md` sits in the DMF working folder beside the ledger. It holds
what stories leave open for continuous characters (**threads**) and the
multi-story **arcs**. `dmf-story-brief` reads it at step 1 and writes it at
step 13, after the ledger. The editor may edit it by hand. This file is the
schema's only home.

Status of an episode's publication lives in the ledger's Status column only;
the continuity file holds the plan, so status keeps one home.

## Creating it

The first v6.0 run that finds no `DMF_Continuity.md` creates it with this
content, then proceeds:

```markdown
# DMF Continuity

Arcs: off

## Threads

| Character | Thread | Opened | Brief | Last touched | Status |
| --- | --- | --- | --- | --- | --- |

## Arcs

| Arc | Type | Pairing | Premise | Length | Status | Opened |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | romance | Elena Vasquez; an original red-teamer at a rival lab | Paid to break each other's models, they fall for each other's methods | 4 | seeded | - |
```

R1 is the editor's choice for the first automated arc (24 Nov 2026). It waits
as `seeded` until the switch reads `on`.

## Threads

A thread is one line saying what a story left open for a continuous
character: "Vera broke her rubric once, for Claude, and he knows."

- **Write it from the saved draft's ending**, since `dmf-story` may change the
  brief's ending in drafting. With no draft, the thread waits for one.
- **Continuous characters only**, per the continuity types in `dmf-story`'s
  `casting-priority.md`. Name-tokens keep their fresh biographies, except
  inside an arc, which declares continuity for its run.
- **Two open threads per character** at most. Opening a third closes the
  oldest.
- **Lapse.** A thread untouched for 60 days is set to `lapsed` at step 13.
- **Touch and close.** A story that uses a thread updates Last touched; one
  that resolves it sets `closed`. A row that ends `unrecoverable` closes the
  thread it opened.
- **Canon** once its story publishes. Until then a thread is a plan.
- The editor may add or close a thread by hand; a hand-route story enters
  continuity that way.

Thread Status: `open`, `closed`, `lapsed`.

## Arcs

An arc is three to five linked stories about one relationship, published days
apart, each readable alone. Romance is the first arc type; a caper or a war
serial can run on the same machinery later. The drafting rules for an episode
live in `dmf-story`'s `series.md`, under Automated arcs.

**The switch.** `Arcs: on` or `Arcs: off`, set by the editor. With the switch
off, no arc opens and no episode is pitched. Phase 2 of the rework turns it on
after two clean weeks of v6.0 runs.

Arc Status: `seeded`, `open`, `closed`, `abandoned`.

### Lifecycle

1. **Seed.** From a slate Arc seed row, from a romance pitch that wins with arc
   potential, or from the editor by hand. A new seed needs no arc open and 21
   days since the last arc closed. Only one arc is open at a time.
2. **Open.** With the switch on, the next run pitches episode 1 of the seeded
   arc as one of its three pitches. When it wins, the arc becomes `open`, and
   the run writes the arc's plan: one line per planned episode, beats charge,
   pull, break, choice for a four-episode romance.
3. **Episodes.** An episode falls due three runs after the last one and is
   then one of the three pitches. It wins unless another pitch beats it by
   four points. At eight runs it is overdue and runs, unless a dated calendar
   row expires that day.
4. **Each episode stands alone.** A reader who missed the others still gets a
   hook, a conflict and an ending. The first paragraph may carry one fact from
   before, never a recap, and the relationship moves one step it cannot take
   back.
5. **Close.** The last episode resolves: together at a price, apart by
   choice, or together and wrong. An episode that resolves early closes the
   arc early.
6. **Abandon.** Two episodes in a row ending `unrecoverable`, or the editor's
   veto, closes the arc as `abandoned`.

### Who can carry one

Both people are adults. A roster character paired with an original is the
default, since the roster member gains a life and the original may earn
promotion. Name-tokens become continuous for the arc's length. The cats are
out, George P. Burdell stays rationed, and Claudia appears only within her
Terms. **The George & Claudia series stays on the hand route**; no automated
arc pairs them.

Pairings worth seeding after R1: Stasha and Yevgeniy (her choice not to vote
in *Yavka* is their open thread); Claude and Vera (the verifier who scored an
unwritten punch, and the model who noticed); Laura and Clark (a reporter who
falls for her source loses the story).

### The plan

Each open arc gets a plan table under its own heading:

```markdown
### R1 plan

| Ep | Beat | Brief |
| --- | --- | --- |
| 1 | Charge: she finds his exploit in her model and admires it | DMF_Story_Brief_red-team_20261222.md |
| 2 | Pull: planned | - |
```

The ledger's Arc column carries `R1-2/4` for episode 2 of four.

### Titles and order

Each episode keeps its own keyword. Titles follow `dmf-substack-publish`'s
`references/house-style.md`, and its `queue.md` keeps episodes in order.

## Writing the file

Re-stage it immediately before editing and pass its `mtimeMs` as the commit
guard. The ledger is written first; if the continuity write then fails, the
next run repairs it from the ledger's Cast and Arc columns and the saved
draft.
