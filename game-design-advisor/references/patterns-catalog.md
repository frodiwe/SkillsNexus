# Björk & Holopainen, *Patterns in Game Design* — the catalogue

Every pattern printed in Part II of the book (166), read in order from the PDF the user supplied. One line each: what it is, then what it gives (→), what it costs or fights (✕), and how it is tuned (~). The framework, the template and the "what produces X" lookup are in `craft.md` §3; use this file to look a pattern up, to find neighbours of a pattern the idea already has, or to browse an area for something to add, remove or invert.

Names are the book's. A pattern is a recurring design choice, not a recommendation: several are things to avoid (Downtime, Analysis Paralysis, Early Elimination).

## Contents
5 Game elements · 6 Resources and resource management · 7 Information, communication, presentation · 8 Actions and events · 9 Narrative structures, predictability, immersion · 10 Social interaction · 11 Goals · 12 Goal structures · 13 Game sessions · 14 Game mastery and balancing · 15 Meta games, replayability, learning curves

---

## 5. Game elements

**Game worlds**
- **Game World** — the space whose spatial relations constrain movement; classify by continuous/discrete × linear, reticular (graph), 2D, 3D — by how movement is limited, not by how it is drawn (3D-rendered chess is still 2D). → Immersion, Exploration, Consistent Reality Logic. Not every game has one (card games, Rock-Paper-Scissors).
- **Reconfigurable Game World** — players or rules change the layout, element attributes or the "laws of nature" between or during sessions (modular boards, mods, difficulty settings). → Varied Gameplay, Replayability, Handicaps. ✕ Immersion, a reliable Right Level of Difficulty.
- **Levels** — a bounded part of the game played until a goal or end condition. Differ by theme, end condition and primary activity. → Limited Foresight, Closure Points, Hovering Closures, a Hierarchy of Goals, Smooth Learning Curves (small easy first levels).
- **Inaccessible Areas** — visible but not enterable. Makes a small world feel larger, gates progress, becomes a Traverse goal once a key or ability is found. ✕ Freedom of Choice; frustrating when a door looks openable and never is.
- **Consistent Reality Logic** — no internal contradictions (if one crate breaks, all like it break), and actions resemble how the world is understood. → Immersion, Predictable Consequences, Smooth Learning Curves. ✕ Invisible Walls, Lives, Spawning, Easter Eggs, Extra-Game Information, unexplained Rewards. "Games are caricatures of reality" — over-simulating usually hurts.
- **Alternative Reality** — a fiction that justifies rules which contradict ordinary reality. → Emotional Immersion; makes odd mechanics easy to remember. The less like reality, the freer players feel to take chances — and the narrower the audience may be.
- **Moveable Tiles** — parts of the world that move (platforms, pushable blocks). → Timing, Rhythm-Based Actions, The Show Must Go On.

**Objects**
- **Enemies** — elements that hinder the player's goals. First design question: how are they Overcome or Evaded. → Tension, Conflict, Overcome goals, Disruption of Focused Attention, a reason for Alliances. ~ Skills, numbers, Privileged Movement, Alarms. AI that cheats with impossible knowledge damages Perceived Chance to Succeed.
- **Boss Monsters** — a stronger enemy marking the end of a level or story section. → Higher-Level Closures, Tension. Often has an Achilles' Heel.
- **Deadly Traps** — events that kill what enters their area. Three kinds: visible and patterned (→ Timing), detectable by an Outstanding Feature (→ observation), undetectable until sprung (→ Surprises, then Memorizing). ✕ Safe Havens.
- **Obstacles** — hinder the shortest route; removable or bypassable. → Movement Limitations; skilful bypassing shows Game Mastery. ~ difficulty of Traverse and Exploration.
- **Avatars** — one element tightly bound to the player's success, usually the only way to act. Limit its actions early for Smooth Learning Curves; gate areas behind new abilities. Weakly defined personality lets players project. → Focus Loci, Immersion, Ownership. ✕ Units, God Views.
- **Units** — several controllable elements, individually expendable. → Stimulated Planning, Resource Management, Orthogonal Unit Differentiation, Tradeoffs in which to build. ✕ Avatars; Attention Swapping can break the Right Level of Complexity unless there is a Game State Overview. Hand them out over time to avoid Analysis Paralysis.
- **Tools** — carried objects that enable actions otherwise unavailable. → New/Improved/Privileged Abilities, Collecting, Perceived Chance to Succeed; contested or droppable tools → Competition and Races. Knowing which to build = Strategic Knowledge.
- **Controllers** — fixed objects that enable actions (levers, cannons, build sites). Public: whoever holds the spot can use it → Strategic Locations, Area Control. Buttons are the archetype.
- **Alarms** — signal a state change (detected, objective taken). → Disruption of Focused Attention, Game State Overview; fail-state or Penalty (Time Limit, more Enemies) for Stealth. Letting players raise false alarms → Bluffing.
- **Pick-Ups** — collectable elements, in essence Resources. Decide what they are for (one use, or several → Tradeoffs), whether renewable, where produced. Caps or Diminishing Returns keep Player Balance. Their absence is a Trace.
- **Power-Ups** — time-limited advantage. → Ephemeral Goals, Strategic Locations; the timer adds Tension. ✕ Player Balance (advantage without a matching cost).
- **Clues** — information on how to reach goals: advice, encouragement (incl. Near Miss Indicators), warning. Helpers and Traces are the in-fiction forms. → Smooth Learning Curves, Right Level of Difficulty (more clues when progress is slow), Tension by foreshadowing. ✕ Consistent Reality Logic and Emotional Immersion when they are arrows and pop-ups.
- **Extra-Game Information** — in-game information about things outside the world (controls, tutorials). → the game can start fast and teach later (Right Level of Complexity). ✕ Immersion.
- *(On the book's CD, named only in print: Invisible Walls, God's Finger, Mule, Buttons, Helpers, Traces, Resource Generators, Tiles, Dice, Cards, Card Hands, Drawing Stacks, Discard Piles.)*

**Abstract objects**
- **Score** — numeric measure, often the definition, of success. Decide what earns points and how much; several sources → Freedom of Choice, Varied Gameplay, Replayability. Visible scores → Game State Overview and Dynamic Alliances against the leader (a Balancing Effect), but invite Analysis Paralysis and remove the Surprise of an unexpected winner. → Stimulated Planning. ✕ Save-Load Cycles make it meaningless.
- **High Score Lists** — ranking against past plays. → Meta Game, Player Defined Goals, Replayability, Competition in Single-Player Games, Social Status.
- **Lives** — number of chances before the session ends. Decide what costs a life, what else is lost with it, how many, whether renewable, where you respawn. → Tension, Survive as a Continuous Goal. ✕ Consistent Reality Logic.
- *(CD only: Parallel Lives, Cameras, Ghosts, Book-Keeping Tokens.)*

