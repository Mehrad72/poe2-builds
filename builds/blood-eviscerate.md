# Blood Eviscerate (P2, safe)
Status: idea
Core loop: Bait and Switch Deflect + Rending Dash → Frenzy → Eviscerate (Lucky phys from Conviction) → every phys hit builds Blood Loss (Blood of the Arena) → kills explode (Herald of Blood) and leech life → Rending Dash consumes Blood Loss on the boss.

Same Eviscerate core as `builds/storm-eviscerate.md` (P1). Trades P1's lightning damage for defense and sustain.
All numbers L20 datamine (poe2db / vaal.tools, 2026-12-12) unless noted. Game not live.

## Ascendancy (8 pts) — order
| Lab | Points | Take | Why |
|---|---|---|---|
| 1 | 2 | Armour and Evasion → **Formative Years: Pit Fighter** | Blood of the Arena: 20% of phys hit damage → Blood Loss; 25-35% of Blood Loss leeched as Life on killing blow; 11-20% of Blood Loss consumed leeched. |
| 2 | 2 | Armour and Evasion → **Defensive Styles: Bait and Switch** | Deflect a Hit if you haven't Deflected Recently; that Deflect grants a Frenzy Charge. Deflect prevents 40% (poe2db /Deflect). |
| 3 | 2 | Passive Points → **Manifold Master** | Conviction + Ruin masteries, 3rd set, user ruling 30 pts per set. |
| 4 | 2 | Attack Speed → **Lessons in War: Brinerot** (default) — or Attack Damage → **Traditions of Combat** | Brinerot: Conduit as a boss add, Arcs from Charged Slash projectiles. Traditions: unknown until revealed in game; its Artefacts (Karui +200 life) cost 1 more point than we have. Decide at lab 4. |

Path costs: Redux `node_path_cost` (`notes/master-at-arms-nodes.md`). Defensive Styles routes through Formative Years.

