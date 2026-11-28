# Foundations: why people enjoy games

Working summaries of the theory used by the critique lenses. The companion file `craft.md` holds the hands-on toolkit (Riot's framework, Koster's book checklist, design patterns, systems and economies). These are tools for finding problems, not a checklist to recite — pick the one or two that explain what is wrong with the idea in front of you. Most of it is established design theory rather than hard science; treat it as well-tested craft knowledge.

## Contents
1. Fun is learning (Koster)
2. Mechanics → Dynamics → Aesthetics (MDA) and the eight kinds of fun
3. What players need: competence, autonomy, relatedness (SDT / PENS)
4. What players want: the 12 motivations (Quantic Foundry)
5. Interesting decisions
6. Loops, arcs and where longevity comes from
7. Flow, pacing and difficulty
8. Feedback and game feel
9. Theme, fantasy and coherence
10. The first minutes
11. Sources

---

## 1. Fun is learning (Koster)

Raph Koster's thesis (*A Theory of Fun*, and the 2025 essay "Game design is simple, actually"): "fun" is the feeling of getting better at a problem — the brain rewarding itself for learning a pattern. Consequences that make good critique questions:

- A game is a **problem built from rules plus a goal**. Rules without a goal are a toy. Toys are a fine starting point, but a toy is not yet a game. *Is there a goal that makes the player use the rules in a non-obvious way?*
- Good problems have **real uncertainty and evolving answers**. A puzzle with one solution is consumed once; a game that has been "solved" (one dominant strategy) stops being interesting. *What prevents a best strategy?*
- Players learn through an **operational loop**: act, observe the result, update their model. *Can the player see what they did and whether it helped?*
- **Variation and escalation**: the same verbs must meet many different situations, and the situations must grow until old strategies stop working. *What is different in hour five?*
- **Games are made of games**: loops nest and feed each other (combat produces loot, loot feeds the build, the build changes combat). *Does each loop's output matter to another loop?*
- **Dressing** (theme, art, audio, story) changes how the same problem is perceived and must not contradict it.
- **Motivations are a filter, not the definition of fun**: different players enjoy different kinds of problems.
- Boredom comes from two directions: the pattern is too easy (nothing left to learn) or too noisy (no pattern can be found).

## 2. MDA and the eight kinds of fun

Hunicke, LeBlanc and Zubek's framework: designers build **mechanics** (rules), which produce **dynamics** (the behaviour that emerges in play), which produce **aesthetics** (the emotional experience). Players meet them in the reverse order: they feel first, and only later see the rules.

The critique use: **start from the intended feeling and work backwards**. Ask which dynamics would produce that feeling and whether the proposed mechanics produce those dynamics. Most weak ideas have a stated aesthetic ("tense", "cozy", "epic") and mechanics that generate a different one.

The eight aesthetics, as a vocabulary to replace the word "fun":

| Aesthetic | Game as… | Typical source |
|---|---|---|
| Sensation | sense-pleasure | audio-visual feedback, game feel |
| Fantasy | make-believe | role, setting, power the player doesn't have in life |
| Narrative | drama | authored or emergent story |
| Challenge | obstacle course | mastery, skill tests |
| Fellowship | social framework | co-op, shared goals, communities |
| Discovery | uncharted territory | exploration of space or of systems |
| Expression | self-discovery | building, customising, playstyle |
| Submission | pastime | low-effort, relaxing, repetitive comfort |

A game usually leads with two or three. An idea that claims all eight has not chosen. Ask the user to name the top two and check that the core loop — not a side feature — delivers them.

## 3. Competence, autonomy, relatedness (self-determination theory)

Rigby and Ryan's PENS model applies self-determination theory to games: sustained engagement comes from satisfying three psychological needs. Their studies found each independently predicts enjoyment and continued play. (The stronger commercial claims about predicting sales come from the authors' own company — treat those as claims.)

- **Competence** — feeling effective and growing. Needs clear goals, readable feedback, challenge near the player's level. *Killed by*: unclear failure, difficulty spikes, progress that comes from grind rather than skill, controls that fight the player.
- **Autonomy** — feeling that choices are one's own and that they matter. Needs meaningful options, multiple viable approaches. *Killed by*: one correct build, forced linear sequences, choices with no consequence, mandatory chores.
- **Relatedness** — feeling connected to others. Not only multiplayer: NPCs that react to the player, a community, a shared culture around the game. *Killed by*: indifferent worlds, toxic or empty multiplayer.