**Locations**
- **Strategic Locations** — places that advantage whoever controls them, explicitly (a resource, a controller) or by topology (the centre in chess). → Strategic Knowledge, Gain Ownership and Area Control goals.
- **Outstanding Features** — non-interactive landmarks that convey information; lure or dissuade. → Game World Navigation, easier Exploration. ✕ Surprises.
- **Chargers** — locations that change your resources while you stand there (boost pads, repair bays). Staying is a Risk/Reward tradeoff.
- *(CD only: Resource Locations, Goal Points, Save Points, Spawn Points, Safe Havens.)*

## 6. Resources and resource management

**Types**
- **Resources** — what funds actions or is depleted by others' actions; time counts once there is a Time Limit. Design questions in order: what is it *for* (one resource with several uses → Tradeoffs and Right Level of Complexity — *San Juan*'s cards are goods, money and buildings at once); how is it obtained; can it be stored, stolen, traded, converted, lost; does it expire. Contested resources that also build the units that contest them → **Red Queen Dilemma**. → quantifiable progress, Stimulated Planning, Emotional Immersion.
- *(CD only: Secret Resources, Limited Resources, Non-Renewable Resources, Renewable Resources, Closed Economies.)*

**Control**
- **Producer-Consumer** — the pair that sets a resource's lifetime and so the flow of play; chained through Converters and Containers into networks. Start with one and add more as the game progresses to raise complexity. Letting players control either end increases the sense of control — but long chains ✕ Illusion of Influence and Predictable Consequences (nobody can trace what their action did).
- **Ownership** — who has access to what: pieces, cards, areas, goals, information; permanent, transferable, shared or persistent across sessions (collectible cards). → Tension when it can be lost, Emotional Immersion, Identification; motivates Gain Ownership, Capture, Guard, Rescue, Collection, Trading, Area Control. Strongest for things players made (Creative Control); weaker for Renewable than for Non-Renewable Resources.
- **Resource Management** — planning and controlling resource flows to reach goals. Needs Limited Resources. → Stimulated Planning, Cognitive Immersion, Game Mastery. **Becomes dull without Tradeoffs and Risk/Reward** — when supply is unbalanced or one use dominates. Attention itself can be the managed resource (Attention Swapping).
- *(CD only: Producers, Consumers, Converters, Container, Shared Resources, Symmetric / Asymmetric Resource Distribution.)*

