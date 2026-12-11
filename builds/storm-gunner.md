# Storm Gunner (P3, range hybrid)
Status: idea
Core loop: throw a melee weapon (set 2) to make a Brinerot Conduit between you and the target → Rapid Shot from the crossbow (set 1) streams bolts through it → every pass triggers a Brinerot Arc, held at the 0.15 s cooldown cap → Storm Lord turns Arc lightning into Electrocute.

Why it exists: see `notes/weapon-sweep.md`. Arc damage is capped by its cooldown; Rapid Shot is the only skill found that keeps Arcs at the cap all the time, and it does so from range.
All numbers L20, poe2db / vaal.tools datamine 2026-12-12. Game not live.

## Ascendancy (8 pts) — order
| Lab | Points | Take | Why |
|---|---|---|---|
| 1 | 2 | Attack Speed → **Lessons in War: Brinerot** | Conduit. Projectiles passing through trigger Arcs. No notable needed for that. |
| 2 | 2 | **The Storm Lord**, **Deadly Current** | Arc lightning builds Electrocute → Shocked + cannot act. DC: Arc chains +1, 2 Conduits (coverage; may not double Arc rate, see sweep). |
| 3 | 2 | Passive Points → **Manifold Master** | Pinpoint on the crossbow set. 3rd set. |
| 4 | 2 | Armour and Evasion → **Formative Years: Pit Fighter** | Defense: Blood of the Arena leech. Rapid Shot keeps 40% phys → Blood Loss. |
Skipped: **Lightning Strikes** (no Strikes in this build). **Tsoatha's Blessing**: take it instead of Pit Fighter only if the thrown weapon has big flat lightning — then 30% of it is added to **every** Rapid Shot bolt.

## Weapon sets
| Set | Weapon | Mastery | Job |
|---|---|---|---|
| 1 | **Crossbow** | **Pinpoint** — 20% more Ignite duration, 20% increased Cooldown Recovery, 20% less move speed penalty while using skills | Rapid Shot. CDR → Conduit CD 6 s → 5 s. Rapid Shot has −70% move speed while firing (poe2db). |
| 2 | Thrown weapon: any non-Talisman melee martial weapon, high base phys | any — `unverified whether set 2's mastery is ever active` | Only thrown. Arc damage = this weapon's damage (100% phys → lightning). |
| 3 | free | **Consideration** (10% increased Spirit, +15% Block) if masteries work off-set; else a backup weapon | — |

## Skill bar + supports (5 sockets assumed)
### Rapid Shot (set 1, crossbow) — main
T5 (char level 14) · 550% attack speed · 94% per bolt · 100 bolts per clip · 60% phys → fire · heat for other skills · "can be used instantly in any set" · 1.0: 20% more attack speed, no overheat (poe2db version history).
GGG rec: Fire Attunement, Rapid Attacks I, Multishot I/II, Elemental Armament II, Fresh Clip, Immolate, Mobility, Gambleshot, Inferno, Nimble Reload, Rapid Clip, Pierce III, Measured Ammo Conservation, Stoicism II.
Pick: **Multishot II, Rapid Attacks I, Elemental Armament II, Fresh Clip, Inferno** (fire + ignite pairs with Pinpoint). Support texts not pulled yet: `unverified`.

### Conduit of the Stormy Seas (set 2) — the engine
Supports carry to the Arcs (poe2db "Supported By"). **Elemental Penetration** (30%), **Prolonged Electrocution** (Jolt stacks, more lightning taken), Chain I/II for maps, 2 open.

### Spirit
Blood of the Arena (cost unknown). Rest open: candidates Herald of Thunder (crossbow list on poe2db), War Banner. Pick at launch.

## Gameplay loop
**Boss:** swap to set 2 → throw Conduit **between you and the boss** (so bolts must pass through) → set 1 → hold Rapid Shot. Recast Conduit on CD (5 s with Pinpoint) or when the fight moves.
**Maps:** Conduit lasts 30 s: throw it into the next room, stream bolts through. Arcs chain 5 (6 with DC) through packs.