## Weapon sets
| Set | Weapon | Mastery | Job |
|---|---|---|---|
| 1 | 2H sword (main) | **Conviction** — Phys Hits Lucky, 20% Blood Loss leeched as Life on killing blow, Final Strikes twice | Eviscerate, Rending Dash, Engage. Lucky = free boss damage; leech stacks with Blood of the Arena. |
| 2 | 2H sword (clear) | **Ruin** — Strikes Splash, 1 Glory per kill, Warcries Empower +1 Attack | Charged Slash / Perforate clear with Splash. |
| 3 | Thrown weapon (if Brinerot) | **Pinpoint** — 20% CDR `unverified: only while set 3 is out` | Conduit throw. |
Masteries one per set (poe2wiki). Whether a mastery works off its own set: `unverified` (creator-claims #13).

## Skill bar + supports (5 sockets assumed)

### Eviscerate (set 1) — same as P1
Supports: **Brutality II, Close Combat II, Heightened Charges, Perpetual Charge, Heft** (boss) / swap Heft → **Dismember II** (maps). All GGG rec on poe2db. Lucky (Conviction) stacks with Heft: more max hit + roll twice.
Alt 5th: **Vampirism** (Vampiric Boost once per 6 s) if leech is short.

### Rending Dash (set 1) — Frenzy + Blood Loss payoff
CD 4.1 s · 217% · consumes target's Blood Loss (target loses 35-50% of it as Life) · Frenzy 1 / 2 / 3. Blood of the Arena leeches 11-20% of Blood Loss consumed.
Supports: **Charge Profusion II, Second Wind, Cooldown Recovery II, Life Leech III, Close Combat I** (all GGG rec).

### Engage (set 1) — backup Frenzy from parry
187%, explosion 367%, consumes Parried → 1-3 Frenzy. GGG rec: Rapid Attacks I, Charge Profusion I, Impaling Blade I, Close Combat I/II, Heft.
Pick: **Charge Profusion I, Rapid Attacks I, Close Combat I**.

### Charged Slash (set 2) — clear + Arc feeder through Conduit
203%, projectiles 187% chain 3, 75% phys → lightning. Supports: **Chain II, Rapid Attacks II, Living Lightning II, Magnified Area II, Close Combat II** (GGG rec list in P1 doc).
Without Brinerot at lab 4: swap to **Perforate** (Strike, 140%, Blood Waves 265%) with Ruin splash. `unverified fit`

### Conduit of the Stormy Seas (set 3, only if Brinerot)
No Lightning Strikes here → only projectiles passing through trigger Arcs. Supports: **Elemental Penetration**, Chain I.

### Spirit (100 expected)
- **Blood of the Arena** — Spirit cost NOT shown on poe2db or vaal.tools. `unknown`
- **Herald of Blood** — 30 Spirit. 1.0: kill with Blood Loss → bloody explosion; no corpse destroy; 10-29% Bleed magnitude; +20% phys (patch notes l.2050, l.1272). Support: Magnified Area I (P4wnyhof pick).
- Rest: open. Combat Frenzy does NOT fit here (no Freeze/Electrocute/Pin source).

## Gameplay loop
**Maps:** Charged Slash / Perforate (set 2, Ruin splash) → kills with Blood Loss explode (Herald) → chain explosions → Rending Dash + Eviscerate on rares (kills add Strikes, Dismember chunks).
**Boss:** [set 3 → Conduit on boss] → set 1 → Rending Dash (3 Frenzy, consume Blood Loss, leech) → Eviscerate → Engage on Parried / Charged Slash through the Conduit until Dash is back. Bait and Switch Deflect hands you a Frenzy between Dashes.

## Leveling paths
### Path A: Act 1 → endgame
1. **Acts 1-2:** Charged Slash + Engage (both T1). Frenzy from parries.
2. **Lab 1 → Pit Fighter.** Blood of the Arena on. Herald of Blood when you have 30 Spirit.
3. **Rending Dash (T5).** **Lab 2 → Bait and Switch.**
4. **Char level 41 → Eviscerate.**
5. **Lab 3 → Manifold** (Conviction / Ruin). **Lab 4 → Brinerot or Traditions.**

### Path B: Act 4 → endgame
Respec at Act 4 straight into set 1 Eviscerate + Rending Dash + Engage, set 2 Charged Slash, Blood of the Arena + Herald of Blood. Labs in the order above.

## Crucial gear
- **2H swords** for sets 1 and 2 (3 if Brinerot: any non-Talisman melee martial weapon, high base phys).
- Nothing else build-defining.

## Hand math — base gem %, no supports, single target, per 4.1 s cycle
| Piece | Math | % |
|---|---|---|
| Eviscerate, 3 Frenzy | 265 × (9 + 0.05 × 36) | 2,862 |
| Rending Dash | 217% (+ Blood Loss consume: not counted) | 217 |
| Charged Slash, ~2.7 s | 4 × (203% + 187%) | 1,560 |
| Arcs from Charged Slash through 1 Conduit (Brinerot only) | 4 × 187% | 748 |
| Bait and Switch +1 Frenzy per cycle (if "Recently" ≈ 4 s, `unverified`) → 12 Strikes = 265 × (12 + 0.05 × 66) | + 1,193 | 1,193 |
| **Total** | | **~6,580** |
| Conviction Lucky on Eviscerate (1:2 range: mean 1.5 → 1.667 = ×1.11) | + ~450 | **~7,030** |

Vs benchmarks (same as P1 doc): beats Fubgun's verified ~5,900% burst; below his ~9,400% with Darkness. Beats Cyclone's 56% per hit by a mile. **P1 is the damage pick. P2 is the "don't die" pick.**

## Weak spots
- **Damage ceiling** lower than P1.
- **Spirit unknown:** if Blood of the Arena costs a lot, Herald may not fit.
- **Blood Loss ≠ Bleeding:** Blood of the Arena does not inflict Bleeding (creator-claims #17). Bleed-only payoffs (Bloodied Blade Blood Stance, Perforate bleed magnitude) won't trigger from it.
- **Mana:** same Eviscerate cost problem as P1.

## Redux numbers
None. Same pre-1.0 gem data problem. Redux CAN do the defense side (life, armour/evasion, res) once a tree exists.

## Launch checklist
1. Blood of the Arena Spirit cost.
2. Bait and Switch: how long is "Recently"? Frenzy uptime.
3. Conviction: Lucky applies while set 1 is out? Blood Loss leech numbers.
4. Herald of Blood explodes from Blood Loss made by Blood of the Arena (not just Bleeding)?
5. Traditions of Combat reveal → swap lab 4 if it beats Brinerot.
6. Support sockets per gem.

## Open questions
- Main tree not planned (life, armour/evasion, 2H sword, +Frenzy).
- Spirit left after Blood of the Arena + Herald.
