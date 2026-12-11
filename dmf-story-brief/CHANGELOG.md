# Changelog — dmf-story-brief

Version history for the **dmf-story-brief** skill.

**Versioning rule:** each modification bumps the version to the next whole
number, updates line 1 of `VERSION`, and adds an entry at the top of this
history recording the version, the date, **what changed**, and **the reason**.
`VERSION` and `CHANGELOG.md` both live in the skill's root directory.

---

## v7.0 — 2026-11-29

**What changed:** three changes against the house's default theme, Goodhart's
law and its relatives (a measure, rule or certification drifting from what it
stands for). Released with writing-topic-generation v4.0.

1. **Pointers removed** (`thesis-derivation.md`, `pitching.md`, `engines.md`).
   The Institutional lens no longer asks "how a metric becomes the target"; it
   asks whom an institution protects and what loyalty costs. The Epistemic lens
   drops "the distance between the measurement and the measured" for who is
   believed and what the knower pays. Four lenses with no measuring in them:
   Kinship, Desire, Loyalty, Belief. Section 1 adds a note that measurement is
   one mechanism among many. The heat rubric's Specificity anchor drops "a form
   number" and "a rubric line"; Edge 5 also scores someone the reader trusts
   being wrong. The critique ending set gains two endings that land on a
   person, `defects` and `takes-price`, listed ahead of the four that land on
   the arrangement (the antagonist set inherits them).
2. **The choice-and-price test** (`thesis-derivation.md` section 5, SKILL.md
   steps 6 and 10). Every claim names who pays and what the pressure makes the
   protagonist choose, and at step 10 it must explain the last act. Warning
   verbs (becomes, certifies, rewards, scores, counts, measures, converts) send
   the writer back to the test without rejecting anything. The inevitability
   test and the re-read become sections 6 and 7.
3. **A Family column** (`ledger.md` column 14, `pitching.md`). One fixed
   question classifies each claim's hinge as `proxy` or another one-word
   family; when in doubt, `proxy`. Pitches carry a Family line, and freshness
   loses a point for a `proxy` premise when any of the last three rows is
   `proxy`. A first-v7.0-run migration appends the column to the Runs (v6)
   table and classifies existing rows from their theses; the column sits last,
   so awk still reads Brief as `$9` and Status as `$10`. The splint for a
   repeated `proxy` flag is a one-month cooldown.

**Why:** the editor's 29 Nov 2026 review found the themes trending toward
Goodhart's law. A hand count of the 64 ledger theses put about a quarter in
strict Goodhart and about 55% in the wider proxy family; the 29 Nov run's
first thesis was another, and its story ended without a cause. The workflow
itself pointed there: two lenses defined the theme, the rubric rewarded rubric
lines, the critique endings were Goodhart's usual outcomes, and the paraphrase
gate could not see a family across subjects. No quota was added, in keeping
with v6.0; the column is read by freshness and the monthly Review.

---

## v6.0 — 2026-11-24

**What changed:** the daily run is rebuilt around intake, pitching and
selection, per the DMF Freshness Rework design (rev 113) and the editor's calls
of 24 Nov 2026. Released with writing-topic-generation v3.0, dmf-story v15.0,
dmf-substack-publish v7.0 and dmf-story-tracker-update v5.0. Supersedes the
packaged, never-installed v5.0, whose change (`foom` eligible) it carries.

1. **New procedure** (SKILL.md, 13 steps): read state (slate, ledger,
   continuity file); intake of sparks; the due list; three pitches in
   different engines and from different main sources, one roster-led; a heat
   score on six measures; the thesis by engine; cast; setting; beats; ending;
   a brief with a Frame block (engine, form, spark, arc, thread out) and the
   five sections at 350 to 450 words; hand-off; the ledger row and the
   continuity update. A preview flag runs steps 1 to 12 into `_preview/`.
2. **New references:** `intake.md` (sixteen tested sources with routes and
   windows, a thirteen-source wildcard rotation, the four failed candidates,
   twelve rules including disasters at a distance and no credit on the post),
   `pitching.md` (collisions, the pitch format, the heat rubric with anchors,
   freshness arithmetic, casting rules for automated pitches), `engines.md`
   (twelve engines with beat templates and ledger tokens for their endings),
   `continuity.md` (threads, arcs, the switch, R1 seeded with Elena Vasquez
   and an original red-teamer).
