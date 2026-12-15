# OVERLOAD

**A psychic-anime free-for-all battlegrounds game on Roblox.** Public beta: **December 24, 2026**.

Everyone on the server fights in one shared, snowed-in anime town. You get knocked out, you respawn in seconds, and every KO earns Keys. Keys roll new espers (psychic movesets), Strays (spirit companions) and weapons. Rolls give you a different way to fight, never more raw power: every esper has the same base stats, the same idea as The Strongest Battlegrounds.

> 📹 Demo: `OVERLOAD_demo.mp4` (new battlegrounds footage coming with the beta)

---

## The game

- **Free-for-all battlegrounds.** One persistent town with up to 12 players, instant respawn, a kill feed, KO streaks and kill credit. 1v1 duels still exist as a side mode: challenge anyone in the lobby.
- **Psychic combat.**
  - An M1 chain, block and perfect block, dashes, an evasive and 4 skills per esper.
  - The esper powers are Kinetic, Pyro and Gravity.
  - The town is your weapon: lift and throw cars, crates and debris.
  - Vending machines and buses work as cover.
- **OVERLOAD.** Damage you take fills a meter. At 100% you trigger a 20-second awakening with its own cinematic. Only you see the cutscene; everyone nearby feels the shockwave.
- **Traversal.** Wall-climb any building, grab ledges, double jump and sprint across the rooftops.
- **Strays.** 20 original spirit companions in common, rare, epic and mythic tiers. Each has its own procedural idle animation (floating, looking around, a personality accent).
- **Retention loop.**
  - Daily quests, a 7-day login streak and a weekly KO leaderboard in the lobby.
  - KO-count titles and auras.
  - Psychic odd jobs (bus driving, cat rescue, scaffold work).
- **Winter beta map.** Snowfall, snowy pines, a lit plaza Christmas tree and a day/night sky.

## Art: anime backgrounds, built in Blender

The town is made to look like Japanese anime background art, not Roblox blocks.

- **7 hand-modeled buildings:** a two-storey house, an apartment block, an apaato, a family restaurant, a shophouse, a shop row and a konbini. There are also street props: cars, a bus, vending machines, street lamps, traffic lights, utility poles, benches and trees.
- **Painted look.** Every model gets a procedural painterly material (vertical gradients, paint blotches, rain streaks, ambient occlusion, ink edges, window glints). It's baked to a texture and gets an inverted-hull ink outline, so it reads as cel-painted in game.
- **Pipeline.** I script Blender from Python through MCP, bake, export FBX at 1 stud = 1 unit, import into Studio and place the models with code. Visual meshes stay non-colliding; gameplay uses separate invisible colliders.

## What I built (engineering)

- **Server-authoritative combat.** Every hit is validated on the server. A targeting layer replaced the 1v1 "who is my opponent" assumption that sat in 27 places, so the same combat code runs both duels and the 12-player free-for-all.
- **Anti-cheat movement (MoveGuard).** Speed, teleport, vertical and ladder checks. Sprinting is allowed without trusting any flag from the client.
- **Player data.** Session-locked DataStore profiles with saving that survives the server shutting down.
- **Monetization done safely.** Robux purchases are granted exactly once and verified by replaying saved receipts. There's a VIP and a 2x XP game pass, Key packs and a time-boxed Founder pack. Nothing sold is raw power.
- **Economy and progression.** XP, levels, Keys, rolls with dupe protection and duel anti-farm caps.
- **Launch tooling.**
  - LaunchCheck refuses to go live while any dev switch is on.
  - An automated smoke test currently passes 78 out of 78 checks.
  - A performance budget for phones caps the lights, triangles and visual effects.

**By the numbers:** about 300 commits, 160+ Luau modules and about 39k lines of code since December 1, 2026.

## How I work

I design the game, write code myself and act as the project lead for two AI coding agents. One builds gameplay, the client and the maps. The other owns data, the economy and security review, and audits the first agent's commits. I set the rules they work under:
- separate file lanes for each agent;
- nothing counts as done until it has been played in Play mode;
- explicit git staging only;
- launch gates before release.
I also direct the Blender art pipeline.

## Tools

Luau (strict) · Rojo · Roblox Studio · Blender (Python/bpy) · Git/GitHub

---

*The source code stays private until after launch to protect the anti-cheat logic.*