## Leveling
### Path A: Act 1 → endgame
1. Acts 1-2: crossbow T1 skills (Armour Piercing Rounds, Fragmentation Rounds, Permafrost Bolts, Explosive Grenade). Rapid Shot at char level 14.
2. Lab 1 → Brinerot: Conduit online. Lab 2 → Storm Lord + DC.
3. Lab 3 → Manifold (Pinpoint). Lab 4 → Pit Fighter.
### Path B: Act 4 → endgame
Respec to crossbow set 1 (Rapid Shot) + thrown weapon set 2 (Conduit). Labs in the order above.

## Crucial gear
- **Crossbow** (set 1) and a **high-phys melee weapon** to throw (set 2). That's it.

## Hand math — base gem %, no supports, single target, per 4.1 s (same window as P1)
Assume crossbow 1.6 APS (`unverified`), Arc CD shared across both Conduits, 1 of 5 Arc projectiles hits the boss.
| Piece | Math | % |
|---|---|---|
| Arcs at cap | 4.1 s / 0.15 s = 27 Arcs × 187% | 5,113 (thrown-weapon base) |
| Rapid Shot | 1.6 × 5.5 = 8.8 bolts/s × 94% × 4.1 s | 3,391 (crossbow base) |
| **Total** | | **~8,500** |
| If passing projectiles use Conduit durability (10 hits, 2 Conduits, 5 s CD) | 20 Arcs per 5 s → ~16 per 4.1 s × 187% + 3,391 | **~6,460** |

| Build | per 4.1 s | Uptime |
|---|---|---|
| **P3 Storm Gunner** | ~8,500 | constant, ranged |
| P1 Storm Eviscerate (shared Arc CD, + Combat Frenzy) | ~7,300 | burst every 4.1 s, melee |
| P2 Blood Eviscerate | ~7,000 | burst, melee |
| Fubgun Concussive Trap | 5,900 (9,400 with Darkness) | burst |
| Cyclone (creators) | 56% per hit | — |

## Weak spots
- **Kill-switch:** passing projectiles using up Conduit hits (see sweep).
- Rapid Shot: −70% movement speed while firing. Pinpoint cuts the penalty by 20%.
- Two damage bases (crossbow + thrown weapon) split gear and tree.
- Physical max hit is the low point: 4,574 vs ~14,000 elemental (Redux, see below).

## Redux pass — main tree + defense (2026-12-12)
Saved: `Documents/Path of Building (PoE2)/Builds/P3 Storm Gunner.xml` (local, not in repo).
Level 90. Ascendancy 8/8 as above. Main tree 107 used of Redux's 114. User ruling (Manifold) leaves 108, so 1 point is spare.
Weapon set points 0/30 so far: not planned yet.

**Main tree notables (Redux tree 1_0, text from node_info):**