3. **`ledger.md`, schema v2:** a Runs (v6) table with 13 columns (Engine,
   Form, Cast, Spark, Arc, Voice, Place added; Protagonist function, When and
   Mach left in the frozen table), Brief and Status kept at awk `$9` and `$10`;
   migration steps; slate rows spent by number and tag, so `foom` may run
   several times per slate; the forecast fallback, where a house tag with
   several forecast slots stays eligible for that many uses; spent sparks; the
   names check over 30 rows; archiving across both tables keeping 30 rows.
4. **Gates:** the interleave, lens rotation, device cap, protagonist check,
   distance quota, shape cap and mix rule retire, recorded with what replaced
   each and the splint ladder. The paraphrase gate widens to ten theses, by
   sentence and by claim family.
5. **`thesis-derivation.md`:** two thesis shapes (mechanism and claim for the
   critique and antagonist engines; story question and claim for the rest);
   route tests kept; the lens catalogue kept as a resource with its casting
   column; the labor row now names a worker in the trade.
6. **`story-shape.md`:** setting rules kept with the distance table as a
   resource; recognition happens in an act; `/outside` endings; other engines'
   beats and endings moved to `engines.md`.
7. **Editor's calls built in:** cats may join automated casts as supporting
   characters only; several `foom` stories per slate; no spark credit on the
   post; the first automated arc is Elena Vasquez with an original red-teamer;
   George & Claudia stay on the hand route; episode titles independent; all
   thirteen wildcard sources.

**Why:** Charlie asked for a fresher, more vibrant, more dynamic and edgier
automated series, then approved the design and asked for the build on
24 Nov 2026. The October review of 17 automated drafts found sound craft and
one voice: one story shape, one roster appearance, present-day settings on
exactly every fourth row, and seventeen compliant endings.

**Unchanged on purpose:** nothing is logged before it is on disk; one row per
brief; the user-named override; the route tests; the brief's Characters format
that `dmf-story`'s pre-cast check reads; the Style Rules pointer; the
read-only tracker.

---

## v5.0 — 2026-11-24

**What changed:** `foom` is eligible for automated selection. Released with
dmf-story v14.0 and dmf-story-tracker-update v4.0.

1. **Step 1:** a forecast row is ineligible when its tag is `cats` or when it
   is spent. `foom` is no longer excluded by name, so the brief takes a `foom`
   row like any other, under the same spent-topic rule, interleave and lens
   gates. A `foom` row is spent by one brief per forecast, so on a typical
   month the automated route writes one `foom` story, usually early in the
   forecast's window because the forecast ranks it first. The rest of the
   forecast's `foom` count comes from the hand route, as before.
2. **Invariant** reworded: `cats` is never auto-selected and is reachable only
   by the user naming it. The user may still name any topic, `cats` included.

**Why:** Charlie asked to remove the restrictions on foom content and keep
only the restriction on cat stories. `foom` is the publication's largest
vein (84 of 615 tracked stories), and excluding it kept the automated route
away from the topic readers see most.

**Unchanged on purpose:** the spent-topic rule and the ledger schema
(`references/ledger.md`), the every-third-run interleave outside the
AI-governance cluster (which keeps a run of `foom` from crowding the queue),
the lens rotation, the paraphrase gate and the brief format. The roster is
flatter and larger in dmf-story v14.0, and step 3 reads it through
`character-selection.md` unchanged.

---

## v4.0 — 2026-11-22

**What changed:**

1. **Two thesis routes.** Step 2 now works each lens on a **structural**
   route and an **antagonist** route. The good-faith test survives as the
   structural route's test; a thesis that collapses under it moves to the
   antagonist route instead of being discarded. The antagonist route has its
   own **load-bearing villain test** (coherent want, a structure that lets
   them act, real competence, a cost on the page). Antisocial traits are named
   as fair material, and no route requires sympathy, redemption or
   punishment. A **mix rule** tries the antagonist route first when none of
   the last three ledger theses names an opposing will. The anti-pattern "the
   claim needing a villain to hold" became "a villain whose only motive is
   villainy". `references/thesis-derivation.md` gained a note on casting the
   antagonist.
2. **Beats allow malice and violence.** `references/story-shape.md`: on the
   antagonist route the Pressure beat may be malice, threat, coercion or
   violence; the attempt may be ruthless; the protagonist's change may run
   toward complicity or harm; a new "Violence on the page" note says to render
   the act plainly. The decision-room setting is valid on the antagonist route.