Later research adds that need **frustration** is a separate thing from lack of satisfaction: a game can thwart a need actively (stolen control, punishing randomness, humiliating failure). Ask of any friction in the design: is this challenge, or is it thwarting?

## 4. The 12 motivations (Quantic Foundry)

Quantic Foundry's Gamer Motivation Model is built from survey data on a very large player sample. Twelve motivations in six pairs, three clusters. This is the best available vocabulary for "who is this for".

| Cluster | Pair | Motivation | The player wants |
|---|---|---|---|
| Action–Social | Action | Destruction | guns, explosions, chaos, mayhem |
| | | Excitement | fast pace, surprises, thrills |
| | Social | Competition | duels, matches, ranking |
| | | Community | being on a team, chatting, co-operating |
| Mastery–Achievement | Mastery | Challenge | practice, high difficulty, hard-won skill |
| | | Strategy | thinking ahead, planning, decisions |
| | Achievement | Completion | get all the things, finish every task |
| | | Power | strong character, strong gear, big numbers |
| Immersion–Creativity | Immersion | Fantasy | being someone else, somewhere else |
| | | Story | elaborate plots, interesting characters |
| | Creativity | Design | expression, customisation, building |
| | | Discovery | exploring, tinkering, experimenting |

How to use it:

- **Universals versus differentiators.** Quantic Foundry distinguishes things nearly everyone needs (clear goals, intuitive UI, good feedback — these drive *retention*) from the motivations above, which differ between people and drive *selection* — which game someone picks up at all. So the motivation profile matters most for the pitch and the first hour.
- **Name the primary two or three** motivations the game serves and check the design for elements that serve their opposites. Strategy players and Excitement players tend to want different pacing; a slow, cerebral game with twitch boss fights splits its own audience.
- **Motivations cluster within the table**, so a game serving Strategy + Completion + Power is coherent; Strategy + Destruction + Story is three audiences.
- Published Quantic Foundry findings include: motivations shift with age (appeal of Competition falls steeply with age; Completion stays comparatively stable), and they vary more with age than with gender. Don't lean on demographic stereotypes; describe the audience by motivation and by the games they already play.

(The older Bartle taxonomy — Achievers, Explorers, Socialisers, Killers — was derived from MUDs and is still handy shorthand for multiplayer worlds, but the model above is better grounded.)

## 5. Interesting decisions

Sid Meier's definition of a game as "a series of interesting decisions" is the fastest test of a core loop. A decision is interesting when:

- there is **no always-correct answer** (otherwise it's a calculation);
- the options are **meaningfully different**, not the same thing with different numbers;
- the player has **enough information to reason, but not enough to be sure**;
- the **consequences persist** and are visible;
- it involves a **trade-off**: risk versus reward, now versus later, one resource against another.

Related: **depth versus complexity**. Complexity is the amount the player must learn (rules, items, systems); depth is the number of meaningfully different situations and strategies those rules create. Good designs buy a lot of depth with little complexity ("easy to learn, hard to master"). Tynan Sylvester calls this *elegance*: mechanics that interact with many other mechanics to produce many situations. When a pitch lists many systems, ask what each one adds to the decisions; systems that don't interact add complexity only.

Ideas for real-time, execution-based games still have decisions — they are just made fast (positioning, target priority, when to commit).

## 6. Loops, arcs and longevity

- **Core loop**: the smallest repeating cycle of action → feedback → reward → new action. Describe it at three timescales: seconds (the verbs), minutes (an encounter, a day, a run segment), hours (progression, meta). A weak moment-to-moment loop cannot be rescued by a good meta loop, because players leave before reaching it.
- **Loops versus arcs** (Daniel Cook): a *loop* is repeatable and teaches a skill; an *arc* is consumed once (a story beat, a hand-made puzzle). Arc-based games cost content per hour of play; loop-based games cost system design up front. This is the single biggest driver of scope — ask what fraction of the game's hours come from arcs.
- **Sources of longevity**: systemic variety (combinations of items, builds, synergies), procedural or player-made situations, mastery ceilings, other players, self-set goals (sandbox), collection. An idea should be able to name its source.
- **Progression** should change *what the player does or decides*, not only make numbers bigger. Unlocking options is usually better than unlocking power.

## 7. Flow, pacing and difficulty

- **Flow** (Csikszentmihalyi): absorbed engagement happens when challenge matches skill, goals are clear and feedback is immediate. Too hard produces anxiety, too easy produces boredom. Because skill rises, challenge must rise too.
- **Pacing is a wave, not a ramp**: tension followed by release, peaks followed by breathers. Constant intensity is tiring and reads as flat. Koster adds that players also need room for activities that aren't about mastery.
- **Teach through play**: introduce one idea safely, then test it, then combine it with earlier ideas, then twist it.
- **Failure should be informative**: after losing, the player should know why and what to try differently. "That was unavoidable" is the feeling that makes people quit.
- People remember experiences mostly by their **peak and their ending**; a strong finish to a session or a run matters more than its average.

## 8. Feedback and game feel

Koster's four feedback questions — the player must know **what actions are available, that an action was registered, how the state changed, and whether that helped the goal**. Missing or contradictory feedback blocks learning, and blocked learning is what "not fun" usually is.

**Game feel** (Steve Swink): the tactile sensation of control — responsive input, a simulated space that pushes back, and polish effects that emphasise interaction. "Juice" (screen shake, particles, sound, hit-stop, squash and stretch) amplifies feedback. Two cautions for a critic:

- Juice amplifies a loop; it does not create one. Don't prescribe juice for a loop with no decisions.
- For action-heavy genres, feel is *the product* and should be prototyped first. For a strategy game it is secondary to clarity.

Celia Hodent (*The Gamer's Brain*) frames this as usability plus "engage-ability": players have limited attention and memory, so anything not perceived or not remembered effectively doesn't exist. If an important mechanic is invisible on screen, it isn't in the game.

## 9. Theme, fantasy and coherence

- Jesse Schell's **elemental tetrad**: mechanics, story, aesthetics and technology should all point at one experience. His "lens" method — asking one focused question at a time of a design — is the model for the lenses in this skill.
- The **fantasy** is the answer to "who do I get to be, and what do I get to do that I can't in life?" Strong fantasies are specific and are delivered by the verbs: *being* a detective means deducing, not clicking through dialogue.
- **Ludonarrative coherence**: when the mechanics reward the opposite of what the story says matters, players notice. Fix by changing whichever is cheaper.
- Theme is also a market lever: the same mechanics with a more desirable theme reach more people (see hooks in `market.md`).

## 10. The first minutes

Players, store visitors and streamers decide fast. Check:

- How long until the player performs the core verb and gets a satisfying result? Minutes of lore, menus or tutorial text before that is a common, fixable flaw.
- Is the hook experienced early, or only promised for later?
- Is there a clear short-term goal within the first minute?
- Does the first session end on a reason to come back (an unlocked option, an unanswered question, a build in progress)?

## 11. Sources

Fetched while building this skill:
- Raph Koster, "Game design is simple, actually" — https://www.raphkoster.com/?p=48717
- MDA framework — https://en.wikipedia.org/wiki/MDA_framework ; original paper https://users.cs.northwestern.edu/~hunicke/MDA.pdf
- PENS / self-determination theory in games — https://selfdeterminationtheory.org/player-experience-of-needs-satisfaction-pens/
- Quantic Foundry Gamer Motivation Model — https://quanticfoundry.com/ (reference chart and GDC 2021 "Universals vs Differentiators" slides)

Standard literature summarised from general knowledge (worth reading in full): Raph Koster, *A Theory of Fun for Game Design*; Jesse Schell, *The Art of Game Design: A Book of Lenses*; Tynan Sylvester, *Designing Games*; Steve Swink, *Game Feel*; Celia Hodent, *The Gamer's Brain*; Tracy Fullerton, *Game Design Workshop*; Salen & Zimmerman, *Rules of Play*; Mihaly Csikszentmihalyi, *Flow*; Daniel Cook, "Loops and Arcs" (lostgarden.com); Sid Meier's GDC talk "Interesting Decisions".