**Progress**
- **Investments** — committing resources now for a later reward (Tetris's four-row set-up, research ladders, character skills). Needs Predictable Consequences or nobody invests. → Stimulated Planning, Risk/Reward, Delayed Effects, Committed Goals. Treadmilling (grinding) is investment of the player's time. Returns can be arithmetic, geometric, random, or Paper-Rock-Scissors against others' investments.
- **Diminishing Returns** — the same investment yields less over time. → Player Balance, a soft cap that keeps the feeling of progress, a push toward Varied Gameplay.
- *(CD only: Arithmetic Rewards for Investments, Geometric Rewards for Investments.)*

## 7. Information, communication, presentation

**Quality**
- **Imperfect Information** — something about the state is unknown or wrong: missing (→ Gain Information, Exploration, Unknown Goals) or faulty (→ Red Herrings, Bluffing). → Anticipation, Surprises, Limited Foresight, Leaps of Faith, a longer-lived Perceived Chance to Succeed. Players must know *that* something is hidden for it to be a goal. Can cause Analysis Paralysis (deducing hidden cards) or prevent it (hidden enemy bases let you focus locally). For Replayability the hidden content must change between plays.
- **Perfect Information** — full reliable access to (part of) the state. → Predictable Consequences, Stimulated Planning. ✕ Tension, Perceived Chance to Succeed (the outcome becomes obvious), and risks Analysis Paralysis unless the state space is large (chess, Go) or there is Randomness, Negotiation or Dynamic Alliances. Shown briefly then hidden → Memorizing.
- **Uncertainty of Information** — information exists but its reliability is doubtful (simultaneous orders in *Diplomacy*, Mastermind's pegs, "enemy here, 80%"). Arises wherever information travels separately from the thing it describes. → Tension, Limited Planning Ability; needed for Secret Alliances.
- *(CD only: Fog of War, Red Herrings.)*

**Distribution**
- **Symmetric Information** — everyone knows the same. → strategic play, Stimulated Planning; self-balancing through alliances against a visible leader. ✕ Bluffing, secret tactics; "I think that you think" can spiral into Analysis Paralysis.
- **Asymmetric Information** — players know different things (card hands, hidden goals, a team leader's overview). → Bluffing, Betrayal, guessing, Gain Information goals, Secret Alliances. Unbalanced unless the knowledge is itself a designed ability.
- **Public Information** — non-players can see the state. → Spectators, Social Status, collected statistics as Strategic Knowledge. Risk: spectators feeding information back to players.

**Access**
- **Communication Channels** — how players send messages: face-to-face or mediated, synchronous or asynchronous, verbal or not; the game state itself is a channel. Prerequisite for Social Interaction; restricting the channel can *be* the game (Pictionary). Noise or lying → Uncertainty of Information.
- *(CD only: Indirect Information, Direct Information.)*

**Indicators** *(all CD only: Outcome, Progress, Near Miss, Goal, Status Indicators.)*

**Presentation**
- **Game State Overview** — information beyond what the player's own elements can observe (minimap, score table, log). → Strategic Knowledge, Stimulated Planning, Perceivable Margins, alliances against leaders. ✕ Surprises, Limited Foresight, Leaps of Faith, Reconnaissance (unless combined with Fog of War); costs attention, so suits Turn Taking.
- *(CD only: First-Person Views, Third-Person Views, God Views.)*

## 8. Actions and events

**Actions**
- **Combat** — actions meant to overcome opponents; the oldest theme because it gives clear goals, opponents and outcomes. Turn-based: an evaluation function the player tries to load with modifiers; real-time with an Avatar: Timing, Aim & Shoot, Combos; with Units: Collaborative Actions, Attention Swapping, Strategic Locations. → Tension, Conflict, Risk/Reward, Tradeoffs.
- **Movement** — moving elements in the world; prerequisite for Race, Capture, Evade, Exploration, Delivery, Traverse, Stealth. Difficulty = degrees of freedom + momentum etc.; balance Right Level of Complexity against Freedom of Choice. Turn-based movement → Puzzle Solving; real-time → Maneuvering.
- **Maneuvering** — real-time control of movement around Obstacles and Enemies. ~ speed (dexterity) or number of things to track (Attention Swapping). → Spatial Immersion.
- **Aim & Shoot** — aligning two points and acting, not necessarily a weapon (grappling hook, camera in *Pokémon Snap*). Harder with movement of either end, sway, Surprises, Tension. Requiring a resource per shot → Risk/Reward of "now or wait". ✕ God Views, Obstacles, Disruption of Focused Attention.
- **Construction** — introducing new elements as deliberate building. Wide variety → Freedom of Choice, Creative Control, Experimenting, Player Defined Goals; scarce inputs → Exploration, Trading. An Investment that is experienced as Constructive Play. ✕ Eliminate goals.
- *(CD only: Tile-Laying, No-Ops, Camping, Collecting, Spawning, Betting, Movement Limitations, Game World Navigation, Leaps of Faith.)*

**Action control**
- **Privileged Abilities** — actions some players have and others lack. → **Empowerment**, Competence Areas and Social Status in teams, Stimulated Planning when earned, Gain Competence goals. ✕ Player Balance and Team Balance — unless matched across teams, timed (Power-Ups), or handed out by position. Racing to match each other's abilities → Red Queen Dilemma.
- **Asymmetric Abilities** — players or units differ in available actions. → Varied Gameplay, Replayability, Team Play (division of labour forces coordination). Raises complexity. Balance by Paper-Rock-Scissors, rotating roles, playing every pairing, or Handicaps. ✕ Symmetry, Player Balance.
- **Limited Set of Actions** — few choices at a time (fold/call/raise). Easy to learn; → Stimulated Planning, and with high stakes, Tension. ✕ Freedom of Choice locally (not necessarily strategically, as chess shows); can still produce Analysis Paralysis when consequences are predictable but far-reaching.
- **Downtime** — the player cannot meaningfully affect the outcome for a while (others' turns, death, cutscenes, loading, grind). Planning time is *not* downtime. Small doses → Anticipation, a release of Tension after a Closure Point, a mild Penalty. Too much ✕ Immersion, Freedom of Choice. Reduce with Limited Planning Ability, time limits, Negotiation or planning on others' turns. Worst with Early Elimination.
- **Experimenting** — acting to learn how cause and effect work. Needs Imperfect Information about rules or state and **cheap failure** (reversible actions, Save-Load, quick restarts, safe areas). → Cognitive Immersion, Smooth Learning Curves, Strategic Knowledge; a remedy for Analysis Paralysis (try instead of deducing). ✕ Competition, Irreversible Actions, Non-Renewable Resources.
- **Transfer of Control** — ownership of an element passes between players or to/from the system (trade, capture, conversion). → Varied Gameplay, Negotiation or Conflict, Emotional Immersion at gain and loss.
- **Interruptible Actions** — actions others can stop before they take effect (blocks, counters, being shoved off course in *RoboRally*). → Interferable Goals, a Balancing Effect on Irreversible Actions.
- **Focus Loci** — the elements through which the player acts: Avatar, Units, Characters, God's Finger (cursor); cards can be too. Choice defines what is under direct vs Indirect Control and what the player identifies with.
- **New Abilities** — actions gained during play. → Empowerment, Gain Competence goals, Smooth Learning Curves (hand them out as play unfolds), Varied Gameplay, Character and Team Development; choosing which → Planned Character Development. Balance by pairing with an Ability Loss or putting it in the same action budget. Can be a Penalty (a disease you now spread). ✕ Player Balance.
- **Improved Abilities** — higher chance or stronger effect of an existing action. Easier to justify in fiction than New Abilities. ~ Diminishing Returns so the strong don't pull away.
- **Ability Losses** — an action is taken away (as Penalty, Damage, respawn, Role Reversal). Lowers complexity while raising difficulty. Players resist story-imposed losses, especially with Save-Load. ✕ Freedom of Choice, Illusion of Influence, Perceived Chance to Succeed.
- **Decreased Abilities** — weaker or less reliable action (*RoboRally* damage = fewer cards). Raises difficulty without changing complexity. ✕ Perceived Chance to Succeed if pushed to near-zero.
- **Extended Actions** — actions that take time and exclude others meanwhile (capturing a point, building a unit, taking a photo under fire). → Stimulated Planning, Tension if interruptible, Hovering Closures, Perceivable Margins; with one Focus Locus they become Downtime, with many they reward Attention Swapping.
- **Irreversible Actions** — effects cannot be undone (*Sokoban*'s cornered box, a level left behind). Each is a closure; they drive Narrative Structures. → Stimulated Planning, possibly Analysis Paralysis. ✕ Experimenting, Save-Load Cycles.
- **Save-Load Cycles** — returning to stored states. Anywhere-saves → Freedom of Choice, Experimenting, Smooth Learning Curves; Save Points → goals to reach and more Tension. ✕ Irreversible Actions, Penalties, Surprises, Leaps of Faith, Immersion, Score, Multiplayer; make repeated Puzzle Solving pointless.
- *(CD only: Attention Swapping, Damage, Privileged Movement, Indirect Control, Area Control, Budgeted Action Points, Turn Taking.)*

**Rewards and penalties**
- **Rewards** — something positive for completing a goal. Players must know of the reward and find it purposeful. In-game (abilities, resources, tools — permanent if tied to a Character, losable if tied to a Tool) or extra-game (winning, status, cosmetics). → Anticipation, Tension, Competition, Emotional Immersion. Letting players choose the reward → Freedom of Choice, Planned Character Development. Reward curves: geometric → specialisation, snowball, ✕ Player Balance; arithmetic → predictable; diminishing → diversification and balance. Knowing a reward's long-term value is Strategic Knowledge.
- **Penalties** — something negative for failure or as an effect of others' actions: lost resources, lives, units, abilities, turns (Downtime), role. Rarer than rewards because play is voluntary; must be more predictable than rewards; rarely advance story. → Tension that cannot be declined, Strategic Knowledge ("which short-term penalty buys a long-term reward"). Shared Penalties → Team Play and alliances; penalising the leader → Balancing Effect. Penalising one opponent is worth less the more players there are.
- **Illusionary Rewards** — feel like rewards but don't advance a formal goal: cosmetics, feedback that a combo executed, 100% completion, everything in *The Sims*. → more closures, Player Defined Goals, Perceived Chance to Succeed, social status. Appear by themselves when goals are far apart — players then invent subgoals.
- *(CD only: Player-Decided Distribution of Rewards & Penalties.)*

**Events**
- **Ultra-Powerful Events** — events players cannot affect once begun (day/night, cutscenes, dissolving platforms, the shrinking map). Predictable ones → Stimulated Planning, Anticipation, Hovering Closures. ✕ Freedom of Choice, Perceived Chance to Succeed, and cause Downtime if they leave nothing to do.
- *(CD only: Role Reversal, Shrinking Game World, Disruption of Focused Attention.)*

## 9. Narrative structures, predictability, immersion

**Evaluation**
- **Delayed Effects** — rule-defined effects arrive later (a bet resolving, a charging weapon). Known delay → Predictable Consequences, Stimulated Planning, Timing; unknown → feels random, Tension. A balancing knob: stronger actions take longer. → Hovering Closures, Anticipation.
- **Hovering Closures** — an outcome players can see coming (a race near the line, an auction about to close, the gap waiting for the Tetris bar). → Anticipation, Emotional Immersion; can trigger alliances against whoever is about to finish. ✕ Surprises.
- **Illusion of Influence** — players believe their actions matter, whether or not they do. Requires a Perceived Chance to Succeed. Built by abilities, Creative Control, a responsive Game Master, luck. ✕ Cut Scenes, strong Narrative Structures, Surprises, Ultra-Powerful Events, systems too complex to trace.
- **Perceived Chance to Succeed** — players believe success is possible; *belief* is what matters. Rests on Strategic Knowledge, Player Balance, Right Level of Difficulty, Smooth Learning Curves, Near Miss and Progress Indicators. Imperfect Information can keep it alive where Perfect Information would show the cause is lost. Required for Tension and Emotional Immersion.
- *(CD only: Tiebreakers, Tied Results.)*

**Immersion**
- **Immersion** — deep focus on the interaction; four kinds: **Spatial** (real-time manoeuvring), **Emotional** (characters and story), **Cognitive** (abstract problem solving — *Minesweeper* immerses with almost no graphics), **Sensory-Motoric** (repetitive action–feedback loops). Easily broken by Disruption of Focused Attention, Extra-Game Actions and Information, Save-Load, Downtime, broken Consistent Reality Logic.
- **Anticipation** — predicting future events one is emotionally invested in. Needs Predictable Consequences plus some immersion. Strongest for self-chosen goals (Planned Character Development). Tension is the worry about uncertainty; Anticipation is the pleasure of foresight. ✕ Surprises; Analysis Paralysis (too many futures to anticipate any).
- *(CD only: Sensory-Motoric, Spatial, Emotional, Cognitive Immersion.)*

**Creative control**
- **Freedom of Choice** — choices that seem to differ and to matter. Raised by more actions, choice of goals (Optional, Selectable, Player Defined), choice in how to use actions and resources, influence over results. → Empowerment, Varied Gameplay, Stimulated Planning. Too much → Analysis Paralysis; also the source of Tradeoffs, Risk/Reward, Social Dilemmas. ✕ Predefined Goals, Narrative Structures, Limited Set of Actions, Downtime, Ultra-Powerful Events.
- **Creative Control** — players can be creative inside the game (character creation, building, storytelling). → Ownership, Identification, Player Defined Goals, Social Status, Emotional Immersion.
- **Storytelling** — telling stories within the game, by the system or by players. Frames events in the fiction; by players it is Social Interaction and can become the world's content.
- *(CD only: Player Constructed Worlds, Dedicated Game Facilitators, Self-Facilitated Games, Game Masters, Skills.)*

**Narrative structures**
- **Narrative Structures** — the story unfolded by play. Built from Characters with goals, Ultra-Powerful Events, Irreversible Actions, Hierarchies of Goals. → Hovering Closures, Higher-Level Closures, Tension, Anticipation, Identification. Leaves only a Limited Set of Actions that advance it, so ✕ Freedom of Choice, Illusion of Influence, Player Defined Goals, and — if it relies on surprise — Replayability. Easier in Single-Player.
- **Tension** — caring about an outcome one cannot fully control. Sources: threats (Enemies, Deadly Traps, elimination), Competition and Conflict, Time Limits and The Show Must Go On, restricted powers, commitments whose result is out of your hands (Betting, Stealth), reliance on others (Betrayal, Delayed Reciprocity, Shared Resources). Fades with repetition — offset by Higher-Level Closures. ✕ Save-Load/Reversability, Perfect Information, long Downtime, Replayability. Lost entirely if Perceived Chance to Succeed is lost.
- **Characters** — abstract persons with changeable traits. Pre-made → fit the story and can be balance-tested; player-made → Freedom of Choice, Creative Control, stronger Identification, harder to fit a story. → Emotional Immersion, heavier Penalties.
- **Character Development** — improvement of a character's skills or knowledge. → Varied Gameplay, narrative progress. ✕ Player Balance.
- **Planned Character Development** — players choose and plan it. → Anticipation, Stimulated Planning, Investment, Identification, Team Development. Needs visible, predefined, often mutually exclusive options (→ Tradeoffs). ✕ tight Narrative Structures.
- **Identification** — what in the game the player cares about and experiences play through: an avatar, a character, a nation, another player. Required for Emotional Immersion; strengthened by Creative Control, Ownership, shared history. ✕ God's Finger with nothing to attach to.
- **Higher-Level Closures as Gameplay Progresses** — closures grow in importance over the session (boss after grunts, last pieces in an elimination game, tournament rounds). The main defence against repetition draining Tension. Pair rising difficulty with Empowerment.
- **Surprises** — unexpected events that seize attention. Need Imperfect Information or Limited Foresight. From Exploration, traps, Betrayal, Role Reversal, Unknown Goals, Orthogonal Unit Differentiation. ✕ Replayability, Predictable Consequences, Anticipation, Illusion of Influence and Perceived Chance to Succeed if overused; weakened by Save-Load.
- **Cut Scenes** — storytelling during which the player cannot act. The most controlled narrative tool. → Strategic Knowledge and Goal Indicators for what comes next. ✕ Illusion of Influence; cause Downtime.
- **Easter Eggs** — surprises unrelated to the game proper. → Optional Exploration goals, between-session talk, Replayability. ✕ Consistent Reality Logic.
- *(CD only: Never Ending Stories.)*

## 10. Social interaction

**Competition**
- **Competition** — struggling toward a goal with measurable relative performance. *Direct* (you must act against others — more aggressive, more emotionally engaging) vs *indirect* (you can win without touching them — slower, constructive, partly against yourself). → purpose, Tension, Social Status. If one player is certain to win, the rest lose their reason to continue. ✕ Experimenting (efficiency pressure), Cooperation.
- **Conflict** — goals that cannot all be satisfied. Present at some level in almost every game, even fully cooperative ones (players vs system). → Emotional Immersion, Tension. Needs awareness of the opponent.
- **Player Killing** — removing another player's avatar, with respawn. **If killing is rewarded it will happen whatever the social norms** (early *Ultima Online*). Remedies: remove it, confine it to zones, or penalise killers (outlaw status).
- **Betrayal** — breaking an agreement. Needs commitments that depend on others and a perceived individual gain. → Tension, Emotional Immersion, intense Social Interaction (even the *possibility* does this); must come as a Surprise. ✕ Team Play, Cooperation.
- *(CD only: Individual Rewards, Individual Penalties, Red Queen Dilemmas.)*

**Collaboration**
- **Cooperation** — coordinating actions and sharing resources toward (sub)goals. Easiest via Team Play or Mutual Goals with Shared Rewards — which make groups perform better and talk more. Never total: there is always struggle against something. Mixing it with Competition raises both Social Interaction and Tension.
- *(CD only: Collaborative Actions, Shared Rewards, Shared Penalties, Delayed Reciprocity, Competence Areas.)*

**Group activities**
- **Team Play** — a group coordinates abilities and roles toward a common goal. Members commit when their individual contribution feels significant: give Asymmetric or Privileged Abilities and goals that need them used together. → Collaborative Actions, Constructive Play, Social Status, Competence Areas, Empowerment. Needs Team Balance as well as Player Balance. ✕ even the perceived possibility of Betrayal.
- **Alliances** — players agree on rules of conduct toward each other, optional from the system's view. Form around Mutual Goals or common Enemies; need Interferable Goals or Player Decided Results to matter. Shared Rewards/Penalties stabilise them; Shared Resources and Individual Penalties destabilise. Stable ones breed "us vs them".
- **Roleplaying** — deciding as a character would. Rests on Identification and Social Interaction; stronger with Creative Control over the character. Single-player "RPGs" are mostly Resource Management of a character.
- **Constructive Play** — combining elements into new configurations with emergent properties (*The Incredible Machine*, *SimCity*, Lego). Needs many ways to join two elements and room to keep adding. → Cognitive Immersion, Experimenting, aesthetic pleasure.
- **Player Decided Results** — outcomes settled by players' will, not by mechanics (votes, a Game Master's ruling, children's games). → Empowerment, Social Interaction, a Balancing Effect when nobody decides alone, alliances and Delayed Reciprocity. ✕ Predictable Consequences; pointless with two balanced teams (everyone votes their side).
- *(CD only: Team Development, Social Organizations, Uncommitted / Dynamic / Secret Alliances.)*

**Stimulated social interaction**
- **Social Interaction** — two-way communication, including through game-state changes. *Natural* (talk around a game that doesn't need it — chess) vs *stimulated* (the game cannot be played without it — *Diplomacy*, Pictionary). Give players a reason: wanting something another has (Asymmetric Resource Distribution, Trading), needing to coordinate (Shared Resources/Rewards, Team Play), or deciding together. Offer several channels; make sure communicating doesn't block acting. Often the main reason people play.
- **Trading** — exchanging resources, information or actions. Incentive: each player has a surplus of what another lacks (asymmetric or randomised production — *Catan*). Three phases: offer, bargaining (optional but adds interaction), resolution — which can allow Betrayal, delay, interception or required Delivery. A worse-rate trade with the bank prevents blockades. → Freedom of Choice, Competition among buyers.
- **Bidding** — investing limited resources for an uncertain outcome. Open (symmetric) or closed (asymmetric) bids; rounds or simultaneous; the pot is the prize (Poker) or the prize is outside it (auction, vote). → Risk/Reward, Bluffing, Competition; an alternative to Combat for deciding ownership.
- **Bluffing** — conveying false information for advantage, about state or intentions. Needs Asymmetric Information and a way to pass Indirect Information. Adds social skill even to purely random situations. → Tension. ✕ Symmetric + Direct Information.
- **Negotiation** — conferring to reach agreement; formalised (who may start, who takes part, how it closes) or free. Motivated by wanted resources, asymmetric abilities, shared decisions. → Social Interaction, a route to Game Mastery by persuasion. Turn-structured negotiation causes Downtime.
- **Social Dilemmas** — individual reward, shared penalty: players compete although cooperation would serve all. *Prisoners' Dilemma*: the first to defect gains most; works best with Delayed Effects. *Tragedy of the Commons*: a shared renewable resource with a capped renewal rate and unrestricted individual use. → constant weighing of others' trustworthiness, Emotional Immersion; under an outside threat groups harden into Social Organizations.
- *(CD only: Social Statuses.)*

## 11. Goals
(All goals are defined together with a Reward and a Penalty.)

**Ownership and overcoming opposition**
- **Gain Ownership** — acquire control of an element or area. Decide how it is gained (Stealth, Overcome, Capture, Contact, Construction, Bidding, Trading), whether it can change hands (→ Excluding Goals, lasting Conflict) and whether it can be shared (→ alliances, Negotiation). → sense of progress, basis for Collection and Resource Management.
- **Overcome** — defeat an opposing force in a test or series of tests (Combat, Timing, dexterity, memory, negotiation, puzzle, luck). → Conflict, Tension, focused Game Mastery. Repeat as a Tournament to dilute luck; escalate for Higher-Level Closures; vary opponents (Orthogonal Unit Differentiation) for Replayability.
- **Stealth** — move and act without being detected: Conceal + Evade + a second goal (Rescue, Traverse, Delivery, Gain Ownership). Rhythm of short sneaks, bursts of action and tense waiting (No-Ops). → Tension, Stimulated Planning from knowledge of guards and Alarms. ✕ Herd (escorts multiply failure).
- **Eliminate** — remove an element from play, permanently or temporarily (respawn with a Penalty). Usually via Combat, also traps, contact, or folding. Progressive elimination simplifies the endgame and raises the value of what remains (→ Higher-Level Closures). ✕ Construction.
- **Rescue** — free something guarded: Overcome the guards, Stealth past them, or a choice of both; often needs escorting to a Safe Haven (which invites recapture). A Preventing Goal of Guard, a natural story driver.
- **Capture** — eliminate or take over an actively resisting element by direct action of your own pieces (Go's enclosure, conversion). Real-time → Timing and dexterity; turn-based → Puzzle Solving via Contact, Alignment, Enclosure, Configuration, Connection.
- **Evade** — avoid being caught or hit. A Continuous, Preventing Goal with penalties rather than rewards; usually ended only by defeating the pursuer. Evade + Overcome together give offence/defence tactics; switching between them → Role Reversal (*Pac-Man*'s power pill).
- **Conceal** — keep information from others: a location, an attribute, a rule (*Stratego* ranks, Hide & Seek). Creates Risk/Reward between acting optimally and revealing yourself. → Replayability, Creative Control when the player authors what is hidden.
- **Race** — be first to reach a state — a place, a score, a competence. Always rests on an underlying goal. **Needs visible relative position** (Progress Indicators) or there is no race; needs a Balancing Effect for trailers or Tension dies once the order is fixed. Works asynchronously (Ghosts, golf strokes).

**Arrangement**
- **Collection** — complete several goals that form a unit (all pellets, ten events, a set). The simplest Hierarchy of Goals; structures progress and shows what remains. Free order (Selectable Set) → Freedom of Choice; fixed order → Higher-Level Closures.
- *(CD only: Alignment, Enclosure, Configuration, Connection, Delivery, Herd, Contact.)*

**Persistence**
- **Guard** — keep others from an area or element: passively (traps, alarms, blocking) or actively. A Continuous, Preventing Goal; never "done". → Stimulated Planning in placement; a sense of Ownership. Guarding at the expense of other goals is a Tradeoff.
- **Survive** — avoid being eliminated; with a single Avatar or a quota of Units. The top-level goal of endless arcade games. ~ Lives; level of threat tunes Tension.
- **Traverse** — move from one place to another. One path or many (→ planning around Strategic Locations, choice of Evade vs Overcome); intermediate Goal Points and Safe Havens relieve Tension; a movement resource adds Risk/Reward. → a clear goal with visible local progress; changes the environment and so the mode of play.
- *(CD only: King of the Hill, Last Man Standing.)*

**Information and knowledge**
- **Gain Information** — act to learn something: where, what value, what abilities, what goals. Needs Imperfect or uncertain information and at least a rough idea of what is sought. Usually a Supporting Goal (find the Achilles' Heel, the Strategic Location, the Clue). → Stimulated Planning, Memorizing.
- **Gain Competence** — gain the ability to perform an action (the character's, not the player's skill). → Empowerment, Smooth Learning Curves (fewer actions to consider early), Varied Gameplay later, story gating. Symmetric → Race or Red Queen Dilemma. Regaining a lost ability is the emotionally stronger form.
- **Exploration** — learn the layout or find things in an unknown world: Traverse + Gain Information, with non-linear movement. Supported by Outstanding Features, Traces, Clues, Secret Resources; Fog of War; generated or tile-laid maps for Replayability. → Limited Foresight, Surprises, Emotional Immersion from discovery. ✕ Replayability when the map is fixed.
- *(CD only: Reconnaissance.)*

## 12. Goal structures

**Goal characteristics**
- **Predefined Goals** — goals fixed by the designer and enforced by the system; the strongest way to direct intentions and shared understanding. → Strategic Knowledge, Game Mastery through repetition. Over-specifying low-level goals narrows play (a point-per-capture chess would kill crowded mating attacks) — predefine the top, let players choose below. ✕ Freedom of Choice, Ephemeral and (after the first play) Unknown Goals.
- **Dynamic Goal Characteristics** — a goal's information or requirements change during play: subgoals revealed step by step, relative targets ("two clear points"), the win card in *Fluxx*, tag's switching roles. → narrative reveals, guaranteed Perceivable Margins.
- **Optional Goals** — need not be reached (side quests, secrets, heart pieces). → Freedom of Choice, Replayability, a completion Meta Game; usually also Supporting Goals; can act as Red Herrings.
- **Interferable Goals** — others can directly affect your progress (ousting in backgammon). Lets players *choose* whether to be in conflict; → richer tactics, alliances. Needs enough visibility of others' positions. ✕ heavy Imperfect/uncertain information.
- **Player Defined Goals** — goals players set themselves, with or without system support (any *Sim* game; "beat my high score"; a pact in *Diplomacy*). → Creative Control over *why* one plays, Emotional Immersion, own sources of Anticipation and Tension. Encouraged by Illusionary Rewards, Collecting, Construction, character creation. Endless arcade games have only these at the top. Making some slightly more attractive steers play without force. ✕ strong Narrative Structures.
- *(CD only: Ephemeral Goals, Continuous Goals, Unknown Goals.)*

**Relations between goals**
- **Preventing Goals** — the aim is to stop another goal. Derivable for any goal: Construction↔Eliminate, Eliminate↔Survive, Capture↔Evade, Gain Ownership↔Guard, Guard↔Rescue, Gain Information↔Conceal, Traverse↔Herd. Always Continuous and asymmetric; forces offence/defence Tradeoffs; players invent them even when unrewarded.
- **Hierarchy of Goals** — goals and subgoals nested, as a line, tree or network; present in nearly every game. Makes each closure worth more by tying it to a larger one; → Higher-Level Closures automatically, natural save points, pacing of Tension. Requiring everything lengthens play and narrows choice; optional branches restore it. ✕ Quick Games.
- **Tournaments** — a series of game instances feeding one result. Two purposes: admit more players than one instance holds (with elimination → rising stakes), or **wash out luck** by repetition (→ Perceivable Margins of real mastery). Scoring rules shape play (three points for a win penalises safe draws). → Replayability, between-session Tension, Spectators, lasting Social Organizations. Swap roles and replay to balance asymmetric games.
- **Incompatible Goals** — cannot both hold at once; between players → Conflict and shared excitement near completion; within one player → Tradeoffs, Risk/Reward, less Attention Swapping.
- **Selectable Sets of Goals** — the player picks which goals to pursue (tech trees, several ways to score, *Mario 64* stars in any order). → Freedom of Choice, Varied Gameplay, Replayability, self-chosen Right Level of Difficulty, a Balancing Effect.
- **Supporting Goals** — completing them helps other goals (information, tools, resources, position). Usually optional → Risk/Reward of time spent. **Spreading supporting goals across different skills** (dexterity, puzzle, memory) lets different players progress their own way and widens the audience.
- *(CD only: Polyathlons, Excluding Goals.)*

**Goals and players**
- **Symmetric Goals** — all players have the same goal in general form. → the classic route to Player Balance (with symmetric resources and information). Needs a large state space to stay interesting; players' subgoals diverge anyway.
- **Asymmetric Goals** — structurally different goals needing different tactics (tag, hidden agenda cards, marines vs aliens). → Varied Gameplay, Replayability, bluffing about aims. Balance by Paper-Rock-Scissors, Role Reversal, or matching Asymmetric Abilities. ✕ Player Balance.
- **Committed Goals** — goals with a Penalty for not completing: the win condition; explicit contracts (*Ticket to Ride* routes, Bridge bids); informal pacts — structurally weakest, socially often strongest. → Risk/Reward at the moment of commitment; when hidden from others → Gain Information goals.
- *(CD only: Mutual Goals.)*

## 13. Game sessions

**Game and play sessions**
- **Real-Time Games** — game time runs with real time. Demand constant attention; → Limited Planning Ability, Spatial and Sensory-Motoric Immersion, The Show Must Go On. Actions and communication channels must fit the pace (typing chat in a fast shooter doesn't). ✕ Turn Taking, Downtime.
- **Asynchronous Games** — players' sessions need not overlap (MMOs, play-by-mail, Ghosts). → freedom over when to play; waiting isn't felt as Downtime. Need a persistent, facilitated state. Information harmless to show spectators live becomes sensitive.
- **Synchronous Games** — sessions must overlap. Natural Social Interaction; with turns, Downtime — cut it by short turns, by making the active player's turn interesting to watch, or by letting waiting players act.
- **Single-Player Games** — one player against the system; it often helps to analyse the system as an opponent (*Pac-Man* as tag with role reversals, *Tetris* as a filler vs a clearer). Easy pausing, saving, level-by-level difficulty control. Social life comes from scores, Ghosts and shared secrets outside the game.
- **Multiplayer Games** — more than one player. → Social Interaction, Team Play, skills that exist nowhere else (Negotiation); Limited Planning Ability because others' plans are opaque. Harder to pitch difficulty and learning curves; raises Player Balance, elimination and tiebreak questions. ✕ Save-Load.
- **Turn-Based Games** — players alternate; game time is detached from real time. Shifts Combat and Capture from dexterity to puzzle-like thinking. → Downtime — avoid with simultaneous planning and resolution; add time limits and it becomes tick-based.
- **Closure Points** — moments where most of the state becomes irrelevant and is discarded (end of a level, of a tournament game). Natural save points and story beats; usually followed by brief Downtime to feel the result. Games with few predefined goals (chess) have few.
- *(CD only: Tick-Based Games, Persistent Game Worlds, Quick Games, Handles, Game Pauses, Reversability.)*

**Player activity**
- **Player Elimination** — a player's session ends without consent. → strong Tension (everything invested is lost); the engine of survive-as-long-as-you-can arcade play. In multiplayer forces Downtime on the eliminated — worst when early; soften with Lives or a spectator role.
- **Analysis Paralysis** — players stall because consequences are predictable and the option tree explodes (chess; *Diplomacy*'s "what do they think I think"). A sign the complexity is wrong for these players. Fed by Freedom of Choice + Predictable Consequences, Perfect and Symmetric Information, Irreversible Actions, action-point budgets, open discard piles. **Cures**: Randomness, Limited Foresight, Time Limits, cheap Experimenting.
- **The Show Must Go On** — the state changes without player action (falling blocks, a moving ball). Makes time a resource; → Hovering Closures, Tension, Anticipation, Limited Planning Ability, Attention Swapping. ✕ Turn Taking, pausing.
- **Agents** — system-controlled stand-ins for players (bots). Let multiplayer designs be played alone, fill teams, train newcomers, give Handicaps by tuning skill.
- *(CD only: Team Elimination, Early Elimination, Time Limits.)*

## 14. Game mastery and balancing

**Mastery**
- **Game Mastery** — skilled and unskilled play are clearly distinguishable. Three skill areas: bodily (dexterity, rhythm, real-time timing), mental (memory, puzzles, experimenting, resource management), social (negotiation, storytelling, bluff, betting); plus Strategic Knowledge of when to act. Needs something to train, the Right Level of Difficulty and Smooth Learning Curves. → Empowerment, Replayability, Social Status. Shown by Overcome goals and Perceivable Margins; **hidden by Randomness and Balancing Effects**. Deep Cognitive or Spatial Immersion is often its visible sign.
- **Empowerment** — players feel they can affect events and outcome. From the start (house rules, Game Masters, Creative Control, voting) or growing (New/Improved/Privileged Abilities, control of Producers). → Emotional Immersion, Freedom of Choice. ✕ Player Balance when unequal — offset by time limits, Role Reversal, ganging up.
- **Timing** — an action's effect depends on when it is done. Turn-based: best use of Privileged Abilities, Delayed Effects, geometric investments. Real-time: Combos, Aim & Shoot, moving hazards.
- **Rhythm-Based Actions** — timing repeatedly in tempo. → Sensory-Motoric Immersion. ~ tempo and complexity of the action set.
- **Dexterity-Based Actions** — success depends on physical execution. Need real-time and **responses under ~100 ms** to feel like one's own action. Third-person views can make them easier (you see body and target). ✕ Surprises, Disruption of Focused Attention.
- **Memorizing** — remembering facts about the game or its state pays off (played cards, trap locations, *Simon*). Supported by information that is shown and then hidden. → Cognitive Immersion. ✕ Replayability when what is memorised solves the game outright.
- **Puzzle Solving** — goals solved by deduction or induction: finding the right combination or order, not executing it. Solvable by reasoning, or — easier — by manipulation (which can degrade into trying every combination, especially with Save-Load). Complete puzzles vs ones that first need clues found. Time limits add Tension. → Stimulated Planning, Cognitive Immersion. ✕ Replayability unless the puzzle changes or has comparable alternative solutions; ✕ Limited Planning Ability.
- **Luck** — the *feeling* that random results favour you. Easy to allow (dice the player rolls, hidden hands, Near Miss Indicators), impossible to guarantee without cheating. → Illusion of Influence, Tension, a deceptively Smooth Learning Curve — newcomers feel competent. ✕ Game Mastery, Strategic Knowledge, Tournaments (which average it out).
- *(CD only: Perceivable Margins, Achilles' Heels.)*

**Planning**
- **Tradeoffs** — options with different kinds of advantage, or advantage tied to disadvantage, so none is obviously best. Arise from Freedom of Choice under limits: time, action points, resources, incompatible goals, areas with different properties, what to watch. → Stimulated Planning, Cognitive Immersion, Strategic Knowledge, Tension proportional to scarcity; lets players pick their own difficulty. Can tip into Analysis Paralysis.
- **Randomness** — effects cannot be exactly predicted, though the distribution usually can. Used to simulate chaotic reality or to generate Asymmetric Resource Distribution and Imperfect Information. **Dice have no memory; cards do** (a deck is a non-renewable distribution that rewards Memorizing and can be altered). → Tension, Luck, Limited Foresight, a Perceived Chance to Succeed independent of skill, a weak impartial Balancing Effect, Strategic Knowledge of odds. ✕ Perceivable Margins and visible Game Mastery; reduces Analysis Paralysis. Its Player Balance is unstable: equal chances feel unequal once results land.
- **Risk/Reward** — the chance of a Reward is tied to the risk of a Penalty. Risk comes from Randomness, from possibly choosing wrong (Imperfect Information), or from other players (interruption, Betrayal). → Tradeoffs automatically, Tension, Stimulated Planning; judging it well under emotion is Game Mastery. Committed Goals and geometric returns sharpen it; arithmetic returns and Reversability dull it.
- **Predictable Consequences** — players can foresee how actions change the state — as a set of possible results, not necessarily exactly. Requirement for Investments, Anticipation, Hovering Closures, Stimulated Planning. Lost through hidden information, long Producer-Consumer chains, few Closure Points, player-decided outcomes. Penalties especially must be predictable or players quit. With simple predictable actions but unforeseeable combinations → Experimenting and Surprises.
- **Limited Planning Ability** — players cannot plan far: too little information, unpredictable effects, or no time (Time Limits, real time, The Show Must Go On, other players). → shifts play from planning to doing, quicker turns, less Analysis Paralysis and Downtime, Surprises. ✕ Cognitive Immersion, Puzzle Solving, Freedom of Choice, Illusion of Influence.
- **Strategic Knowledge** — knowledge valid across all sessions: locations, values of goals and tradeoffs, combos, weaknesses, odds. → Game Mastery, Empowerment, Replayability, pre-game planning, talk between sessions. ✕ Luck.
- **Stimulated Planning** — the game encourages planning. Needs Freedom of Choice + Predictable Consequences + a reason + time and information to do it (overviews, open scores, turns, safe moments). Prompted by Resource Management, Puzzle Solving, Stealth, Extended and Irreversible Actions, Delayed Effects, Collaborative Actions, varied enemies. → Cognitive Immersion, Empowerment; at the wrong complexity → Analysis Paralysis.
- *(CD only: Limited Foresight, Combos.)*

**Balancing**
- **Balancing Effects** — rules that shrink differences between competitors so everyone keeps a Perceived Chance to Succeed until the intended end. *Pre-emptive*: Handicaps, interruptible or delayed strong actions, Diminishing Returns, tradeoffs, self-chosen goals. *Corrective*: boosts to trailers as rewards, drags on leaders as penalties, turn order favouring the weak, forced sharing, spawn placement; with three or more sides, **ganging up on a visible leader**. Hide the mechanism (identical-looking pick-ups) or players lose Illusion of Influence and stop wanting to lead. → sustained Tension. ✕ Game Mastery, Perceivable Margins.
- **Symmetry** — players are symmetrical in goals, resources and actions. → balanced *start*, Consistent Reality Logic, a clear stage for Game Mastery — but no guarantee of balance during play; early skill or luck shows more. Team-level symmetry can coexist with unit-level differences.
- **Team Balance** — teams have equal chances. Usually set only at the start (alternate picks, auto-assignment by stats, swapping ends). Allows individual differences if mirrored across teams. → Team Play. Individuals may feel less Empowerment.
- **Right Level of Difficulty** — difficulty as experienced matches the design's intent; too easy bores, too hard makes players quit. Easier: information (Clues, Traces), Achilles' Heels, Supporting Goals, choice among goals. Harder: opposition, Time Limits, distractions, attention splitting, reduced abilities, more obstacles, tempo. Control exposure with Levels (single-player) or Handicaps and Balancing Effects (multiplayer); a Game Master can tune live. → Tension *and* Empowerment, Smooth Learning Curves, eventual Game Mastery. ✕ Reconfigurable worlds and Ephemeral Goals (can't be pre-tuned).
- **Right Level of Complexity** — the number of elements and relations to track matches the intended play style: higher for Cognitive Immersion (risking Analysis Paralysis), lower for flow and short turns. Tune by element count, Converters and Producer-Consumer chains, Attention Swapping, Indirect Control; Combos add depth without harder basic actions. A good level gives short-term Predictable Consequences with long-term Limited Foresight → Experimenting, Constructive Play. Rising with skill → Smooth Learning Curves.
- **Handicaps** — make play easier for some so all have a chance: a head start, extra resources or health, score bonus, weaker bots, take-backs for novices (golf, Go stones). → Player and Team Balance, an individual Right Level of Difficulty in multiplayer; lowered over time, a learning curve; the handicap number itself becomes a status score. ✕ Symmetry.
- **Paper-Rock-Scissors** — three or more options in a cycle of advantage, so there is no best choice, only a best guess about the opponent. Immediate (repeat it so players can read each other) or long-term through Investments in asymmetric units or builds (then give scouting or Public Information). → Tension, a form of Randomness, balance among asymmetric options, mastery through reading opponents. ✕ Predictable Consequences.
- *(CD only: Player Balance.)*

## 15. Meta games, replayability, learning curves

- **Meta Games** — games built on the outcomes of other games: tournaments, betting, leaderboards, completion counts, team management. Two reasons to add one: to create Perceivable Margins and dilute Luck, or to turn Single-Player into something shared. Changes Risk/Reward in the underlying game; lets Spectators be players. Players create them unasked.
- *(CD only: Games within Games, Extra-Game Consequences, Trans-Game Information, Extra-Game Actions, Spectators.)*
- **Replayability** — the game offers new challenges or experiences when played again. Three routes: **challenges differ** each time (huge state space, reconfigurable or generated worlds, chosen roles with Asymmetric Goals/Abilities); **challenges can be met in different ways** (Selectable Sets of Goals, Optional Goals with a visible count); **results can be compared** (Score, High Score Lists, Tournaments, Near Miss Indicators). Skill-based games get it automatically through the pursuit of Game Mastery. ✕ anything resting on the player's ignorance — Surprises, Narrative Structures, fixed Puzzle Solving, Unknown Goals, Exploration of a fixed map, repeated Tension. Save-Load gives replay *within* a game, not of the game.
- **Varied Gameplay** — qualitatively different activity within or between sessions. Within: different goals (Selectable, Incompatible, Supporting), different actions (action budgets, converters, Skills, tools, differentiated Units), new abilities over time, Levels, shifting alliances, even Ability Losses. Between: reconfigurable worlds, choice of faction or character. → Replayability, Competence Areas. Raises the bar for full Game Mastery. ✕ Sensory-Motoric Immersion (which needs repetition), Quick Games, Camping.
- **Smooth Learning Curves** — players can progress from novice to master without getting stuck; learning feels like play. Keep the Right Level of Difficulty at every skill level by: giving information (Clues, Helpers, Consistent Reality Logic); ordering or adapting challenges (Levels, gated areas, New Abilities arriving gradually, Balancing Effects); letting players adjust (difficulty settings, Handicaps, matched opponents, easy-but-weak vs hard-but-strong Combos, Save-Load experimenting). Luck helps too — it lets novices attempt things before their real odds are good. → Game Mastery, lasting Immersion.
- *(CD only: Orthogonal Unit Differentiation.)*

---

## What this catalogue does not contain
A further 114 patterns are only named in the printed book ("additional patterns… on the companion CD-ROM") and their descriptions were not in the PDF. They are listed above in each section so the names can be recognised; where they appear inside other patterns' descriptions their meaning is usually clear from context (e.g. Red Queen Dilemma — having to improve just to keep your relative position; Orthogonal Unit Differentiation — units that differ in kind, not in strength; Early Elimination — being knocked out long before the game ends; Near Miss Indicators — feedback showing how close a failure was; Time Limits; Fog of War; Shrinking Game World; Role Reversal; King of the Hill; Last Man Standing; Perceivable Margins — a visibly decisive gap between winner and loser). Treat anything beyond that as general knowledge, not as the book's text.
