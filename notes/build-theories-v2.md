# Master at Arms — build theories v2 (2026-12-11, redone from scratch)

User brief: any skill, any weapon, ascendancy must be Master at Arms. Current P1 (Charged Slash + Conduit) stays live meanwhile.

**Bias check (user called it out):** the first pass anchored on the user's own Conduit + sword setup (3 of 4 theories). This pass started from the full poe2db skill list (/us/Skill_Gems, all weapon groups: bow, sword, dagger, mace, elemental, spear, crossbow, quarterstaff, primal) and from every MaA engine, not from the current character.

## Live-play lessons (beat old assumptions)
- Arcs carry: Charged Slash + Conduit **53k** vs 3-Frenzy Eviscerate **19k** (user in-game, lvl 45). Paper math said the opposite → the game adds damage we don't count. `unverified` what.
- Eviscerate Strikes hit your own Conduit (user in-game).
- Weapon set points = converted normal points, not extras (user in-game).

## MaA engine inventory (notes/master-at-arms-nodes.md, granted-skills.md)
| Engine | Core text | Wants |
|---|---|---|
| Brinerot Conduit | Arc 187%, 5 proj, CD 0.15 s; projectiles through it or Strikes in radius (Lightning Strikes) trigger Arcs | many Strikes/projectiles per second |
| Mutewind Tempest | projectiles that touch it are **copied** + Ice Burst 326%; 10 hits | few, big projectiles |
| Redblade Forge | Forged every 0.6 s near sphere; Strikes consume it → Flare 163%; Heat Mirage: **"a Forged Mirage Echoes the Strike"**; Slams on sphere → Eruption 326% | big Strikes |
| Formative Years | Blackguard: slams trigger chargeable Buried Blades · Pit Fighter: Blood Loss leech · Slumborn: Sand Disk on Heavy Stun | slams / phys / stun |
| Masteries (1 free per set with Manifold) | **Conviction:** Phys Hits Lucky, **"Final Strikes can be performed twice in succession"** · Bombardment: Repeatable Attacks 20% extra repeat, +50% chain · Ruin: Strikes Splash · Determination · Malice · Pinpoint (20% CDR) · Consideration | combo skills with a Final Strike |
| Traditions | Karui +200 life · Vaal aggravate bleed · Maraketh cold → ignite | niche |

## Hand math basis
L20 gem %, no supports, single target, % per second. Base weapon 1.2 APS for every weapon (spear/crossbow real APS `unverified`). Arc 1 of 5 projectiles hits a lone boss (`unverified`).

## Ranked
| # | Theory | Weapon | Paper %/s | Melee? | New engine? |
|---|---|---|---|---|---|
| 1 | **Stag Stampede** — Primal Strikes + Conviction + Arcs for Shock | Spear (+ melee throw weapon) | **~1,750** (range 1,170-2,550) | yes | **yes** |
| 2 | **Storm Gunner** — Rapid Shot through Conduit | Crossbow | ~2,070 (~650 if bolts use Conduit hits) | no | old P3 |
| 3 | **Spearhead Detonation** — Rapid Assault + Detonator + Conviction + Arcs | Spear | ~1,700 | yes | yes |
| 4 | **Tempest Lance** — Lightning Spear copied by Mutewind | Spear | ~900 | hybrid | yes |
| 5 | **Mirage Stampede** — #1 on Redblade: Heat Mirage echoes the Final Strike | Spear | #1 + up to ~1,300 | yes | yes (wild) |
| 6 | Charged Blade Field (add-on to current build) | Sword | current + up to ~717 | yes | add-on |
| 7 | Cyclone Storm | 2H sword | ~1,070 / ~460 | yes | Conduit variant |
| — | Current P1 (Charged Slash + Conduit) | Sword | ~540 on paper (game: better) | yes | live |

---

## 1. Stag Stampede — Primal Strikes (spear) — **DEAD for bossing** (user in-game report 2026-12-12: ~1 stag hits a boss, Final Strike fires no Arc; ties at best)
**Redux build + hand math (2026-12-12): `builds/stag-stampede.md`.** L72: ~79k/s (4 of 7 stags hit, no +50%) vs 46.2k for the current Slash+Conduit, ties if the stampede misses, ~0.64x with no Shock. The Storm Lord blocks Arc Shock.
Primal Strikes (poe2db, L20): Melee Strike, Lightning, Payoff · 80% attack speed · normal strikes **250%** (40% → lightning) · first two strikes "conjure a charging Wildwood spirit if they Hit a Shocked enemy" · **Final Strike 312%**, 35% less attack speed, 60% → lightning, **"Inflict Elemental Exposure on Hit, lowering Total Elemental Resistances by 50%"**, "Consume Shock on Hit" → stampede of **7 spirits** (hidden `primal strikes number of stags [7]`) · Spirits **435%** each, 100% lightning, hidden "stampede damage +50% final".
- Shock source (Primal "never shock"s itself): Brinerot Conduit. Strikes in radius fire Arcs (Lightning Strikes); Arc lightning shocks. **Skip The Storm Lord** here (it stops lightning hits contributing to Shock chance).
- Combo time: 1.04 + 1.04 + 1.6 s ≈ 3.7 s.
- Per combo: 2 × 250 + 2 spirits × 435 + final 312 + stampede (4 of 7 hit × 435 × 1.5 = 2,610) ≈ 4,290 → **~1,170%/s**. All 7 hit: ~1,700%/s.
- Exposure −50% elemental res on the boss → ×1.5 on the mostly-lightning damage → **~1,750%/s** (up to ~2,550).
- **Conviction** (spear mastery): Final Strike twice → a 2nd 312% + Exposure refresh (shock already consumed). Phys hits Lucky.
- Arcs on top: 3 Strikes per combo → ~150%/s.
- **Kill-switches:** how many of 7 stags hit one boss; does the +50% final stack on 435%; do Arcs shock reliably on bosses; Conviction needs a spear equipped?

