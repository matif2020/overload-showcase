# OVERLOAD: Multiplayer Psychic Combat

**Roblox · launching December 2026**

1v1 psychic duels in an anime-style town. Shove, grab and throw the environment with telekinesis. Taking damage fills your OVERLOAD meter, and at 100% you power up for 20 seconds.

**Demo:**



https://github.com/user-attachments/assets/329b6848-aa42-42b5-9648-f7f1ecf96195



## What I built

- **Server-authoritative combat:** every hit, cooldown and knockback is validated on the server; clients only send inputs
- **Anti-cheat movement validation:** speed, teleport, flight and hover checks with rubber-banding, hardened over multiple security audit rounds
- **Player data:** session-locked profiles, autosave, retry with backoff, versioned save format
- **Exactly-once purchases:** receipts are recorded in the player's save, so a retried purchase can never be granted twice
- **Economy:** in-game currency, a shop, daily jobs with S/A/B/C grades, and server-side power rolls with published odds and a pity system
- **Content:** 3 playable powers, 3 weapons, a 400×400 map with climbing, and a full menu

## How I work

I design and code the systems and direct two AI coding agents: Claude Code owns gameplay and UI, Codex owns data, the economy and security review. Each owns separate modules under rules I set: explicit-path commits, server authority, code review before shipping. I run the playtests and turn the findings into fix rounds.


**Tools:** Luau, Rojo, Git, Roblox Studio

---

Source is private until launch to protect the anti-cheat logic. Happy to walk through any system live.