3. **Fifth ending shape, "the antagonist prevails"** (ledger value
   `prevails`), with an anti-pattern against undoing the antagonist by an
   unset-up mistake or a closing confession. `references/ledger.md` Ending
   values updated. The shape cap applies to it like the others.
4. SKILL.md step 2 outline, step 6 shape list, the thesis invariant, the
   frontmatter description and the opening paragraph updated to match.

**Why:** Charlie asked for more conflict, violence, villains and characters
with antisocial traits. The good-faith test had produced no villains across
the first nine runs by design; the publication's largest topic (foom) is
thin without opposition.

**Released with:** dmf-story v13.0 (casting gates and scene craft for
antagonists). No ledger column added; the Brief format is unchanged, so the
pre-cast check needs no change.

---

## v3.0 — 2026-11-22

**What changed:**

1. **The ledger is the only record of spent topics.** The skill no longer
   edits the forecast: step 1 treats a forecast row as spent when a ledger row
   dated on or after the forecast's generation date logs the same tag (rule in
   `references/ledger.md`, "Spent topics"). The strikethrough, the `Spent:`
   line, the forecast's commit guard and the two-file consistency rule are
   gone. Slash pairs are logged whole.
2. **The ledger is the publishing queue.** New ninth column, **Status**
   (`briefed` / `drafted` / `scheduled YYYY-MM-DD` / `published` /
   `unrecoverable`), with one writer per value: this skill,
   `dmf-substack-publish` and `dmf-story-tracker-update`. Blank Status marks
   pre-v3.0 rows. Archiving at 60 rows now moves only `published` or
   `unrecoverable` rows and keeps the newest four. Appending the column after
   Brief keeps `dmf-substack-publish`'s `queue.md` field positions valid.
3. **The draft is saved.** Step 9 (was step 10) hands off to `dmf-story` and
   saves its draft as `DMF_Story_<slug>_<YYYYMMDD>.md` beside the brief, story
   text only. Previously the scheduled run's draft was discarded and
   `dmf-substack-publish` drafted the story again.
4. **Nothing is logged before it is on disk.** Step 8 commits the brief and
   confirms it with `ls`; step 9 does the same for the draft; step 10 (was
   step 9) then writes the ledger row once. A new failure mode backfills a row
   from a brief that reached disk before its run died. Addresses DMF Known
   Issue KI-001.
5. **Pre-cast handoff.** The brief's Characters format (roster or original,
   anchor) now triggers `dmf-story` v12.0's pre-cast check instead of a second
   casting run.
6. **Style rules** are no longer restated; the section points to
   `dmf-story`'s Style Rules.
7. **Working folder.** "Projects folder" became the DMF working folder: the
   folder the task attaches, or the path recorded once in
   `dmf-substack-publish/references/queue.md`.
8. **Versioning** moved from an inline changelog in SKILL.md to root
   `VERSION` and `CHANGELOG.md`, freeing about 20 lines under the 250-line
   ceiling.

**Why:** DMF ecosystem simplification of 2026-11-22. Each daily story was
drafted twice and cast twice; spending was recorded in two files that had to
be written together; the publish skill rebuilt queue status from Gmail
searches; brief files went missing after their ledger rows were written.

## v2.0 — 2026-09-22

Added the variety ledger and the five gates that read it, after a review of
the first nine briefs found seven sharing one thesis family, eight sharing one
ending shape, five sharing one machine device, and none set outside the near
future. Moved the lens catalogue, the good-faith test and the casting route
into `references/thesis-derivation.md`, adding the paraphrase gate and the
inevitability test there, and the setting rules, beat template and ending
shapes into `references/story-shape.md`. Split the thesis into mechanism and
claim. Added the interleave rule at step 1, the device cap and protagonist
check at step 3, the distance quota and the ban on this skill's own labelling
vocabulary at step 4, the shape cap at step 6, and the thesis re-read at step
7. Made the strike and the log one operation.

## v1.0 — 2026-09-12

Initial version. Established the eligibility rule with the foom/cats
exclusion, the lens catalogue and the good-faith test, the lens-to-strength
casting route layered on `dmf-story`'s gates, the setting and beat rules, the
four ending shapes, the word contract, the surgical strikethrough, and the
automatic handoff.