## 2. Storm Gunner — crossbow (old P3, now allowed)
`builds/storm-gunner.md`. Rapid Shot (poe2db 1.0): 550% attack speed, 94%, no overheat, +20% more attack speed in 1.0. 6.7 Arcs/s × 187% + 8.8 bolts × 94% ≈ **2,070%/s**. Kill-switch: do bolts burn the Conduit's 10 hits (→ ~650%/s).

## 3. Spearhead Detonation — Rapid Assault (spear)
Rapid Assault (poe2db, L20): 6 stabs 78%, 40% attack speed · **Final Strike 312%** leaves a spearhead (limit 5 per target, 30 s) · **Detonator Skills explode spearheads: 546% each**.
- One use ≈ 2.1 s: 6 × 78 + 312 = 780 + 1 spearhead (546 when detonated) → ~630%/s.
- **Conviction:** Final Strike twice → 2 spearheads per use → ~1,040%/s.
- Arcs: 7-8 Strikes per use ≈ 3.6/s × 187% ≈ 670%/s → **~1,700%/s**.
- Needs a Detonator (spear: Explosive Spear). Its numbers not pulled yet.

## 4. Tempest Lance — Lightning Spear through Mutewind
Lightning Spear (poe2db, L20): 343%, 60% attack speed, bolts 5 × 234%, Frenzy → splits to 3. Tempest copies the spear + Ice Burst 326% per touch; 0.72 throws/s never empties 10 hits per 6 s. Per throw 343 + copy 343 + 326 ≈ 1,012 + bolts → **~900%/s**. Cold/lightning mix. Below #1.

## 5. Mirage Stampede — #1 on Redblade (wild, `unverified`)
Heat Mirage echoes "the Strike" that consumes Redblade-Forged (every 0.6 s). Primal swings are ~1 s apart, so every swing is Forged, Final Strike included. If the echo copies the Final Strike **with** its stampede → +~2,600-4,900 per combo. Loses Arcs → needs another Shock source (Lightning Spear bolts: 200% more Shock chance). Could beat everything or fizzle (does the echo still have a Shock to consume?).

## 6. Charged Blade Field (add-on to the current build) — DEAD (user in-game report 2026-12-12: Arcs don't charge Earthrend blades, "nothing happens")
Earthrend blades "can be charged by Chaining Lightning beams"; Arc has `is source of chaining lightning damage`. 10 blades × 43% / 0.6 s ≈ +717%/s if Arcs charge them. Cheapest test of all.

## 7. Cyclone Storm
Cyclone 330% attack speed, 56% (vaal.tools nerf), Strike, elemental cyclone +50%. ~4 hits/s → near Arc cap → ~1,070%/s, but a hidden "sustains every 600% of attack time" may mean one "use" per ~6 hits → ~460%/s. Likely breaks the Conduit (Eviscerate did).

## Dropped (and why)
- Eviscerate core: tested 19k vs 53k.
- Mace slams + Forge eruptions: 6 slams per sphere.
- Bleed builds (Pit Fighter, Haemorrhage, Vaal): 1.0 removed bleed from the tree, Bleed supports unobtainable (granted-skills.md §3).
- Flicker Strike (quarterstaff): Power Charges; MaA's charge tools are Frenzy.
- Seething Metal: ~164%/s, eats Buried Blades.
- Sand of the Dunes: triggers on Heavy Stun, rare on bosses.

## Tests (current character can do #6 and the Conduit questions)
1. Earthrend blades next to the Conduit + Charged Slash: do blades charge? (→ #6)
2. Does the Conduit vanish before 30 s in the 53k combo? (→ #2, #7)
3. Ready Stance Charged Slash projectiles through the Conduit: Arc count, Conduit lifetime? (→ #2)
4. Lone boss: how many of an Arc's 5 projectiles hit? (→ all Brinerot rows)

## Screenshots wanted
Primal Strikes, Rapid Assault, Explosive Spear, Lightning Spear, Earthrend (all tabs), Cyclone. Spear gems need a spear to be useful; tooltips alone settle the numbers.
