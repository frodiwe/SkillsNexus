# Genre notes

What each audience comes for, what they take for granted, how ideas in the genre usually die, and where there is room to differ. Motivations refer to the Quantic Foundry model in `foundations.md`. Market remarks refer to Steam and are explained in `market.md`.

These are heuristics distilled from design writing and well-known examples — a starting point for judgment, not rules. Every genre has hits that broke its conventions on purpose. When an idea breaks a convention, the question is whether it does so deliberately and what it gives the player in return. For a genre not listed, reason from the nearest ones and from what its top games have in common.

## Contents
- Roguelike / roguelite
- Roguelike deckbuilder
- Survivors-like (bullet heaven)
- Horror (single-player)
- Co-op chaos / "friendslop"
- Open-world survival craft
- Farming / life sim / cozy
- City builder / colony sim / management / automation
- Strategy: 4X, grand strategy, tactics
- Job and vehicle simulators
- Idle / incremental
- Narrative: adventure, visual novel, walking sim
- Puzzle
- Platformer / metroidvania
- Action: character action, soulslike
- Shooter
- RPG
- Competitive multiplayer
- Mobile casual / hybrid-casual
- Mash-ups

---

## Roguelike / roguelite
**Comes for**: Challenge, Strategy, Discovery; later Completion. The promise is "every run is a different story, and I get better".
**Table stakes**: runs that differ in *decisions*, not just layout; builds that emerge from combining pieces; deaths the player can learn from; a run short enough to say "one more" (commonly 20–45 minutes); fast restart.
**How ideas die**: too few items/synergies so runs converge on one build; randomness that decides the run regardless of skill; meta-progression that replaces skill with grind, so early runs feel deliberately unwinnable; procedural levels that are different but not *meaningfully* different.
**Design fork**: meta-progression as **options** (Slay the Spire unlocks variety, not power, to keep each run honest) versus as a **power ramp plus story** (Hades turns each failure into narrative content and wants everyone to win eventually). Both work; decide which and why.
**Room to differ**: a core verb not yet roguelike-ified; a strong theme; a readable, GIF-able synergy system.
**Market**: strong, hungry audience; the roguelite structure is a common, effective way to get replayability out of a small content budget.

## Roguelike deckbuilder
**Comes for**: Strategy first, then Discovery and Completion.
**Table stakes**: visible enemy intent or equivalent information to plan around; card/relic synergies that create distinct archetypes; meaningful deck *thinning* and draft choices; several characters or starting decks; high clarity of UI.
**How ideas die**: being Slay the Spire with different art; one dominant archetype; too much randomness in the draw with no mitigation tools; slow animations in a game played hundreds of times.
**Room to differ**: replace cards with another combinable object (dice, tiles, slot symbols, words); change the battlefield (positioning, lanes, time); a non-combat conflict.
**Market**: among the better success rates on Steam, but the bar is now high and players compare directly to the best.

## Survivors-like (bullet heaven)
**Comes for**: Power, Destruction, Completion — the escalation from weak to screen-filling absurdity. Low Challenge barrier.
**Table stakes**: a power curve that visibly explodes inside 15–30 minutes; upgrade choices with synergies/evolutions; dense, satisfying feedback; lots to unlock; low price.
**How ideas die**: a flat power curve; choices that don't matter; nothing to unlock after three runs; adding execution difficulty that the audience didn't come for.
**Room to differ**: a twist on the one input (movement) or on what is being accumulated; theme.
**Market**: crowded since 2022 and price-anchored low; fast to build, which is both the appeal and the reason for the crowd.

