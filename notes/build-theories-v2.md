# Master at Arms — build theories v2 (2026-12-11, from scratch)

User brief: any skill, any weapon, ascendancy must be Master at Arms. Current P1 (Charged Slash + Conduit) stays as the live build meanwhile.

## What live play taught us (use these, not old assumptions)
- Arcs carry. Charged Slash + Conduit tested **53k** vs 3-Frenzy Eviscerate **19k** (user in-game, lvl 45). Paper math said the opposite → the game adds something we don't count (more Arc projectiles hitting, Shock, Herald bolts). `unverified` which.
- Eviscerate Strikes hit your own Conduit (user in-game). The Conduit is a target. Anything that hits it may burn its 10 hits.
- Weapon set points are converted normal points, not extras (user in-game). Budget = normal points.
- Arc cap: Brinerot Arc CD 0.15 s → max ~6.7 Arcs/s (granted-skills.md §1). More Strikes/projectiles per second = more Arcs, up to the cap.

## Hand math basis
L20 gem %, no supports, single target, % of weapon per second. 2H sword 1.2 APS (base), crossbow 1.6 APS (`unverified`). Arc = 187%, 1 of 5 projectiles hits a lone boss (`unverified`). Same basis for every row so they compare.

| # | Theory | Paper %/s | Melee? | Testable now? |
|---|---|---|---|---|
| 1 | **Charged Blade Field** (add-on to current build) | current ~540 + up to ~717 | yes | **yes, today** |
| 2 | **Storm Gunner** (crossbow Rapid Shot through Conduit) | ~2,070 | no (ranged) | needs crossbow |
| 3 | **Cyclone Storm** (Cyclone inside Conduit on Shocked Ground) | ~1,070 best / ~460 worst | yes | needs Cyclone gem |
| 4 | **Forge Mirage** (Redblade: every Strike echoed) | ~785 with Charged Slash | yes | needs a Redblade char |
| — | Current P1: Charged Slash + Conduit | ~540 (game says better) | yes | live |

---

## 1. Charged Blade Field — Buried Blades charged by Arcs
**Idea:** Earthrend plants Buried Blades. Blades "can be charged by Chaining Lightning beams, causing them to fire their own Chain Lightning". Brinerot Arc has `is source of chaining lightning damage` (same flag as Living Bolt and Charged Blades). Arcs fire constantly → blades stay charged → 10 blades zapping the boss.
- Earthrend (granted-skills.md §2, vaal.tools L20): fissure 94%, eruption 78%, **Charged Blades 43%, zap every 0.6 s, 3.5 m, 3 targets**, limit 10 blades, blade 8 s, charge 4 s. Ready Stance: "a series of blades along the length of the fissure".
- Math: 10 blades × 43% / 0.6 s = **~717%/s** on a boss if all 10 are in 3.5 m and stay charged. Doubles the current build on paper.
- Fits the current character: same sword, same Conduit, Earthrend is tier 3. Ready Stance from Bloodied Blade.
- **Kill-switches:** (a) do Arcs count as "Chaining Lightning beams" for charging? (b) how many blades does a Ready Stance Earthrend make? (c) can Arcs or your Slashes hit/destroy the blades?
- Not Seething Metal: it liquefies Buried Blades (eats them). Seething sustained = 327% per 2 s ≈ 164%/s (poe2db L20). Charged blades win.

## 2. Storm Gunner — crossbow Rapid Shot through the Conduit (= old P3, now allowed)
`builds/storm-gunner.md` has the full doc. The user now accepts any skill, so ranged is back in.
- Rapid Shot (poe2db, 1.0): 550% attack speed, 94% @ L20, 100 bolts, 60% phys → fire, 1.0 change "+20% more attack speed", "no longer overheats". ~8.8 bolts/s.
- Bolts through the Conduit → Arcs at the cap: 6.7 × 187% = 1,247 + Rapid Shot 8.8 × 94% = 827 → **~2,070%/s**. ~3.8× current P1 on paper.
- Conduit needs a melee weapon ("Requires Any non-Talisman Melee Martial Weapon"): crossbow set 1, melee set 2 to throw.
- **Kill-switch:** do projectiles passing through use up the Conduit's 10 hits? If yes: 10 Arcs per throw, then ~6 s CD → drops to ~600-700%/s.
- Cheap test on the current char: Ready Stance Charged Slash (5 projectiles) through the Conduit. Count Arcs. Does the Conduit vanish sooner?

