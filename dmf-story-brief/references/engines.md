# Story Engines

Steps 4, 9 and 10 of `dmf-story-brief`. This file is the only home of the
engines, their beat templates and their ending sets. An engine is the kind of
story machine a pitch runs on: what drives it, how its beats fall and how it
may end. The engine is picked for fit with the material, and the three
pitches of a run use three different engines.

Each engine has a **ledger token** (the Engine column) and its **ending
tokens** (the Ending column). When the protagonist's last act breaks the rule,
cheats the metric or walks out, append `/outside` to the ending token
(`completes/outside`), so the Review can see whether compliant endings still
dominate.

## The twelve engines

| Token | Engine | What drives it | Fits when the material has |
| --- | --- | --- | --- |
| `critique` | Structural critique | An arrangement produces the outcome whatever anyone intends | A policy, market or procedure |
| `antagonist` | Antagonist | A person, faction or machine with a coherent want acts against the protagonist | An opposing will |
| `action` | Action set piece | One continuous physical sequence under a clock | Physical stakes: quakes, drones, launches, storms, breaches |
| `heist` | Heist or caper | A plan against a system, and the plan breaks | Security, money, evals, benchmarks |
| `romance` | Romance | Two people want each other, and something with teeth stands between them | Trust, attachment, rivalry, personas |
| `mystery` | Mystery | A question answered by evidence the reader already saw | An anomaly or a finding |
| `survival` | Survival or disaster | The world is the antagonist | Weather, plague, collapse, space |
| `comedy` | Comedy of escalation | A premise taken literally, pushed one step further each beat | An XKCD or SMBC premise |
| `horror` | Horror or dread | Wrongness accrues, and the explanation makes it worse | A system that hides what it is |
| `dilemma` | Dilemma | Two goods, one choice, the cost paid on the page | Triage, allocation, loyalty |
| `satire` | Satire in a document | An institution's own voice, pushed until it confesses | A form, a policy, a press release |
| `myth` | Myth or fable | The timeless frame: parable, creation story, beast fable | A topic old enough to have a moral |

## Beats and endings

Beats are three to five, one sentence each, matching `dmf-story`'s four-scene
ceiling. No beat may be a sentence of narrated insight; a recognition happens
in an act or an object.

| Token | Beat template | Ending tokens |
| --- | --- | --- |
| `critique` | Standing condition; pressure through the mechanism; attempt; recognition in an act; turn | `defects`, `takes-price`, `completes`, `literal`, `upstream`, `unnoticed` |
| `antagonist` | The want shown; the move; the counter; the advantage revealed; the outcome | `prevails`, `pyrrhic`, plus the critique set |
| `action` | In motion at line one; complication; reversal; the choice under the clock; cut | `made-it` (at a cost), `failed-forward`, `clock-wins` |
| `heist` | The target; a glimpse of the plan; the break; improvisation; the real plan revealed | `plan-worked`, `crew-was-mark`, `take-worthless` |
| `romance` | Charge; obstacle; exposure; choice | `together-price`, `apart-choice`, `together-wrong`, `door-open` |
| `mystery` | The anomaly; the wrong answer; the clue in plain sight; the answer; its cost | `answered-nothing`, `answered-everything`, `investigator-implicated` |
| `survival` | Normal; onset; attrition; the choice of what to save; outcome | `survived-diminished`, `saved-wrong`, `disaster-cure` |
| `comedy` | Premise; first consequence; second; absurd peak; the deadpan button | `literal-scale`, `straight-man-breaks` |
| `horror` | Ordinary; first wrong note; normalization; realization; already here | `reader-first`, `joins-it` |
| `dilemma` | Both stakes; pressure; the choice; the cost | `chose-paid`, `refused-paid` |
| `satire` | The document's own sections | `literal`, `signature` |
| `myth` | The world as it was; the transgression; the price; the world as it is | `just-so` |

What each ending means:

- **Critique set.** Two endings land on a person. `defects`: someone inside
  the arrangement acts against it at a cost the reader sees, and the
  arrangement may well survive them. `takes-price`: the protagonist sees what
  the arrangement will cost them or someone they love and pays it, for a
  reason the story has shown. Four land on the arrangement, and they are
  Goodhart's law's usual outcomes; reach for them when the topic is itself a
  measurement. `completes`: the fix is absorbed by the structure and
  becomes its next instance. `literal`: someone takes the rule at its word,
  and the result is correct and absurd. `upstream`: the effort was aimed at the
  wrong layer, shown in the final beat and left unexplained. `unnoticed`: they
  succeed, and nobody positioned to act on it notices.
- **Antagonist.** `prevails`: the opposing party gets what they wanted through
  their own action, often by using the protagonist's attempt; no rescue, no
  reversal, no punishment. `pyrrhic`: the protagonist stops them and pays
  more than the win was worth.
- **Action.** `made-it` at a cost the reader sees; `failed-forward`, where the
  failure buys the next person their chance; `clock-wins`.
- **Heist.** `plan-worked` once the real plan shows; `crew-was-mark`; the
  `take-worthless` once in hand.
- **Romance.** `together-price`, `apart-choice`, `together-wrong` (they choose
  each other and the choice is a mistake), `door-open` (no decision yet, and
  the last line makes one possible).
- **Mystery.** The answer `answered-nothing` (changes nothing), or
  `answered-everything`, or the `investigator-implicated`.
- **Survival.** `survived-diminished`; `saved-wrong` (they saved the wrong
  thing); `disaster-cure` (the disaster was the cure for something worse).
- **Comedy.** `literal-scale` (the premise at full size, played straight);
  `straight-man-breaks`.
- **Horror.** `reader-first` (the reader knows before the protagonist does);
  `joins-it` (the protagonist becomes part of the wrongness).
- **Dilemma.** `chose-paid`; `refused-paid` (refused to choose, and paid more).
- **Satire.** `literal` (the document's own logic carried to the end);
  `signature` (someone signs it).
- **Myth.** `just-so`: the world is as it is now because of what happened.

## Thesis shapes

`critique` and `antagonist` keep the mechanism and claim with their route
tests (`thesis-derivation.md`). Every other engine writes a **story question**
and a **claim**, the claim 25 words or fewer. All claims face the paraphrase
gate and the inevitability test.

## Engine notes

- **Action and romance** carry craft sections in `dmf-story`'s
  `scene-craft.md`; the brief names the engine and the drafting run loads
  them.
- **Satire** follows `dmf-story`'s `scene-craft.md`, Edge; labs appear
  through fictional stand-ins (`intake.md`, rule 6).
- **Comedy** keeps one premise and lets it escalate; a second joke premise is
  a second story.
- **Horror** never explains the wrongness away; an explanation, when it
  comes, makes it worse.
- **Myth** names no date and no real place; its future is the past tense.
- **Survival** follows `intake.md` rule 9 when the spark is a real disaster.
- **Romance** follows `scene-craft.md`, Romance; who may carry an arc is in
  `continuity.md`.

## When this file changes

Adding or retiring an engine, or changing an ending token, is a
`dmf-story-brief` release. Check `ledger.md` (Engine and Ending values),
`pitching.md` (freshness) and `story-shape.md` (the critique engine's beats).