## Horror (single-player)
**Comes for**: Excitement and Fantasy/Story — dread, anticipation, the thrill of being vulnerable. Often watched as much as played.
**Table stakes**: atmosphere and sound design above all; vulnerability (limited or no ability to fight back — Amnesia's first principle was no weapons); uncertainty about when and where the threat is; tension **and release** (many indie horror games are all build-up); a premise that reads in one sentence.
**How ideas die**: tools so strong the player stops being afraid; a monster shown too early or too often; repetition that makes the threat predictable — a death that repeats turns fear into irritation; jump scares only; horror in the lore but not in the mechanics.
**Process note**: Thomas Grip (Frictional) argues the usual "prototype the fun mechanic first" approach misleads here; horror is judged as a whole experience, played as a new player would.
**Room to differ**: a fresh premise or setting, a distinctive visual style (lo-fi/PS1 looks are accepted, which lowers art cost), one mechanic that *is* the fear (being watched, sound, limited sight).
**Market**: most hits in absolute numbers on Steam for several years and makeable solo, but very many releases; streamer appeal matters a great deal; short length is acceptable at a low price.

## Co-op chaos / "friendslop"
**Comes for**: Community and Excitement — laughing with friends. Proximity voice chat and physics comedy are the content.
**Table stakes**: 2–4+ player online co-op that is trivially easy to start; a low skill floor; systems that generate funny failure; clips that make sense without context; a low price (usually under $20) so a whole friend group buys in.
**How ideas die**: no fun solo *and* no fun with randoms; a loop that stops producing new stories after a few sessions; requiring competence before the fun begins; netcode problems.
**Room to differ**: a new shared task with comic stakes; a new way for players to accidentally hurt each other.
**Market**: an audience that moves to a new title every few months, so a crowded field doesn't mean saturation; Zukowski calls it one of Steam's "little leagues" — a reasonable place to learn. Online multiplayer is still a real engineering cost.

## Open-world survival craft
**Comes for**: Discovery, Design, Completion, Power; often Community (co-op).
**Table stakes**: a satisfying gather → craft → build → venture further loop; a world worth exploring; base building with expression; tiers of progression that open new areas; co-op expected; dozens of hours.
**How ideas die**: chores without purpose (hunger meters as busywork); a world that is big but empty; scope — this is one of the most expensive genres for a small team.
**Room to differ**: a setting that changes the rules of survival (scale, underwater, a moving base); removing the genre's tedium.
**Market**: the highest hit rate in Zukowski's data, largely because few teams can finish one. Not a first project.

## Farming / life sim / cozy
**Comes for**: Completion, Design, Fantasy, Story (relationships); the *Submission* aesthetic — comfort and routine.
**Table stakes** (Project Horseshoe's coziness report frames it as safety, abundance and softness): no impending loss or threat; play at one's own pace; few or no fail states; gentle, generous feedback; a daily rhythm; characters to care about; decoration and self-expression; a charming, cohesive look.
**How ideas die**: timers and pressure smuggled in; punishment for playing "wrong"; a loop that is only chores with nothing to look forward to; thin content — the audience plays for many hours; art that isn't appealing enough for a genre sold largely on screenshots.
**Room to differ**: a new activity as the centre (not another farm); a small, bounded scope done beautifully; a fresh setting.
**Market**: strong hit rate and a rapidly growing "cozy" tag, which also means much more competition than a few years ago.

## City builder / colony sim / management / automation
**Comes for**: Strategy, Design, Completion, Discovery — building a system and watching it run.
**Table stakes**: interlocking systems where solving one problem creates the next; readable information and good UI; a satisfying "watch it work" state; scaling challenges; sandbox longevity. Colony sims add emergent stories from simulated characters; automation adds optimisation and elegant-solution pride.
**How ideas die**: a solved build order (no reason to do anything differently next time); complexity without depth; a boring mid-game once the engine runs; unreadable simulation — if the player can't see why something happened, the system doesn't exist for them.
**Room to differ**: an unusual constraint or setting (vertical, tiny, on a creature, minimalist like Islanders); a strong theme; a smaller, faster format.
**Market**: the core of what Steam's audience buys ("crafty-buildy-strategy-simulation"); under-served by the press, well served by players. Art requirements are comparatively forgiving; UI requirements are not.

## Strategy: 4X, grand strategy, tactics
**Comes for**: Strategy above all; Completion and Power; Fantasy in historical/sci-fi settings.
**Table stakes**: decisions with long consequences; multiple viable strategies; competent AI or scenario design; clarity of information; high replayability. Tactics (XCOM-likes) add attachment to units, positioning, and risk management with visible odds.
**How ideas die**: a dominant strategy; late-game tedium (too many trivial decisions once the outcome is clear); opaque rules; AI that can't play the game. Real-time strategy as a genre is a small market now.
**Room to differ**: a shorter session format; a novel resource or victory logic; asymmetric factions.
**Market**: loyal PC audience with money and patience; high expectations of depth.

## Job and vehicle simulators
**Comes for**: Fantasy of a specific job or machine, Completion, the *Submission* aesthetic — satisfying, low-stress procedure. (Power washing, trucking, house flipping, shop keeping.)
**Table stakes**: a tactile core task that is satisfying in itself; visible before/after progress; a progression of tools and jobs; a relatable, instantly understood premise.
**How ideas die**: the task is fiddly rather than satisfying; no progression beyond more of the same; a job nobody is curious about.
**Room to differ**: the choice of job *is* the hook — a recognisable, slightly unexpected one sells the game in its title.
**Market**: consistently strong on Steam; the premise does most of the marketing.

## Idle / incremental
**Comes for**: Power and Completion — numbers going up, unlocks, optimisation.
**Table stakes**: a steady stream of new mechanics, not just bigger numbers; prestige/reset layers that change how you play; a pace that respects short sessions; a clear end for premium versions.
**How ideas die**: one layer and then waiting; no decisions.
**Market**: surprisingly good hit rate on Steam recently, quick to build; another "little league". Short premium incrementals with an ending are an established format.

## Narrative: adventure, visual novel, walking sim
**Comes for**: Story and Fantasy; sometimes Discovery.
**Table stakes**: writing and characters good enough to carry it — this is the whole product; a premise that hooks in one line; player agency that feels real even if limited; strong art direction.
**How ideas die**: the story is the only hook and can't be shown without spoiling it; choices that visibly don't matter; mechanics bolted on as padding; every hour of play costs an hour of authored content.
**Room to differ**: a mechanic that *is* the storytelling (deduction, a time loop, an interface as fiction — Her Story, Outer Wilds, Papers Please).
**Market**: "narrative" appears often among hits but usually combined with another draw; classic point-and-click has one of the lowest hit rates; visual novels have small, loyal audiences.

## Puzzle
**Comes for**: Challenge (mental) and Discovery — the "aha".
**Table stakes**: one rich central mechanic explored thoroughly; a difficulty curve that teaches without text; puzzles with elegant, non-arbitrary solutions; no filler.
**How ideas die**: mechanics added instead of deepened; puzzles solved by trial and error; getting stuck with no way forward; no replay value, so perceived value per dollar is low.
**Room to differ**: wrap the puzzle in another structure (a mystery, an exploration game, a roguelike); an unusually strong visual or thematic hook.
**Market**: the hardest mainstream genre on Steam by hit rate — heavily overproduced, hard to price above about $15, weak for streaming. Does better on mobile and Switch. Go in with a small scope and an exceptional hook.

## Platformer / metroidvania
**Comes for**: Challenge and Sensation (the feel of movement); metroidvanias add Discovery and Completion.
**Table stakes**: movement that feels excellent within seconds — this must be prototyped first; level design that teaches and escalates; for metroidvanias, a map worth exploring, abilities that re-open old areas, and high-quality art and atmosphere.
**How ideas die**: adequate movement in a genre where the competition is superb; a gimmick that sustains ten levels, not a game; for metroidvanias, scope — a lot of bespoke content and art.
**Market**: 2D platformers have one of the worst hit rates on Steam (very overproduced). Metroidvanias have a devoted audience but a high art and content bar. A platformer needs an unusually strong hook to justify itself.

## Action: character action, soulslike
**Comes for**: Challenge, Excitement, Power; soulslikes add Discovery.
**Table stakes**: precise, readable, responsive combat; enemy attacks the player can learn; fair difficulty (failure is the player's fault); bosses as skill exams; in soulslikes, world design and atmosphere.
**How ideas die**: combat that is merely fine; animation and feel that can't match the genre's leaders; content volume. Fans are unforgiving about controls.
**Market**: players compare directly against big-budget titles; one of the riskiest choices for a small team unless the format is drastically reduced (2D, boss rush, arena).

## Shooter
**Comes for**: Destruction, Excitement, Competition or Community.
**Table stakes**: gunfeel (feedback, sound, recoil, hit reactions); enemy behaviour that creates varied fights; movement that is fun on its own.
**How ideas die**: competing on fidelity; multiplayer that needs a population it won't have.
**Room to differ**: retro "boomer shooter" format (established niche with lower art cost), roguelite structure, co-op PvE, a single strong movement or weapon gimmick.

## RPG
**Comes for**: Fantasy, Story, Power, Completion; Strategy in tactical ones.
**Table stakes**: character growth with real choices; a world and characters worth caring about; many hours; consistent rules.
**How ideas die**: scope, almost always. Content-heavy by nature; players compare against enormous games.
**Room to differ**: shrink it radically — a short RPG with one strong idea, or RPG progression grafted onto a systemic genre; a distinctive voice or tone.

## Competitive multiplayer
**Comes for**: Competition, Challenge, Community.
**Table stakes**: matchmaking with enough players at all hours; balance; netcode; anti-cheat; continual updates.
**How ideas die**: empty lobbies in week two. Players of this kind of game stay with one title for years, so displacing an incumbent is very hard.
**Advice**: for a small team, prefer co-op, asynchronous play, or a game that is good against bots/solo with multiplayer as a bonus.

## Mobile casual / hybrid-casual
A different business: free-to-play, driven by user-acquisition cost against lifetime value, retention curves (day 1 / day 7 / day 30) and ad or in-app monetisation. Sessions are short, onboarding must be wordless and instant, and the core must be understandable from a few seconds of ad footage. Steam genre data does not apply. If the user is targeting mobile F2P, say that this skill's market data is PC-centric and look up current mobile benchmarks.

## Mash-ups
Combining genres is the most common source of hooks and the most common source of confused audiences.
- The buyer is the person who likes **both** halves; whoever dislikes one half is lost. Estimate the overlap.
- Works best when one genre is clearly the **anchor** (the structure the player lives in) and the other supplies **one mechanic** as the hook.
- Check motivation compatibility: Strategy + Completion + Power sit together; mixing slow planning with twitch execution serves two different players.
- Watch for doubled scope: two genres can mean two sets of table stakes.