## 3. Cyclone Storm — melee Arc capper
**Idea:** Cyclone is a Strike that hits ~4×/s. With Lightning Strikes ("Triggers Brinerot Arc when you use a Strike within its radius") that is near the Arc cap, in melee. Blade Conduit leaves Shocked Ground → Cyclone becomes a lightning cyclone.
- Cyclone (poe2db): Sword, Melee, **Strike**, Channelling · 330% attack speed · 29-56% · Dual Swords or 2H Sword · "Overlapping an Elemental Ground Surface takes on that Element" · "Elemental cyclones Gain 50% of damage as damage of the corresponding Type".
- Blade Conduit: Nova, CD 6 s, 374% @ L20, Shocked Ground 3 m 4 s (vaal.tools).
- Math: 1.2 × 3.3 ≈ 4 hits/s × 56% × 1.5 = 333 + Arcs 4 × 187% = 740 → **~1,070%/s**.
- Worst case: Cyclone hides "main channelling action sustains every 600% of attack time" (poe2db hidden stat). If "use a Strike" fires once per sustain (every ~6 hits) → ~0.66 Arcs/s → **~460%/s**, worse than now.
- **Kill-switches:** (a) one Arc per spin hit, or per sustain? (b) do Cyclone hits burn the Conduit's 10 hits? (Eviscerate hit it, so likely yes.) (c) the nerf: vaal.tools 56% vs older poe2db 78%.

## 4. Forge Mirage — Redblade, every Strike echoed
**Idea:** pick Redblade instead of Brinerot. Standing near the sphere grants Redblade-Forged every 0.6 s; Strikes consume it → Flare + **Heat Mirage: "Consuming Redblade-Forged causes a Forged Mirage to Echo the Strike."** Roughly a free copy of your Strike every 0.6 s.
- Forge (granted-skills.md §1): Forged every 0.6 s within 3 m · Flare 163% @ L20 · sphere hit limit counts **Slams** (6), not Strikes → no "Strikes eat the Conduit" problem.
- Math with Charged Slash (1.38/s, 0.72 s apart > 0.6 s, so every Slash is Forged): 280 Slash + 280 echo + 1.38 × 163 Flare = **~785%/s**. Bigger Strike = bigger echo.
- Molten Offering: added fire = 30% of the thrown weapon's fire damage.
- **Kill-switches:** (a) does Forged stack, or is it one charge (caps echo at 1.67/s)? (b) is the echo full damage? (c) Lessons in War is choose-one: the current char would need an ascendancy respec.
- Fire, not lightning: the current char's 30% lightning is wasted; the 2H and melee nodes still apply.

## Dropped
- **Eviscerate core** (P1/P2): tested 19k vs 53k.
- **Mutewind Tempest:** durability 10, projectiles "destroy" Tempests (Avalanche text) → ~10 Ice Bursts per 6 s (weapon-sweep.md).
- **Seething Metal** as main: ~164%/s sustained; eats the blades #1 needs.
- **Mace slams + Forge eruptions:** 6 slams per sphere cap (weapon-sweep.md).

## Tests for the user, cheapest first (current character)
1. Plant Earthrend blades near the Conduit, then Charged Slash. Do the blades get charged (glow / zap)? → decides #1.
2. During the 53k combo: does the Conduit disappear before 30 s? → do Slash hits burn its 10 hits.
3. Ready Stance Charged Slash through the Conduit: how many Arcs? Conduit gone sooner? → decides #2.
4. Lone boss: how many of an Arc's 5 projectiles hit?

## Screenshots wanted
- **Earthrend** (in-game tooltip, all tabs: how many blades in Ready Stance)
- **Cyclone** (if the user can get the gem)
- **Seething Metal** (in-game, to confirm)
- **Charged Slash Projectiles tab** again only if Chaining text differs