| Role | Notables |
|---|---|
| Damage | Specialised Shots, Heavy Ammunition, Careful Aim, Overwhelm, Singular Purpose, Prolonged Assault, Guts and Glory |
| Penetration (should also hit Arc's lightning, `unverified` that Arc counts as an Attack) | Forces of Nature (attack pen 15%), Primal Sundering (pen 12%) |
| Electrocute | Thunderstruck |
| Defense | Effortless Grace, Backup Plan, Relentless, Saqawal's Hide, Saqawal's Talon, Afterimage, Catlike Agility, Sturdy Metal, Defiance, Knight of Izaro, Knight of Chitus |

Skipped Careful Consideration. It is the top EHP pick in tree_suggest, but it gives −30% evasion when hit recently, which fights Backup Plan.

**Placeholder gear:** mid rolls (range 0.6), ilvl 82, no uniques, no prices.
- Armour/Evasion body, helmet, gloves and boots carry all 3 elemental resistances, life and A/E%.
- Rings and amulet carry life, chaos resistance, Str and Dex.
- Ring 1 has 7.5% physical leech.
- Resistances end up at 75/75/75 and chaos 75.

**Defense numbers (Redux):**

| Stat | Value |
|---|---|
| Life | 3,829 |
| Armour / Evasion | 8,913 / 9,023 |
| Evade chance | 49% |
| Deflect chance | 28% |
| Physical damage reduction | 48% |
| Max hit taken: physical | 4,574 |
| Max hit taken: fire / cold / lightning | 14,182 |
| Max hit taken: chaos | 15,316 |
| Total EHP | 31,663 |
| Life regen | 61.7/s |
| Movement speed mod | 1.33 |

Read: the elemental side is solid. The physical one-shot is the risk.
Fixes, in order:
1. Phys taken as elemental, if a 1.0 source exists (`unverified`).
2. More life %.
3. Endurance charges, which Redux config leaves off.

**DPS (Redux): 175,604 CombinedDPS. Do not trust it.**
- It uses the pre-1.0 Rapid Shot gem (overheat, old numbers).
- Supports chosen by Redux DPS sort: Fresh Clip II, Rapid Attacks II, Elemental Armament II, Deliberation, Hit and Run.
- Hit and Run alone adds +70k, and that is conditional. Fresh Clip II's +22k uses reload math that may change in 1.0.
- The figure has **no Arc damage at all** (no granted skills in Redux).
- So the number is useless for comparing builds. The hand math above (~8,500% per 4.1 s) is still the comparison metric.
- Re-run once Redux has the 1.0 gems.

### Spirit: 90 of 100 (Redux, requirements met)

| Skill | Spirit | Why |
|---|---|---|
| Herald of Thunder | 30 (poe2db) | Killing a Shocked enemy with an attack makes the next 2-3 attack hits release bolts. Arcs shock, and Rapid Shot fires many hits. |
| Combat Frenzy | 30 | Frenzy on Electrocute (Storm Lord). |
| Herald of Ash | 30 (Redux, pre-1.0 data) | Rapid Shot is part fire. Overkill → ignite: pack clear. |

Redux DPS does not move with these: the herald effects are conditional and Frenzy charges are off in config.

### Weapon set plan (in-game list)
Redux cannot allocate weapon set points. Every try lands in the main tree.

Method:
1. Test each node in the main tree.
2. Read the DPS delta (pre-1.0 gem, so relative only).
3. Roll back.

**Set 1 (crossbow, the set you live in), 30 points:**

| Pts | Notable | Text (Redux node_info) | Redux delta |
|---|---|---|---|
| 3 | Flash Storm | 30% shock chance, 15% lightning pen | +19.7k (also feeds Arc) |
| 3 | Exposed to the Inferno | 18% fire pen | +23.6k (Rapid Shot fire part) |
| 4 | Precision Salvo | 6% attack speed, 12% accuracy | +13.4k |
| 5 | Lightning Rod | 30% chance lightning hits are Lucky | +5.4k (Arc not counted) |
| 11 | Electrocution | Electrocuted enemies take 20% increased damage | not scored (needs Electrocute on) |
| 4 | Short Shot | 20% projectile dmg, −10% projectile speed | +7.7k |

Precision Salvo and Lightning Rod were not stacked in Redux (the point cap blocked it), so their deltas are single-node scores from tree_suggest.

**Set 2 (thrown weapon):** you sit in it only for the throw.
- Take Flash Storm, Lightning Rod and Electrocution here too. That covers Arc whether it reads set 2's passives (throw time) or set 1's (fire time). `unverified`
- Spend the rest on life / armour.

**Set 3 (Manifold, Consideration):** copy set 1 for now.

**Still open:** charms (2 empty), thrown weapon base, which set's passives Arc uses.

## Launch checklist
1. Projectiles through the Conduit: do they use its 10 hits?
2. Arc CD shared between 2 Conduits or separate?
3. How many Arc projectiles hit one boss?
4. Does the Conduit stay "between" you and a moving boss, or do you need to recast a lot?
5. Masteries: active only on their own set?
