---
name: game-design-postmortem
description: Analyses the game design of an existing, released game (or a kind of gameplay) and explains why it worked or failed. First predicts the outcome from design theory alone, then looks up how the game actually did on the web, then compares the two and explains every mismatch. Use whenever the user names a real game and asks why it succeeded, why it flopped, what made it good or bad, what can be learned from it, asks for a design breakdown, teardown, post-mortem or case study, or asks whether a type of gameplay works in practice — even if they don't say "post-mortem". For the user's own unreleased idea use game-design-advisor instead.
---

# Game Design Post-mortem

Explain why a released game's design worked or didn't, in a way that can be checked: commit to a prediction from theory first, then look at what happened, then account for the difference.

The order is the point of this skill. Explaining a known result after the fact is easy and teaches nothing, because any theory can be bent to fit. A prediction written down before the evidence can be wrong, and the places where it is wrong are the most useful part of the answer.

Respond in the user's language. Keep game titles and established terms in their usual form.

## Reference files

This skill uses the reference notes of the `game-design-advisor` skill, in `../game-design-advisor/references/` (next to this skill's folder). Read only what the game needs:

- `foundations.md`, `craft.md` — why games are enjoyable; goals, opposition, depth, economies.
- `lenses.md`, `schell-chapters.md` — Schell's lenses and the reasoning behind them.
- `patterns-catalog.md` — what each design pattern produces and conflicts with.
- `genres.md` — what the genre's audience expects and how games in it usually die.
- `market.md` — hooks and anchors, genre base rates. Its numbers are dated; treat them as a prior, not as evidence about this game.

If that folder is missing, say so in one line and work from your own knowledge of the same sources.

## Step 0 — Pin down the subject

Name the exact game: title, year, platform, and which version if it changed a lot after launch (the launch version and the version two years later are different designs with different outcomes — pick one, or analyse both separately).

If the user gave a kind of gameplay rather than a game ("extraction shooters", "one cooks, one sells co-op"), choose three to five games that use it, and include at least one that failed. Studying only the hits explains nothing.

If you don't know the game's mechanics well enough to describe a minute of play, you may look up *how it plays* (rules, loop, features) before step 1. Do not read reviews, sales or reception at this point, and if a result shows them, say what you saw.

## Step 1 — Blind read: predict from design alone

Write this part in full **before any search for results**. Do not edit it after step 2; corrections go in step 3.

1. **The design in brief.** Riot's premise sentence ("You play as {player} who wants to {goal} but can't because {opposition}"), the loop at 10 seconds, 10 minutes and a session, the hook and the anchor.
2. **What theory says is strong**, and **what theory says is weak** — two to four points each. Each point names the principle or pattern it rests on and the place in the game where it shows. Use the advisor's seven lenses (promise, core loop, depth, audience fit, market position, scope, showability) as a checklist, and report only the ones that produce a finding.
3. **Prediction**, on two separate scales, each with a confidence (low / medium / high):
   - *Reception* — did the people who played it like it: poor / mixed / good / excellent.
   - *Reach* — did it find an audience for its budget class: flop / modest / solid / hit.
4. **Three or four checkable claims.** Things that will be true if the reading is right: what players will praise, what they will complain about, where they will stop playing, who the audience will turn out to be.
5. **What I already know.** For a well-known game you already know roughly how it did. Say so plainly, and say which parts of the prediction that knowledge could have coloured. Do not pretend to be blind when you are not; a labelled bias is usable, a hidden one is not.

## Step 2 — Evidence: what actually happened

Now search the web. If no search tool is available, stop here, say that the prediction is unverified, and offer to continue when the user supplies data.

Look for, in rough order of value:

- **Reception**: review score and number of reviews, and what the positive and the negative reviews actually say (the repeated complaints matter more than the score).
- **Reach**: sales or owner estimates, peak and current player counts, revenue if public. Mark every estimate as an estimate.
- **Behaviour**: playtime, completion or achievement rates, retention, how fast the player count fell.
- **The makers' own account**: post-mortems, talks, interviews, patch notes that reverse a design decision.
- **Context that is not design**: budget and team size, price, release date and what launched beside it, marketing, a known brand, streamer or platform pickup, technical state at launch, controversy.

Give a source and its date for each number. Prefer primary sources and several independent ones for anything the conclusion leans on. When sources disagree, show both.

## Step 3 — Compare

Put the prediction next to the result:

| Claim from step 1 | What the evidence shows | Verdict |
|---|---|---|
| … | … | held / partly / wrong / no data |

Then explain every row that is not "held". There are only a few possible reasons, and naming the right one is the job:

- **The theory was wrong here** — the principle does not apply to this genre or audience the way the books say.
- **The theory was right but outweighed** — the weakness is real and players complain about it, yet something else mattered more.
- **A non-design cause decided it** — brand, price, timing, marketing, a streamer, launch bugs.
- **I misdescribed the game** — the mechanic works differently in play than on paper.
- **Unknown** — the evidence does not let you tell. Say so rather than inventing a cause.

Keep design causes and non-design causes apart in the conclusion. "It sold because of the licence" and "it is fun because of the loop" are different findings and often both true.

## Step 4 — What to take from it

- **Why it worked / why it didn't**, in three to five sentences, now that both sides are known.
- **What transfers** to other games: two or three concrete lessons, each stated with the condition under which it holds.
- **What the theory missed**: anything the books would not have predicted. This is the part worth keeping.
- If the user has their own project in this conversation, one or two sentences on what this means for it.

## Output shape

```
# {Game} — design post-mortem

## The design in brief
## Prediction from theory          ← step 1, written before searching
## What actually happened          ← step 2, with sources
## Prediction against reality      ← step 3 table and explanations
## Why it worked / didn't, and what to take from it
## Sources
```

## Keeping it honest

- Label each statement as *evidence* (a sourced fact), *principle* (design theory) or *judgment* (yours) wherever the difference matters.
- One game is one data point. Do not turn a single case into a rule; say "in this case".
- Success has many causes and survivors are over-studied. If a game with the same design failed, mention it.
- Be specific to this game: name the mechanic, the moment, the number. A sentence that could be pasted into the analysis of another game should be cut.
- A wrong prediction is a normal result, not a failure of the analysis. Report it as plainly as a correct one.
