# Craft: frameworks for taking a design apart and putting it back together

Four sources the user asked to have built into this skill. `foundations.md` explains *why* games are enjoyable; this file is the working toolkit for examining a specific design: its premise, goals, opposition, rules, systems and patterns.

How well each source was read, so you know how hard to lean on it:

| Source | Basis |
|---|---|
| Riot Games, URF Academy game design curriculum (modules 1–6 and curriculum guide) | Read in full from the lesson-plan PDFs |
| Björk & Holopainen, *Patterns in Game Design* (2004), and the 2003 paper | Whole book read from the user's PDF: Part I and every pattern entry printed in Part II (166 patterns), summarised one per line in `patterns-catalog.md`. A further 114 patterns exist only on the book's CD-ROM; the print edition gives just their names, so their descriptions were not available |
| Raph Koster, *A Theory of Fun for Game Design* | From general knowledge of the book plus Koster's own 2025 restatement; not re-read page by page |
| Michael Sellers, *Advanced Game Design: A Systems Approach*; Adams & Dormans, *Game Mechanics: Advanced Game Design* | Sellers: introduction and full table of contents read, the rest from general knowledge. Adams & Dormans: from general knowledge. "Advanced game design book" could mean either, so both are covered |

When precision matters (a quoted definition, a specific pattern's write-up), say that it should be checked against the book.

## Contents
1. The Riot framework: player, goal, opposition, rules, interaction
2. Koster's *A Theory of Fun*: the book's own checklist
3. Design patterns: a vocabulary and a method
4. Systems: parts, loops, wholes, and the internal economy
5. Giving and using feedback
6. Sources

---

## 1. The Riot framework (URF Academy)

Riot's curriculum, adapted from a college course by Stone Librande, breaks any game into five components. A good first pass over an idea is to ask whether each one exists and whether they point the same way — "most games have each of these features, but they need to be designed well and work together for the game to be good".

### Premise: the one-sentence test
> You play as **{player}** who wants to **{goal}** but can't because **{opposition}**.

Plus: title, theme, target game feeling, types of fun. Riot has students start here and add everything else afterwards, because a one-sentence pitch forces the broad strokes and prevents retreat into backstory. Prefer "interesting characters with understandable goals and suitably challenging, but surmountable opposition". If an idea cannot be put in this form, one of the three slots is empty — usually opposition.

### Player: game feeling and the eight kinds of fun
- **Game feeling** is the emotional response the game evokes. Designing to evoke *specific* emotions gives the most cohesive result; the same experience produces different feelings in different players.
- The eight kinds of fun (LeBlanc's, as in `foundations.md`) are a tool in service of the game feeling. Riot's definitions add useful edges: **Challenge** is "making meaningful decisions to overcome challenges and gaining mastery over time"; **Discovery** includes internal self-discovery; **Expression** includes builds and choices, not only construction; **Submission** is relaxing with "tasks that require low cognitive load" and is "usually combined with sensation to create a baseline level of fun".
- **Kinds of fun combine unevenly.** Sensation + Fantasy + Narrative form a natural immersive package. Some blend badly — Riot's example is Challenge with Narrative (hard gates stop the story). When an idea names two target kinds, ask whether they reinforce or fight.
- **Negative feelings are not automatically flaws.** Frustration comes with Challenge and with Fellowship. The rule is "hard, but not unfair".
- People readily name Challenge and Fellowship and overlook Submission, Sensation, Expression and Discovery — check whether the idea's real appeal is one of the quiet ones.

### Goals and pacing
- A player should have a goal in mind **at every timescale**: moment-to-moment, game-to-game, session-to-session, month-to-month. (Basketball: score this possession → win the quarter → win the game → win the season.) Find the timescale where the idea has no goal.
- **Subgoals create pacing**: ebbs and flows of intensity, and a way to gauge progress. Without them players can't tell whether they are near the beginning or the end, winning or losing. American football without downs would be a worse game.
- **Good goals** are clear and intuitive, produce dynamic game states, and make players change their decisions based on the state of the game and on each other. **Bad goals** are unclear, meaningless, frustrating for everyone, or create undesirable behaviour — Riot's example "win by coming exactly second" removes any incentive to score.
- **Intrinsic vs extrinsic**: some players set their own goals, many don't. Meta-progression exists to serve the second group over long timescales.
- **Anti-patterns** (design choices that tend to be net negative): analysis paralysis, unclear optimisation, fun failing to exceed anti-fun (one player's fun costing others more than it gives), false choices, breaking expectations.
- **Work backwards**: decide what makes a turn interesting (e.g. "my decision affects another player's decision", "my decision affects my future turns") and derive the goal from that.

### Riot's five evaluation axes
Use these to rate a mechanic, a goal or a whole design (Riot uses 1–5 with reasoning):

1. **Innovation** — is it unique; would it delight?
2. **Depth** — does it promote strong decision-making, especially decisions that take other players or the future into account?
3. **Complexity** — as simple as possible while as deep as possible.
4. **Cohesion** — do thematic, narrative, kind of fun and mechanics work together?
5. **Satisfaction** — was it actually fun to do? Depth without satisfaction is common, especially when complex.

Two calibration points from Riot: designers routinely disagree on the overall evaluation; and "objectively bad design exists and is a design that typically doesn't serve any audience", whereas a niche design that serves a small audience well is good design.

### Opposition, flow and the core loop
- **Opposition** is whatever stands between player and goal: puzzles, timers, a score to beat, an enemy, other players. Without it there are no meaningful decisions. A premise with a player and a goal but no opposition "is quite easy and not very compelling".
- **Balance**: a game is balanced when you cannot tell who is winning until near the end. Imbalance hides depth, because some choices become strictly superior.
- **Flow** is a band between boredom and anxiety. Good pacing oscillates inside it in a sawtooth: start a section low, raise difficulty to a climax, then allow downtime so the player can enjoy new skills, and start again before boredom sets in.
- **What moves a player out of the band** — a diagnostic list:
  - toward *boredom*: skill exceeding difficulty for long; too much downtime (waiting for others' turns); repetition without meaningful difference;
  - toward *anxiety*: difficulty exceeding skill for long; too much complexity (overloaded boards, long rules, dense UI); no downtime; time pressure; too many choices; exhaustion from sustained intensity.
- In multiplayer, evenly matched opposition (matchmaking) is the main source of flow, however good the rules are.
- **Solved decisions are boring even when balanced.** Riot's own teaching game becomes dull because there is almost always an easily calculated optimal move and playthroughs barely differ: low depth, low variance.
- **Core game loop**: the repeated set of actions. Describe it at successive levels of abstraction (Mario: traverse, hit blocks, collect, defeat enemies, reach flag → level, level, level, boss). Designing it explicitly lets you audit difficulty, pacing, spacing of goals and time-to-goal.
- **Satisfaction = anticipation + decisive, ceremonious payoff.** A consistent loop lets players build expectations; meeting them unambiguously, with visual and audio ceremony and a tangible reward, is what feels good. Counter-examples: epic loot found lying on the ground (no anticipation), a boss whose death is unclear (no decisiveness).
- **Loop length and difficulty must match the audience**: players seeking instant gratification bounce off long, complex, punishing loops; experienced players tolerate them.

### Rules, thematics and complexity
- **Thematic**: the unifying idea across mechanics, narrative, audio, visuals. **Resonance** is what happens when all of them align — heightened feeling, positive or negative (horror resonates through dread). **Dissonance** pulls the player out: a children's aesthetic on a highly complex game, a "dragon" whose attack is throwing rocks.
- The role-play test for a themed mechanic: *can the player imagine being that character while doing this?*
- Themes carry **cultural expectations** (a greedy, hot-tempered dragon reads wrongly to an audience for whom dragons are auspicious).
- **Narrative is the glue** between gameplay and theme: it supplies motivation for the conflict. The same narrative skeleton with a different thematic gives a different game (Finding Nemo vs Taken).
- **Complexity** is "the amount of information a player needs to know in order to make a decision" — roughly, the number of sentences needed to explain it. It is **not difficulty**, and it is always a **cost**: it lowers accessibility, delays the moment the game becomes fun, and delays real understanding.
- **Piggybacking**: use what players already know to carry rules for free. "Fire spreads" explains a board that progressively becomes unusable with no extra rules text. A good theme makes mechanics self-explanatory; a bad one forces every rule to be taught.
- Restrictions breed creativity (Mark Rosewater): when brainstorming, impose a constraint.

### Interaction: depth, breadth, elegance
- **Mechanics**: what players call rules — "the things the player can and cannot do".
- **Depth**: the ability of a player's decisions to produce *meaningfully different outcomes*.
- **Breadth**: the number of decisions available at one moment. A cause of analysis paralysis; Riot's rule of thumb is two to five choices.
- **Elegance** = depth ÷ complexity. Adding options adds depth at a steep complexity price: going from rock-paper-scissors to five options raises the relationships to memorise from 3 to 10 for a small gain. The worst case is high complexity with low depth.
- **Hide complexity until it is relevant** (segmented rules, a small starting subset).
- **Depth is not always the goal**: Submission and Sensation games need far less of it than Challenge games. Don't criticise a relaxing game for lacking depth.
- Mechanics that take control away (automatic units deciding the outcome, elimination before a player can act) reduce satisfaction even if balanced.

### Process tools from the curriculum
- **Iteration path**: Setting → Player → Goal → Opposition, explored one branch at a time until it is prototypable. **Idea spiralling**: chain "what if?" questions ("what if you picked up power-ups?" → "what if everyone had them?" → "what if the trash can was a player?"). **Backtracking**: if a branch dies, go back one decision, not to the start; only when all branches are exhausted reconsider player, setting or premise.
- **New mechanics come from the theme**: list what is true of the setting (cities have districts, wind, litter) and turn behaviours into rules.
- **Paper prototype** first: fast, cheap, a friend plays the AI. "Make fast decisions, test them and fix them later."
- **Five Whys**: ask "why?" of a problem until you reach the cause, so you fix causes and not symptoms. Use it on the user's complaints about their own design ("the middle is boring" → why?).
- **Fail faster**: for every design that ships, many are scrapped; that is the process, not a sign of failure.
- State an explicit goal for an iteration ("increase depth of the tank's choices"), not "improve the game".

## 2. Koster's *A Theory of Fun*: the book's own checklist

Beyond the summary in `foundations.md`:

- **Chunking and grokking.** The brain compresses what it masters into routines it no longer has to think about. Fun lives in the stretch between noticing a pattern and having fully absorbed ("grokked") it. Once grokked, the game is done: "the destiny of games is to become boring". A design is as long-lived as the supply of patterns it can still offer.
- **Noise versus pattern.** What looks like noise is a pattern not yet perceived. Too chaotic and players give up; too regular and they finish quickly.
- **Ways a game becomes boring** — a diagnostic list. The player:
  - sees through it in the first few minutes (too trivial);
  - sees there is depth but judges it not worth learning (wrong audience);
  - can't perceive any pattern at all (noise);
  - is shown new patterns too slowly (too easy, feels repetitive);
  - is shown new patterns too fast (too hard, gives up);
  - has mastered everything (exhausted).
- **Elements of a successful game** (Koster's list — use as a completeness check on a core loop):
  1. **Preparation** — choices before the challenge that affect the odds (loadout, build, positioning).
  2. **A sense of space** — a landscape, board or network of relationships to operate in.
  3. **A solid core mechanic** — one intrinsically interesting rule into which content can be poured.
  4. **A range of challenges** — the content.
  5. **A range of abilities** needed to solve them — "if all you have is a hammer", the game is one-dimensional.
  6. **Skill** in using those abilities — bad choices lead to failure.
- And three properties of the learning experience: a **variable feedback system** (better play earns better results), the **mastery problem** handled (experts must not profit by farming trivial encounters; novices must not be locked out), and **failure with a cost** (at minimum an opportunity cost, so the next attempt is prepared differently).
- **Players optimise.** They will take the most efficient, lowest-risk route to the reward — including exploits and grinding easy content — even when it's less fun. If the design allows a boring optimal strategy, players will find it and then blame the game. Ask of any idea: *what is the laziest way to win?*
- **Dressing versus mechanics.** The formal system teaches one thing; the fiction on top changes what the experience means (Koster's thought experiment re-skins a falling-block puzzle as something horrific without changing a rule). So theme is not decoration — but it also cannot rescue a dull system.
- **Different brains like different problems.** People gravitate to games matching their existing strengths; a design should know whom it is for.
- **"Fun" is only one of several enjoyments** games deliver: fun proper (mastering a problem mentally), aesthetic appreciation, visceral reactions (physical mastery), and social status manoeuvres. A game can succeed on the others.
- **Games teach.** Historically: odds and prediction, spatial relationships, memory, reactions, teamwork, social power. Koster argues designers bear responsibility for what their systems teach, and that games can aim higher than power fantasies.
- In later talks Koster called the book's original framing narrow; the 2025 essay summarised in `foundations.md` is his fuller, current statement.

## 3. Design patterns: a vocabulary and a method

Björk and Holopainen (*Patterns in Game Design*, 2004) define **game design patterns** as "semiformal interdependent descriptions of commonly reoccurring parts of the design of a game that concern gameplay". They deliberately dropped the problem–solution format of architecture and software patterns, for three reasons worth remembering in a critique: design is not only removing defects; many "problems" are solved simply by a more specific pattern; and adding, removing or changing one pattern affects many aspects of play at once, so patterns can't be applied mechanically. The book and its CD hold over 200; every one printed in the book is summarised in `patterns-catalog.md` — open it to look a pattern up or to browse an area.

### The pattern template and the five relations
Each pattern has a **name**, a one-sentence **core definition**, a **general description** with example games, **using the pattern** (the choices it forces on the designer), **consequences** (what it does to gameplay) and **relations**:

- **Instantiates** — its presence causes another pattern to be present (*Dice* instantiates *Randomness*).
- **Instantiated by** — patterns that produce it (*Race* is instantiated by *Traverse* + *Symmetric Goals*). Sometimes it takes two together.
- **Modulates / Modulated by** — tunes another pattern that already exists (*Diminishing Returns* modulates *Investments*).
- **Potentially conflicting with** — hard to have both at the same level of play (*Competition* and *Cooperation* coexist in team games only because they sit on different levels).

Relations are tendencies, not guarantees. Patterns may be **intentional or emergent**; high-level ones (Tension, Game Mastery) are usually emergent, are hard to design directly and are mostly found by play testing. An emergent pattern, once spotted, is either adopted and tuned or suppressed.

That gives the model for reasoning about any mechanic in a critique: **name it, state what it tends to cause, state what it needs in order to work, and state what it fights with.**

### The component framework (chapter 2)
A checklist for "what hasn't this pitch defined?". Playing is modelled as making changes to a game state; components fall into four groups, from most abstract to most concrete:

- **Holistic** — how play sits in the player's life: *game instance* (one whole game), *game session* (one player's whole participation), *play session* (one uninterrupted sitting), *setup* and *set-down* sessions, *extra-game activities* (skins, screenshots, comics, high-score talk). Where saves and pauses are allowed determines play-session length, and reaching a save point becomes a goal in itself. A persistent online game is one instance with many non-overlapping sessions.
- **Boundary** — what is allowed and why: *rules*, *modes of play* (different action sets — the inventory screen, Pac-Man after a power pill), *goals and subgoals* (almost every game has a hierarchy; games that can't be won need player-set goals).
- **Temporal** — what happens: *actions* (player input to the state), *events* (state changes the player can perceive), *closures* (meaningful, usually irreversible moments of completion or loss — "goals are part of the game, closures happen when playing"), *end conditions* and *evaluation functions* (which is where rewards and penalties come from).
- **Structural** — what is manipulated: *game facilitator* (who keeps the state — the players, a game master, the software), *players* (including computer-controlled ones; the authors suggest reading Pac-Man's ghosts as players of Tag), *interface*, *game elements* (the world, avatars, units, neutral elements competed for, bookkeeping tokens) and *game time* (how state changes map to real time).

Critic's shortcuts from this: ask how long one play session is and what ends it; list the closures a player gets in the first ten minutes (few closures = little sense of progress); count the modes of play (each costs learning); check that every action produces a perceivable event.

Their Pac-Man analysis: holistic — *Lives, High Score List, Meta Games*; boundary — *Collection, Levels, Role Reversal*; temporal — *Time Limit, Movement, Geometric Rewards for Investments*; structural — *Enemies, Power-Ups, Inaccessible Areas*.

### The catalogue, by chapter
Use this as a menu when describing an idea or looking for a missing ingredient.

| Area | Patterns (selection) |
|---|---|
| Game elements | Game World, Reconfigurable Game World, Levels, Inaccessible Areas, Consistent Reality Logic, Enemies, Boss Monsters, Deadly Traps, Obstacles, Avatars, Units, Tools, Pick-Ups, Power-Ups, Clues, Score, High Score Lists, Lives, Strategic Locations, Chargers |
| Resources | Resources, Producer-Consumer, Ownership, Resource Management, Investments, Diminishing Returns (plus Limited / Renewable / Non-Renewable / Shared / Secret Resources, Converters, Containers) |
| Information | Imperfect Information, Perfect Information, Uncertainty of Information, Symmetric / Asymmetric Information, Public Information, Communication Channels, Indicators, Game State Overview, Fog of War |
| Actions and events | Combat, Movement, Maneuvering, Aim & Shoot, Construction, Privileged Abilities, Asymmetric Abilities, Limited Set of Actions, Downtime, Experimenting, Transfer of Control, Interruptible / Extended / Irreversible Actions, Focus Loci, New / Improved Abilities, Ability Losses, Save-Load Cycles, Rewards, Penalties, Illusionary Rewards, Ultra-Powerful Events |
| Narrative, predictability, immersion | Delayed Effects, Hovering Closures, Illusion of Influence, Perceived Chance to Succeed, Immersion, Anticipation, Freedom of Choice, Creative Control, Storytelling, Narrative Structures, Tension, Characters, Character Development, Identification, Higher-Level Closures as Gameplay Progresses, Surprises, Cut Scenes, Easter Eggs |
| Social interaction | Competition, Conflict, Player Killing, Betrayal, Cooperation, Team Play, Alliances, Roleplaying, Constructive Play, Player Decided Results, Social Interaction, Trading, Bidding, Bluffing, Negotiation, Social Dilemmas |
| Goals | Gain Ownership, Overcome, Stealth, Eliminate, Rescue, Capture, Evade, Conceal, Race, Collection, Guard, Survive, Traverse, Gain Information, Gain Competence, Exploration |
| Goal structures | Predefined / Optional / Interferable / Player Defined Goals, Dynamic Goal Characteristics, Preventing Goals, Hierarchy of Goals, Tournaments, Incompatible Goals, Selectable Sets of Goals, Supporting Goals, Symmetric / Asymmetric Goals, Committed Goals |
| Sessions | Real-Time, Turn-Based, Synchronous, Asynchronous, Single-Player, Multiplayer Games, Closure Points, Player Elimination, Analysis Paralysis, The Show Must Go On, Agents |
| Mastery and balancing | Game Mastery, Empowerment, Timing, Rhythm-Based / Dexterity-Based Actions, Memorizing, Puzzle Solving, Luck, Tradeoffs, Randomness, Risk/Reward, Predictable Consequences, Limited Planning Ability, Strategic Knowledge, Stimulated Planning, Balancing Effects, Symmetry, Team Balance, Right Level of Difficulty, Right Level of Complexity, Handicaps, Paper-Rock-Scissors |
| Meta, replay, learning | Meta Games, Replayability, Varied Gameplay, Smooth Learning Curves |

### Lookup: "the design lacks X — what produces it, and what does that cost?"
Taken from the book's relation lists (trimmed). This is the most directly useful part for Improve: find the missing experience in the left column, check which producers the idea already has, propose one it lacks, then check the conflicts.

| Wanted | Core definition | Commonly produced by | Tuned by | Tends to fight with |
|---|---|---|---|---|
| **Tension** | Caring about an outcome without having full control over it | Risk/Reward, Tradeoffs, Lives, Penalties, Boss Monsters, Shrinking Game World, Time-limited or Extended Actions, Delayed Effects, Betting, Leaps of Faith, Betrayal, Bluffing, Social Dilemmas, Shared Resources, Uncertainty of Information, Stealth, Player Elimination, Higher-Level Closures | Anticipation, Time Limits, Near Miss Indicators, Progress/Status Indicators, Save-Load Cycles, Game Pauses | Perfect Information, Reversability, Replayability, Downtime |
| **Anticipation** | Being able to predict coming events one cares about | Hovering Closures, Delayed Effects, Predictable Consequences, Rewards, Planned Character Development, Player Defined Goals, Turn Taking, Betting | Time Limits, Imperfect Information, Near Miss Indicators, Red Herrings | Surprises, Analysis Paralysis |
| **Tradeoffs** (interesting decisions) | Players must choose between options and compare values | Incompatible Goals, Resource Management, Limited Resources, Budgeted Action Points, Time Limits, Risk/Reward, Converters, Selectable Sets of Goals, Delayed Effects, Bidding, Area Control | Supporting Goals, Attention Swapping | — (but it instantiates Analysis Paralysis) |
| **Risk/Reward** | The chance of a reward is linked to the risk of a penalty | Randomness, Imperfect Information, Limited Resources, Extended or Interruptible Actions, Leaps of Faith, Betting, Role Reversal, Area Control, Guard, Bluffing, Betrayal | Penalties, Rewards, Geometric/Arithmetic Rewards for Investments, Reversability | Predictable Consequences |
| **Game Mastery** | Skilful and unskilful play are clearly distinguishable | Timing, Rhythm- and Dexterity-Based Actions, Memorizing, Puzzle Solving, Tradeoffs, Risk/Reward, Strategic Knowledge, Resource Management, Limited Resources, Smooth Learning Curves, Right Level of Difficulty/Complexity, Experimenting | Levels, Asymmetric Abilities, High Score Lists, Tournaments, Spectators | Balancing Effects, Randomness, Luck |
| **Empowerment** | Players feel they can affect events and the outcome | Freedom of Choice, New / Improved / Privileged Abilities, Creative Control, Stimulated Planning, Game Mastery, Player Constructed Worlds, Producers, Converters | Time Limits, Role Reversal | Player Balance, Team Balance |
| **Freedom of Choice** | Players can make choices that seem to differ | Optional / Player Defined / Selectable Goals, Asymmetric Abilities, Budgeted Action Points, Construction, Creative Control, Trading, Resource Management | Limited Resources, Perceived Chance to Succeed | Predefined Goals, Limited Set of Actions, Narrative Structures, Ultra-Powerful Events, Downtime, Penalties |
| **Perceived Chance to Succeed** | Players believe, rightly or not, that they can succeed | Predictable Consequences, New/Improved Abilities, Balancing Effects, Right Level of Difficulty, Handicaps, Progress Indicators, Character Development | Randomness, Near Miss Indicators, Smooth Learning Curves | Surprises, Ability Losses, Ultra-Powerful Events, Perfect Information |
| **Varied Gameplay** | Variety within or between sessions | Reconfigurable Game World, Levels, New Abilities, Asymmetric Abilities/Goals, Orthogonal Unit Differentiation, Character Development, Selectable Sets of Goals, Converters, Games within Games, Higher-Level Closures | Exploration, Non-Renewable Resources, Diminishing Returns | Quick Games, Symmetric Resource Distribution, Camping |
| **Replayability** | New challenges or experiences on replay | Varied Gameplay, Game Mastery, Freedom of Choice, Reconfigurable Game World, Asymmetric Abilities/Goals, Optional Goals, Strategic Knowledge, Score, High Score Lists, Tournaments | Imperfect Information, Near Miss Indicators | Surprises, Narrative Structures, Puzzle Solving, Memorizing, Exploration, Tension |
| **Stimulated Planning** | The game encourages planning | Predictable Consequences, Perfect Information, Game State Overview, Irreversible Actions, Delayed Effects, Investments, Resource Management, Tradeoffs, Limited Set of Actions, Turn Taking | Limited Foresight, Limited Resources, Downtime | — (instantiates Analysis Paralysis) |
| **Higher-Level Closures as Gameplay Progresses** (escalation) | Closures become more important as the game goes on | Hierarchy of Goals, Boss Monsters, Shrinking Game World, Tournaments, Last Man Standing, Non-Renewable Resources, Empowerment | Right Level of Difficulty, Red Queen Dilemmas | — |
| **Smooth Learning Curves** | Smooth progress from novice to master | Consistent Reality Logic, Experimenting, Clues, Helpers, Combos, Handicaps, Save-Load Cycles, Right Level of Difficulty/Complexity | Levels, Inaccessible Areas, New Abilities | — |

Two unwanted patterns to diagnose rather than add:

- **Downtime** — the player can't affect the outcome for a while. Caused by Turn Taking, Analysis Paralysis, Player Elimination, Spawning, Cut Scenes, Extended Actions, Ability Losses. It isn't always bad (it instantiates Tension and Anticipation), but it conflicts with Immersion and Freedom of Choice.
- **Analysis Paralysis** — planning time explodes because consequences are predictable and options many. Caused by Perfect Information, Predictable Consequences, Freedom of Choice, Tradeoffs, Irreversible Actions, Budgeted Action Points. Countered by Time Limits, Randomness, Limited Foresight, Limited Planning Ability, Limited Resources, Experimenting.

Note the genuine tensions the table exposes, because they are the usual design dilemmas: **Tension vs Replayability and Reversability** (the more can be undone or re-rolled, the less any moment matters), **Game Mastery vs Balancing Effects and Luck** (catch-up mechanics blunt skill), **Freedom of Choice vs Narrative Structures**, **Surprises vs Anticipation and Perceived Chance to Succeed**, and **Replayability vs Narrative/Puzzle/Exploration content** (anything consumed by knowing it).

### Uses, as critique moves (chapter 4)
1. **Analyse**: describe the idea as a small set of patterns. Do a structural pass from the pitch (quick, ordered), expand it by walking the component framework and the relation lists, then — where possible — watch play, because emergent patterns (*Illusion of Influence*, *Perceived Chance to Succeed*, player balance, emotional response) can't be predicted from a document. Isolated groups of patterns that relate to nothing else are a sign of a bolted-on feature.
2. **Develop a concept**: take the three to five defining patterns and refine each through its subpatterns; look at how they interact. Their example: a team shooter as *Team Play + Cooperation + Aim & Shoot + First-Person View*, where noticing *Extended Actions* and *Collaborative Actions* in several of them suggests splitting Aim & Shoot between two players.
3. **Stress-test**: pick random patterns not in the design and ask whether they were overlooked, would break the intended gameplay, or would make it too complex.
4. **Solve a problem**: to *add* a missing experience, find a pattern that instantiates it and that the design lacks, then follow what that pattern needs (to raise *Tension* in a team game: add *Betrayal* → needs *Individual Rewards* for a *Committed Goal* → that is *Negotiation* → which needs *Safe Havens* → which become *Strategic Locations* to guard). To *remove* an unwanted effect, identify its pattern, list what typically causes it, and change those causes.
5. **Generate ideas**: pick patterns at random and imagine the game (*Last Man Standing + Shared Resources + Safe Havens* → players who can't attack each other but can starve each other of a shared supply); or take a known pattern and break, modify or add to it.
6. **Communicate and compare**: a design choice can be justified by pointing to games using the same pattern or by saying what replacing it would change — "an FPS where we increase Tension by not having Safe Havens and only allowing saving at specific Save Points". Games sharing the idea's defining patterns are its real competitors, and genres are better described as pattern bundles than by store tags.

The authors' own caveat applies: patterns are a living vocabulary to use, ignore or modify — not a machine for cranking out games. Don't recite pattern names at the user; use them to make a consequence visible.

## 4. Systems: parts, loops, wholes, and the internal economy

### Sellers, *Advanced Game Design: A Systems Approach*
Core thesis: **game design is system design.** A system is parts that affect each other to form loops, which together create a whole with properties none of the parts has. The designer's skill is shifting focus between three levels:

- **Whole** — the experience and concept (the game+player system).
- **Loops** — the looping systems that produce behaviour.
- **Parts** — the things in the game with their attributes, values and behaviours.

A design that is strong at one level and vague at another is a common failure: a vivid vision with no loops ("in the clouds"), or a pile of detailed parts with no whole ("in the weeds").

- **Reinforcing and balancing loops.** Reinforcing loops amplify (the rich get richer, snowballing); balancing loops push back toward equilibrium (rubber-banding, upkeep costs). Unchecked reinforcing loops give runaway leaders and foregone conclusions; all-balancing designs feel static. Ask where each kind lives in the design.
- **Four principal loops** in any game: the game's internal model loop; the player's mental loop (their model of the game); the **interactive loop** between the two; and the designer's loop observing the game+player system from outside.
- **Interactivity operates at several timescales**, from fast to slow: action/feedback (reflex, moment-to-moment), short-term cognitive (puzzles, tactics), long-term cognitive (strategy, planning), social, emotional, and cultural. Faster loops are more immediately engaging but shallower; slower ones are deeper and need more commitment. Good games run several at once — check which the idea uses and which it ignores. *Engagement* is the player choosing to keep their mental loop coupled to the game's.
- **Three kinds of gameplay loops**: **engines** (produce resources; can be invested to boost output or braked), **economies** (exchange one resource for another of different value — where trade-offs live), **ecologies** (parts that hold each other in balance, like predator and prey). Most rich games combine them.
- **Concept document**: a concept statement (one or two sentences), genre, target audience, unique selling points; then product description (player experience, look and sound, world fiction, monetisation, technology/scope); then detailed design (core loops, objectives and progression, game systems). The brief template in this skill is a compact version of the same thing.
- **Balance**: transitive systems (things ranked by cost/benefit — balance by keeping power proportional to cost) versus intransitive systems (rock-paper-scissors — balance by ensuring every option has an answer). Progression is tuned through power curves.
- **Practice**: find the fun fast; prototype to answer a specific question; playtest early.

### Adams & Dormans, *Game Mechanics: Advanced Game Design*
The other book with this title treats mechanics as an **internal economy** of resources flowing between places, and introduces *Machinations* diagrams to model it.

- **Emergence versus progression** (after Jesper Juul): games of emergence get many situations from few rules; games of progression deliver pre-authored challenges in sequence. Most games mix them; the mix determines content cost and replayability.
- **Four economic functions**: **sources** create resources, **drains** remove them, **converters** turn one into another, **traders** move them between owners. Any resource without a meaningful drain inflates until it is meaningless; any resource without a second use offers no decision.
- **Feedback loops**: *positive* feedback amplifies differences (snowball; exciting, but decides games early), *negative* feedback dampens them (keeps games close; can feel like punishing success). Their speed and strength shape the whole arc of a session — ask what the curve of a typical playthrough looks like.
- **Recurring economy patterns**, grouped:
  - *Engines*: Static Engine (steady income), Dynamic Engine (income you can invest in), Converter Engine (resources looped through converters), Engine Building (constructing the economy *is* the game).
  - *Friction*: Static Friction (fixed upkeep), Dynamic Friction (upkeep that grows with success), Stopping Mechanism (diminishing returns on a repeated action), Attrition (players drain each other).
  - *Escalation*: Escalating Challenge, Escalating Complexity, Arms Race.
  - *Other*: Playing Style Reinforcement, Multiple Feedback, Trade, Worker Placement, Slow Cycle.
  - A dynamic engine with no friction is a snowball; dynamic friction is the standard counterweight. Stopping mechanisms are the standard cure for one dominant action.

### Questions these give a critic
- List the **resources** (including time, health, attention, risk). For each: where does it come from, where does it go, what are its *two* competing uses?
- Where is the **reinforcing loop** that makes progress feel good, and what **balancing loop** stops it from deciding the game early?
- Which **timescales of interaction** are present? Is anything happening between "this second" and "this whole campaign"?
- Is the game mostly **emergence or progression**, and does the team's capacity match that (see scope in `market.md`)?
- Is the idea defined at all three levels — **whole, loops, parts** — or only at one?

## 5. Giving and using feedback

Riot's rules for playtest feedback apply directly to how this skill should critique:

- **Good feedback is goal-centric.** Judge the design against what the designer is trying to achieve ("you were aiming for a challenging experience and it was not challenging"), and question the goal separately from the implementation.
- **State the problem and why it is one** ("I experienced X and it did not match my expectation because Y"), tied to a value: target audience, kind of fun, game feeling.
- **Actionable and specific.** "This could be better" is neither.
- **Surface problems; offer solutions as examples.** "You should do this" is weak feedback, because there are many ways to solve a design problem. Say "this is the problem; here is *an* example fix".
- **Critique the design, not the designer.**
- **What a player feels is not wrong**, whatever was intended.
- **Prioritise**: sort issues from critical (the game can't be finished) to minor (the opening drags), because time is limited.

And for the "cheapest test" a critique ends with: write down the assumptions to validate before the playtest; give testers the minimum information (first time, only the rules); don't help; note confusion, breakage and pacing; afterwards ask whether they understood the goal, what was unclear, what they hated, what they liked, what one thing they would change, and whether they would play an improved version.

## 6. Sources

- Riot Games, URF Academy game design curriculum (CC BY-NC-SA 4.0): https://www.riotgames.com/en/urf-academy/the-curriculum/ — module 1 "Game Feeling & 8 Kinds of Fun" https://www.riotgames.com/en/urf-academy/fun-and-feeling ; modules on goals and pacing, opposition, rules/thematics/complexity, interaction, final project; curriculum guide with glossary. The curriculum itself draws on Mark Rosewater's GDC talk "Magic: The Gathering — Twenty Years, Twenty Lessons Learned", LeBlanc's eight kinds of fun, the MDA paper, and Extra Credits' "Depth vs Complexity" and "Fail Faster".
- Björk, Lundgren & Holopainen, "Game Design Patterns" (DiGRA 2003) — https://dl.digra.org/index.php/dl/article/view/60 ; Björk & Holopainen, *Patterns in Game Design* (Charles River Media, 2004), read from the PDF the user supplied (archive.org) ; the pattern collection continued as a wiki at gameplaydesignpatterns.org.
- Raph Koster, *A Theory of Fun for Game Design* (2004; 2nd ed. 2013); "A Theory of Fun, 10 Years Later" — https://www.raphkoster.com/?p=4287
- Michael Sellers, *Advanced Game Design: A Systems Approach* (Addison-Wesley, 2018) — https://www.informit.com/store/advanced-game-design-a-systems-approach-9780134667607
- Ernest Adams & Joris Dormans, *Game Mechanics: Advanced Game Design* (New Riders, 2012); Machinations — https://machinations.io
