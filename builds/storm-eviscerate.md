# Storm Eviscerate (P1, max damage)
Status: idea
Core loop: get Frenzy → Eviscerate teleport-strikes inside 2 Brinerot Conduits → every Strike triggers Brinerot Arcs → Storm Lord turns Arc lightning into Electrocute → Electrocute feeds Combat Frenzy → more Frenzy → more Eviscerate.

All skill numbers are L20, datamine (poe2db / vaal.tools, pulled 2026-12-12) unless noted. Game is not live: every number is `datamine-only` until in-game text.
Support text: poe2db support pages, 2026-12-12. "GGG rec" = listed under the skill's "Recommended Support Gems" on poe2db.

## Ascendancy (8 pts) — order
| Lab | Points | Take | Why |
|---|---|---|---|
| 1 | 2 | Attack Speed → **Lessons in War: Brinerot** | Conduit of the Stormy Seas. Arcs from projectiles passing the Conduit (Charged Slash). |
| 2 | 2 | **Lightning Strikes**, **The Storm Lord** | Strikes in the Conduit radius trigger Arc. Arc lightning builds Electrocute; Electrocuted = Shocked. |
| 3 | 2 | Passive Points → **Manifold Master** | 3rd weapon set, free mastery per set, 20% less attr req, user ruling: 30 pts per set. |
| 4 | 2 | **Deadly Current**, **Tsoatha's Blessing** | 2 Conduits + Arc chains +1. Tsoatha last: only worth it if the thrown weapon has flat lightning (see gear). |

Source: `notes/master-at-arms-nodes.md` (costs from Redux `node_path_cost`), element lock per poe2wiki.
Rejected: Formative Years branch (no points left). Blood of the Arena is P2.

## Weapon sets
| Set | Weapon | Mastery | Job |
|---|---|---|---|
| 1 | 2H sword (main) | **Ruin** — Strikes deal Splash, 1 Glory per kill, Warcries Empower +1 Attack | Eviscerate, Charged Slash, Rending Dash. Splash = clear. |
| 2 | Thrown weapon: any non-Talisman melee martial weapon, high base damage | **Bombardment** — Projectiles 50% additional chance to Chain `unverified: does it apply to Arcs?` | Cast Conduit from here, swap back to set 1. Arcs are "triggerable in any set" (poe2db). |
| 3 | 2nd 2H sword (boss copy) | **Conviction** — Phys Hits Lucky, 20% Blood Loss leech on kill, Final Strikes twice | Optional boss set. Swap to it before Eviscerate on bosses. `unverified: mastery only active on its own set` (creator-claims #13). |

Why throw from set 2: Conduit "Cannot Attack with thrown weapon until recalled" (granted-skills §1). Throw the set 2 weapon, keep the set 1 sword.

## Skill bar + supports (5 support sockets: Redux `baseSupportSockets: 5`, pre-1.0 data, check in game)

### Eviscerate — boss + pack nuke (set 1)
265%, Strike, 3 Strikes per Frenzy consumed at 480% more attack speed, +5% more per previous Strike, kills add Strikes (+1/+2/+3), requires 1 Frenzy, cannot gain Frenzy during use. Gem tier 11, char level 41 (poe2db).
| Support | Text (poe2db) | Why |
|---|---|---|
| Brutality II (I early) | Gain 30% (I: 25%) of Damage as Extra Phys, 50% less Elemental | Eviscerate is pure phys. GGG rec. Halves Tsoatha's added lightning on this skill: fine. |
| Close Combat II (I early) | I: 20% more Attack Damage within 1 m, down to 0 at 3.5 m | Eviscerate teleports to the target → always close. GGG rec. |
| Heightened Charges | 25% chance benefits of consuming Charges are doubled | Doubled = 6 Strikes from 1 Frenzy. GGG rec. |
| Perpetual Charge | 25% chance to not remove Charges but still count as consumed | Free re-cast. GGG rec. |
| **Heavy Swing** (tier 4, ilvl 45) | 35% more Melee Physical Damage, 10% less Attack Speed (poe2db) | GGG rec for Eviscerate. Beats Brutality II on both user swords: pure phys Glyph Stinger ×1.35 vs ×1.30; Chimeric Beak ~×1.25 vs ~×1.16 (Brutality halves its fire + lightning). Speed loss nearly free: Eviscerate is Frenzy-gated, not speed-gated. With only 3 sockets: Heavy Swing + Heightened Charges + Brutality II (Glyph Stinger) or Close Combat (Beak). Close Combat is the weakest at ≤20%. |
| Heft | 30% more max Phys Hit damage | Boss. GGG rec. Swap → **Dismember II** for maps (Flesh Chunks 168% on kill, +2/+3 chunks vs rare/unique). |
Other GGG rec: Vampirism (Vampiric Boost every 6 s), Sharpened Blades (Honed Edge: +10% gained as phys per stack, max 3, on Dismember), Culling Strike, Rapid Attacks II.

### Conduit of the Stormy Seas — granted (set 2)
CD 6 s · Conduit hit 10× · 30 s · Living Bolt 40% · **Brinerot Arc 187%, 5 projectiles, chains 5, CD 0.15 s** · damage dealt by the thrown weapon. Supports apply to Living Conduit / Bolt / Arc too (poe2db "Supported By" lists all 4).
| Support | Text | Why |
|---|---|---|
| Elemental Penetration | Penetrate 30% Elemental Res | Arcs are 100% lightning. (Lightning Pen was merged into this in 1.0.) |
| Prolonged Electrocution | 25% more Electrocution duration; Electrocuted targets gain 1 Jolt/s up to 6; Jolts persist after | Storm Lord makes Arc hits build Electrocute. Jolt = more lightning taken. `unverified: Jolt magnitude not shown` |
| Chain I/II | more Chains | Maps only. Useless on a lone boss. |
| 2 open | — | Fill at launch: any "more lightning / more attack damage" support that lists Brinerot Arc. |

### Charged Slash — filler, clear, Arc feeder (set 1)
**In-game tooltip (user screenshot, 2026-12-11):** 10 mana · attack time 0.59 s · "Slash in front of you, dealing Shocking Hits and firing Lightning Projectiles **if used from Ready Stance**."
→ No projectiles outside Ready Stance. Brinerot Arcs from projectiles need Ready Stance; after Lab 2, Lightning Strikes triggers Arcs from the Strike itself (vaal.tools tags it Strike, `unverified` in game). How to enter Ready Stance with this skill: not known (datamine "Readied Spin" hints at holding the key).
203%, Strike, 75% phys → lightning, projectiles 187% chain 3, 325% more Shock chance. T1 (vaal.tools).
GGG rec: Lightning Attunement, Chain I/II, Innervate, Elemental Armament II, Living Lightning I/II, Magnified Area II, Fork, Static Shocks, Rapid Attacks II, Close Combat II, Rage III, Culling Strike II.
Pick: **Chain II, Innervate, Static Shocks, Rapid Attacks II, Living Lightning II**. No Brutality here (75% conversion).
Static Shocks now also works on Electrocute (patch notes, support section). Innervate: lightning buff on Shock/Electrocute kills (granted-skills §3; patch notes say it needs Killing Blows). Storm Lord feeds both.

### Rending Dash — Frenzy on kill + cull (set 1)
**In-game tooltip (user screenshot, 2026-12-11, gem level 2):** 39 mana · attack time 0.81 s · **cooldown 9.60 s** · "Dash through a target, inflicting extra harm to enemies with Wind Blades or Blood Loss and Culling enemies with low enough Life. **Grants a Frenzy Charge on kill.**"
→ Frenzy only on a kill. On a healthy boss it gives nothing. Datamine "1 / 2 / 3 by rarity" is probably the on-kill amount (`unverified`). Datamine CD 4.1 s vs in-game 9.6 s at gem level 2: check at higher gem level.
Boss Frenzy now = Combat Frenzy (Electrocute, ~1 per 6.1 s) + Savagery 20% + add kills + cull. Fix if too slow: Defensive Styles → Bait and Switch (Frenzy on Deflect), 4 ascendancy points (`notes/master-at-arms-nodes.md`).
Old datamine line: CD 4.1 s · 217% · consumes target's Blood Loss · grants Frenzy 1 / 2 / 3 (normal-magic / rare / unique).
GGG rec: Magnified Area I, Opening Move, Dismember I, Momentum, Second Wind I-III, Sharpened Blades, Close Combat I, Cooldown Recovery I/II, Dismember II, Rapid Attacks II, Life Leech III, Charge Profusion II.
Pick: **Charge Profusion II, Second Wind (more uses), Cooldown Recovery II, Close Combat I, Dismember I**.
Charge Profusion I text: 30% chance to grant an additional Charge (II not pulled).

### Sniper's Mark — boss Frenzy without parry (added 2026-12-11)
poe2db /us/Snipers_Mark: Mark · T7 · CD 6.00 s · 33-79 mana · gem L7 needs char 22, 41 Dex · mark lasts 8 s, 1 target.
"The next Critical Hit the target receives Activates the Mark, Consuming it to deal extra damage and grant you a Frenzy Charge" · normal/magic 1, **rare 2, unique 3** (1.0.0 change, version history on poe2db).
Why: in-game Rending Dash = Frenzy on kill only (see above), and the user can't parry on single target. 3 Frenzy per 6 s on a boss = full 9-Strike Eviscerate every mark.
Supports: Charge Profusion I (GGG rec), Prolonged Duration I (more time to land a crit), Efficiency I.
Risk: needs a crit on the marked target. No crit nodes in the tree yet. `unverified`: how fast it pops at base crit.
**User in-game report (2026-12-11):** Sniper's Mark works and fixes boss Frenzy.
**Backup Frenzy (user found, 2026-12-11):** a 2H sword base that grants a parry skill. Parry → Engage (consumes Parried → 1-3 Frenzy, datamine) or Bloodied Blade Blood Stance. Base name not logged yet. Use only if Sniper's Mark stops being enough.

**Ready Stance (user, 2026-12-11):** holding Bloodied Blade gives Ready Stance (in-game tooltip: "Holding down the Skill places you in Ready Stance, or Blood Stance if it Consumed Parried or expended a Frenzy Charge"). That enables Charged Slash projectiles.

### Combat Frenzy — 30 Spirit (persistent)
Frenzy Charge when you Freeze, **Electrocute** or Pin, max once per 6.1 s at L20 (poe2db). Storm Lord → Arc lightning builds Electrocute → free Frenzy.
Supports (GGG rec): **Charge Profusion I/II**, Vitality I/II.

### Intimidate — warcry, optional boss opener
CD 8 s, empowers 1 attack per 10 enemy Power (max 50), empowered attacks Trigger 145% shockwave. Ruin: Warcries Empower an additional Attack.

### Spirit (expected 100 from quests, Redux limits)
90 of 100 (Redux, 2026-12-12):

| Skill | Spirit | Why |
|---|---|---|
| Combat Frenzy | 30 | Electrocute gives Frenzy. |
| Herald of Thunder | 30 (poe2db) | Killing a Shocked enemy with an attack makes your next 2-3 attack hits release bolts. Arcs shock. |
| Herald of Ash | 30 (Redux, pre-1.0 data) | Overkill → ignite explosion: pack clear. Swap it for Intimidate support or a meta gem if something better shows up. |

## In-game tooltips (user screenshots, 2026-12-11) — beat the datamine above
| Skill / item | In-game text that matters | Changes |
|---|---|---|
| Rending Dash (L5→6) | CD 4.90 → 4.80 s · 86 → 93% · 90% attack speed · "Can be used in Ready Stance without breaking the stance." · "Each enemy killed by this dash grants a Frenzy Charge": normal/magic 1, rare 2, unique 3 · Culling Strike · Blood Loss consumed 35 → 36% | Rarity Frenzy is on kill. CD drops with gem level (9.60 s at the earlier low-level screenshot). Keeps Ready Stance → Charged Slash projectiles still fire after a dash. |
| Engage (L4) | 15 mana · 79% · "Consumes Parried on Hit to grant 1 Frenzy Charge" · usable while using other skills (interrupt) | 1 Frenzy per parry, not 1-3 (datamine). Backup boss Frenzy. |
| Flourished Longsword (user's rare: Honed … of the Boxer) | 2H · 57-81 phys · 5% crit · 1.20 APS · req L33, 39 Str, 29 Dex · **Grants Skill: Parry** · adds 12-21 phys · 45% stun buildup | Parry source for Engage. Use in set 1 if it's the best sword, so Parry is always there. |
| Bloodied Blade (L6-7) | Hold → Ready Stance, or Blood Stance if it consumed Parried or expended a Frenzy Charge · user 2026-12-11: one Charged Slash ends Ready Stance (one projectile volley per stance) | User's Ready Stance key. **User tested 2026-12-11: it does consume Frenzy.** Fix: hold it right after Eviscerate (Eviscerate consumes all Frenzy → 0 left to eat). After Lab 2, Lightning Strikes makes Ready Stance optional if Charged Slash is a Strike (vaal.tools tags say yes, in-game not checked). |
| Charged Slash (L9) | **Sword, Melee, Strike, Projectile, AoE, Lightning** · 12 mana · 119% · base: 15% more attack speed, 75% phys → lightning, 325% more Shock chance · Readied Spin: 138%, 40% less attack speed, Cannot Shock · Projectiles: 109%, 100% → lightning, 5 projectiles, chains 3, Cannot Shock · quality: chains +0-2 | Strike confirmed → after Lab 2, Lightning Strikes gives Arcs from the plain slash: drop Bloodied Blade, and the plain slash keeps Shocking (Herald of Thunder, Static Shocks). Ready Stance only before Lab 2. Chain II only helps the projectile version. |
| Eviscerate (L11) | Sword, Melee, Strike, AoE, Physical, Conditional · 40 mana · 140% attack speed · **142%** · req L41, 41 Str, 41 Dex · requires 1 Frenzy, can't gain Frenzy during use · 3 Strikes per Frenzy, 480% more attack speed · kills add Strikes: normal 1, magic 2, rare/unique 3 · zone 6 m, +10% per killing blow up to 100% · 5% more damage per previous Strike | Matches datamine text. Mana 40 at L11 (datamine 85 was L20). |
| Sand Scour (L6) | "Consumes a Frenzy Charge if possible" · interrupt · hold → Ready Stance | Eats Frenzy → skip. |
| Echoing Strikes (L9) | Spell · CD 11.20 s · "Consume all Frenzy Charges" · 1 afterimage + 1 per Frenzy | Fights Eviscerate for Frenzy → skip from 41. **Bridge for char 31-40** (user is 32 on 2026-12-11, no Frenzy spender yet): Sniper's Mark → 3 Frenzy → Echoing Strikes → Charged Slash (a Strike). Afterimage damage not in the tooltip (`unverified`). |
| Gladiator's Prowess (L9) | Requires Dual Swords | Not for a 2H build → skip. |
| Blade Conduit (L9) | Attack · AoE, Lightning, Duration, Nova · CD 6.00 s · 65% attack speed · **219%** · 100% phys → lightning · 3 m nova + Shocked Ground 4 s | Not Strike / Projectile → no Arcs. Idea `unverified`: Shocked Ground + Coursing Energy (5 pts, "Lightning Damage from Hits against enemies on Shocked Ground Contributes to Electrocution Buildup") → more Combat Frenzy. |

User's swords (2026-12-11, user: "my swords are fine"): Chimeric Beak (Rippled Longsword) 47-99 phys, 8-12 fire, 1-39 lightning, 8% crit, 1.41 APS · Glyph Stinger (Ritual Sword) 50-95 phys, 8-12 fire, 2-20 lightning, 6.15% crit, 1.20 APS, 5.22% phys leeched as mana.

## PIVOT 2026-12-11: boss damage = Charged Slash + Conduit
User in-game test (lvl 45): Conduit + Charged Slash combo **53k** vs one 3-Frenzy Eviscerate **19k** (same boss; unit as the user reported it). Even with Heavy Swing + 20% quality (~×1.6 → ~30k) Eviscerate loses. Eviscerate = pack clear only (kills add Strikes, zone grows). Keep the 3 × 10% lightning nodes (they scale Slash + Arcs). Frenzy on bosses: test Echoing Strikes before Charged Slash (in-game L9: 1 afterimage + 1 per Frenzy; do afterimages fire through the Conduit? `unverified`). Next: Charged Slash supports + set 2 (Conduit) weapon set points for the Arcs.

## Weapon set points are NOT extra points (user in-game report, 2026-12-11)
A weapon set point is one of your normal passive points, marked as a weapon set point: it buys one node in set 1 AND one node in set 2. User has 12 at lvl 45 (24 near endgame). So set 1's total budget = your normal points, nothing more. Weapon set points only let set 2 differ from set 1. **Every plan here that treats weapon set points as free extras (P1 "main 108 + 30 per set", the 12-point plan below) overcounts.** Redux's "24 per set" is the same mistake.

## Single-target fix (2026-12-11, live char in Redux: lvl 45, Saw Blade 2H, 0 weapon set points spent)
**Revised after the weapon set correction:** best fixes cost no points. (1) Close Combat → Heavy Swing, keep Brutality II: (130 + 42 Brutality phys) × 1.35 + 5 = 237 vs 177 × 1.2 = 212 → **×1.12**. (2) Eviscerate 20% quality: 9 → 12 Strikes, **×1.42**. (3) Gem lvl 12 at char 46 (152%), lvl 13 at 52 (162%). Tree notables below now cost ~14 real points refunded from the main tree for about ×1.25 on top: low value per point.
Tree is fine for Eviscerate: 155% inc 2H damage (9 × 10% + Overwhelm 25% + Singular Purpose 40%), 45% melee, ~47% attack. Only 30% lightning is Slash-only. Problem = few Strikes per use.
Strike sum = 142% × (N + 0.05 × N(N−1)/2), N = Strikes (Eviscerate in-game text). Now N = 9 → 10.8.
| Fix | Source | Effect |
|---|---|---|
| Fervour (+1 max Frenzy), 18 weapon set 1 pts | Redux node_path_cost | N 9 → 12: 15.3 / 10.8 = **×1.42** |
| Eviscerate 20% quality: +1 Strike per Frenzy | poe2db quality line "(0—1)", breakpoint `unverified` | N 12 → 16: 22 / 10.8 = **×2.04** (with Fervour) |
| Heavy Swing over Close Combat | poe2db | ×1.35 / ×1.2 = ×1.125 |
| The Frenzied Bear, +4 pts after Fervour (shares path) | Redux | +25% inc on ~257% pool = ×1.07 |
| Exposed Wounds, 2 pts | Redux | armour break on ailing targets; Saw Blade rune +40% Fully Broken effect. `unverified` |
Weapon set 1 (24 pts in Redux): Fervour 18 + Frenzied Bear 4 + Exposed Wounds 2 = 24. **Dead: user has 12 weapon set points at lvl 45, not 24 (Redux wrong; user, 2026-12-11).**
**12-point version (current pick):** three "Skills that have consumed a Frenzy Charge Gain 15% of Damage as Extra <element>" notables, all on one trunk (Redux node_path_cost paths):
- Trunk 16484 → 18923 → 24922 → 34201 (4) in the main tree. User has 0 unspent (Redux import showed 56/60: wrong). Refund 4 leaves (tested with Redux dealloc, each frees only itself): Relentless 7721 (1: −90 armour, −20 life, −10 Str), Spreading Shocks 11578 + Shock Chance 4 (2: shock chance is dead with The Storm Lord, "Lightning damage from Hits does not Contribute to Shock Chance"), Thunderstruck 63585 (1). Keep the 3 × 10% lightning + Electrocute Buildup: they are the trunk of that line (removing 64352 frees 7).
- Weapon set 1: 20952, 23209, Lunaris' Despair 53835 (cold) = 3 · 23162, 38463, Solaris' Wrath 29530 (fire) = 3 · 37973, 49778, 47939, Viridi's Will 24344 (lightning) = 4 · Exposed Wounds 43383 + 37450 = 2 → 12.
- Hand math (Saw Blade avg 130 phys + 10 lightning = 140): +45% of 140 = 63 elemental → 203. Drop Brutality (it halves those 63): Heavy Swing + Heightened Charges + Close Combat. Phys 130 × 1.35 + 10 + 63 = 248 vs now (Brutality: 130 + 42 + 5 = 177) → **×1.40**, before Viridi's lightning gets the 30% lightning nodes. Viridi lightning also feeds The Storm Lord → Electrocute → Combat Frenzy.
- Plus 20% quality (12 Strikes) ×1.42 → ~×2.0. Gem lvl 12 at char 46: ×1.07.
Total: Fervour + Heavy Swing + Bear ≈ ×1.71; with quality ≈ ×2.46. Needs a 4th Frenzy source: Sniper's Mark gives 3 on unique; Combat Frenzy / Charge Profusion must add the 4th (`unverified`).
Supports (3 sockets, Saw Blade mostly phys): Heavy Swing + Brutality II (≈×1.26 here) + Heightened Charges. Drop Close Combat.
Later: Viridi's Will / Solaris' Wrath / Lunaris' Despair (each "consumed a Frenzy → gain 15% as extra" element, 7-10 pts). Clash with Brutality's 50% less elemental.

## Gameplay loop
**Boss, fixed 2026-12-11 (Eviscerate Strikes hit the Conduit, user in-game report):** Sniper's Mark → crit → 3 Frenzy → Eviscerate with **no Conduit out** → set 2, throw Conduit next to the boss → set 1, Charged Slash through it (projectiles = Arcs; after Lab 2 each Slash Strike in radius = Arc) → before the mark is back, set 2 + reuse Conduit to **recall** it (recall cooldown `unverified`) → repeat. Eviscerate loses its Arcs; the "Arcs during Eviscerate" hand-math row is dead unless the Conduit can sit outside the 6 m zone but still have you in its radius (`unverified`).
**Old boss loop (dead):** set 2 → Conduit on the boss (2 Conduits with Deadly Current) → set 1 → Rending Dash (3 Frenzy on unique) → [Intimidate] → Eviscerate (9 Strikes, each Strike in the Conduit radius triggers Arc) → Charged Slash until Dash is back. Recast Conduit every 6 s or when hit 10 times.
**Maps:** Charged Slash to open (projectiles through Conduit = Arcs, Ruin splash) → Rending Dash into a rare → Eviscerate chains through the pack (each kill adds Strikes, Dismember II chunks) → repeat. Conduit lasts 30 s: drop it in big rooms only.

## Leveling paths
### Path A: Act 1 → endgame
1. **Acts 1-2 (no ascendancy):** Charged Slash (T1) main. Engage (T1) for Frenzy practice: consumes Parried → 1-3 Frenzy. Supports: Chain I, Innervate, Rapid Attacks I on Charged Slash.
2. **Lab 1 → Brinerot:** Conduit on bosses, Charged Slash projectiles through it trigger Arcs.
3. **Rending Dash at T5 gem.** Frenzy battery from here.
4. **Lab 2 → Lightning Strikes + Storm Lord.** Strikes in Conduit radius trigger Arcs. Combat Frenzy at char level 26 (T8, needs 48 Dex).
5. **Char level 41 → Eviscerate.** Full loop online.
6. **Lab 3 → Manifold (Ruin / Bombardment).** Lab 4 → Deadly Current + Tsoatha.

### Path B: Act 4 → endgame (wing acts 1-3, then respec)
At Act 4 you should be past char level 41 (not sure: check). Respec straight to: set 1 sword with Eviscerate + Charged Slash + Rending Dash, set 2 thrown weapon with Conduit, Combat Frenzy. Labs in the order above.

## Crucial gear (only what the build needs)
- **2 big-base 2H swords** (set 1 + set 2/3). Thrown weapon's damage = Arc damage. Arc converts 100% phys → lightning, so a high-phys weapon works.
- **Thrown weapon flat lightning** only matters for Tsoatha (30% of thrown weapon's *lightning* damage added to your attacks). Pure-phys thrown weapon → Tsoatha does nothing → skip it.
- **+max Frenzy Charges** (tree or gear): Rending Dash gives 3 on uniques; extra Frenzy from Combat Frenzy is wasted at cap. `unverified: default max Frenzy in 1.0`.

## Hand math vs benchmarks — base gem %, no supports, single target, per 4.1 s cycle
**Correction (weapon sweep, `notes/weapon-sweep.md`):** a skill cooldown is normally per skill. If the 0.15 s Arc CD is shared, the 2nd Conduit does not double Arcs → realistic P1 ≈ 6,509 + 782 (Combat Frenzy) ≈ **7,300%**. The "2 Conduits" rows below are best case only. See `builds/storm-gunner.md` (P3) for a build that keeps Arcs at the cap.

**Correction:** my earlier quick total (~10,300%) counted a 374% Blade Conduit nova on Charged Slash. That is a different skill. Wrong. Fixed below.

Assumptions (all `unverified`): each Strike inside the radius triggers Arc, capped by its 0.15 s CD; 1 of 5 Arc projectiles hits a lone boss; weapon ≈ 1.3 APS.
| Piece | Math | % |
|---|---|---|
| Eviscerate, 3 Frenzy | 9 Strikes × 265% × (1 + 0.05 × avg 4 prior) = 265 × (9 + 0.05 × 36) | 2,862 |
| Arcs during Eviscerate | 1.3 × 1.4 × 5.8 ≈ 10.6 Strikes/s → 0.09 s each → CD 0.15 s caps it at ~6 Arcs × 187% | 1,122 |
| Charged Slash, ~2.7 s left | 1.3 × 1.15 ≈ 1.5/s → 4 uses × (203% + 187% one projectile) | 1,560 |
| Arcs from Charged Slash | 4 × 187% | 748 |
| Rending Dash | 1 × 217% | 217 |
| **Total, 1 Conduit** | | **6,509** |
| Deadly Current, 2 Conduits both trigger | + 1,122 + 748 | **8,379** |
| + Combat Frenzy (+1 Frenzy per 6.1 s ≈ +2 Strikes per cycle → 11 Strikes = 265 × 13.75 = 3,644) | + 782 | **9,161** |

Caveat: Arc % is of the **thrown weapon's** damage, Eviscerate % is of the sword's. Same base only if both weapons match.

| Benchmark | Number | Source | P1 vs it |
|---|---|---|---|
| Fubgun Concussive Trap, verified | ~5,900% burst (4 Freeze consumes × 1,471%) | poe2db numbers (Concussive 254% + Icy Blast 1,217%) | Beats it every 4.1 s, even with 1 Conduit. |
| Fubgun with 30 Darkness | ~9,400% burst | same + 60% more | 1 Conduit: no. 2 Conduits + Combat Frenzy: about even. With supports P1 pulls ahead (below). |
| Creator Cyclone (P4wnyhof) | 56% per hit (vaal.tools, nerfed from 78%) | vaal.tools | No contest on single target. Cyclone wins on lazy clear. |

Supports on Eviscerate alone (expected value): × 1.3 Brutality II × 1.2 Close Combat × ~1.2 Heft (1:2 dmg range, max +30% → mean 1.5 → 1.8) × 1.25 Heightened Charges = **× 2.34** → 2,862 → ~6,700% from Eviscerate alone. Fubgun's numbers above have no supports either, so compare base to base.

## Weak spots
- **Defense:** zero defensive ascendancy. Electrocute lockdown is the defense (target cannot act, 5 s, poe2db /Electrocution) — bosses likely resist or have a buildup cap. `unverified`
- **Setup tax:** Conduit is a set swap + throw every 6-30 s.
- **Frenzy-gated:** no Frenzy = no Eviscerate. Rending Dash 4.1 s CD is the clock.
- **Mana:** Eviscerate 85 mana per use + support cost multipliers (Heightened 115%, Perpetual 130%, Brutality 120%).

## Redux numbers — defense pass (2026-12-12)
Saved: `Documents/Path of Building (PoE2)/Builds/P1 Storm Eviscerate.xml` (local).
Built from the P3 file:
- Same defense core and placeholder gear (mid rolls, no uniques, no prices).
- Ascendancy changed to the P1 path above.
- Crossbow notables swapped for melee ones.
- Weapon: 2H sword placeholder.
- Main tree 108 (user ruling: 114 − 6).

DPS is **not measurable**: Redux still has no Eviscerate, Charged Slash, Rending Dash or Conduit. Hand math above stays the metric.

**Main tree notables:**

| Role | Notables |
|---|---|
| Damage | Overwhelm, Singular Purpose (2H), Armed to the Teeth, Brutal (melee), Guts and Glory, Prolonged Assault, Heavy Ammunition (projectile: Arc + Charged Slash) |
| Penetration (also for Arc) | Forces of Nature, Primal Sundering |
| Electrocute | Thunderstruck |
| Defense | Effortless Grace, Backup Plan, Relentless, Saqawal's Hide, Saqawal's Talon, Afterimage, Catlike Agility, Sturdy Metal, Defiance, Knight of Izaro |

**Defense numbers (Redux):**

| Stat | Value |
|---|---|
| Life | 3,932 |
| Armour / Evasion | 8,913 / 8,730 |
| Evade chance | 48% |
| Deflect chance | 21% |
| Physical damage reduction | 48% |
| Max hit: physical | **4,680** |
| Max hit: fire / cold / lightning | 14,550 |
| Max hit: chaos | 15,728 |
| Total EHP | 30,910 |

**Read:** same profile as P3. Melee stands in boss slams, so the low physical max hit hurts P1 more than it hurts P3.

**Weapon set plan (Redux can't allocate weapon set points, so this is a list for in-game).** Set 1 (sword, live set), 30 points:

| Pts | Notable | Text (Redux node_info) |
|---|---|---|
| 2 | Smash | 20% melee dmg, 40% more vs Heavy Stunned (Heft/stun synergy) |
| 3 | Heavy Weaponry | 15% melee dmg, +15 Str |
| 3 | Flash Storm | 30% shock chance, 15% lightning pen (Arc) |
| 5 | Lightning Rod | 30% chance lightning hits are Lucky (Arc) |
| 11 | Electrocution | Electrocuted enemies take 20% increased damage |
| 4 | Precision Salvo | 6% attack speed, 12% accuracy |
| 2 | leftover small nodes | — |

Set 2 (thrown weapon) gets the same lightning nodes (Flash Storm, Lightning Rod, Electrocution). That covers Arc whichever set's passives the game reads: set at throw time, or set while Arcs fire (`unverified`). Spend the rest on life / armour. Set 3 (boss sword, Conviction) copies set 1.

## Launch checklist (kill-switches first)
1. **Lightning Strikes: does each Eviscerate Strike count as "use a Strike"?** If only once per use, Arcs during Eviscerate drop to 1 → total −935% (−1,870% with 2 Conduits).
2. **Deadly Current: do both Conduits trigger on one Strike?** If not, use the 1-Conduit row.
3. **Eviscerate teleport:** does it stay inside the Conduit radius? Does it waste Strikes hitting the Conduit (it is hittable 10×)? → **YES, Strikes hit the Conduit** (user in-game report, 2026-12-11). Likely a big part of "Eviscerate not doing damage". Boss loop changed: Eviscerate with no Conduit out, Conduit only for the Charged Slash phase. Open: how many of 9 Strikes go to it, does it break, is recall on cooldown.
4. **Arc projectiles on a lone boss:** how many of 5 hit?
5. Max Frenzy Charges at base.
6. Storm Lord Electrocute buildup on bosses → Combat Frenzy uptime.
7. Bombardment mastery: applies to Arcs while in set 1?
8. Support sockets per gem in 1.0 (5 assumed).

## Open questions
- Physical max hit 4,680: find phys-as-elemental or more life % in 1.0 gear/tree.
- +max Frenzy Charges node: not in the tree yet. Check in game.
- Which weapon set's passives Arc uses (set 2 throw or set 1 live).

## Support picks (2026-12-12, char lvl 54 → max support tier 4)
Source: poe2db support pages, pulled 2026-12-12. Redux can't score Eviscerate / Charged Slash / Rending Dash / Conduit (not in its gem data), so this is hand math.

| Skill | Pick, in order | Why (poe2db numbers) |
|---|---|---|
| Eviscerate (3 base) | Heavy Swing · Heightened Charges · Brutality II · [4th] Close Combat I | 35% more melee phys · 25% chance charge benefits doubled: 12 → 24 Strikes, strike sum 15.3 → 37.8, expected ×1.37 · 30% gained as phys · 20% more within 1 m (Eviscerate teleports onto the target) |
| Conduit (Arcs, Bolts) | Elemental Armament II · Lightning Attunement · Cooldown Recovery II | 25% more elemental attack · 25% gained as lightning · 40% increased CDR: Arc CD 0.15 s → ~0.107 s = 6.7 → 9.3 Arcs/s cap `unverified: does it apply to the Arc trigger CD?` |
| Charged Slash | Lightning Attunement · Elemental Armament II · [3rd] Rapid Attacks II | Slash is 75% lightning after conversion · 20% increased attack speed = more Slashes = more Arc triggers |
| Rending Dash | Cooldown Recovery II | Frenzy source on bosses: 40% CDR → 3 Frenzy every ~2.9 s instead of 4.1 s. Charge Profusion useless: Dash already gives 3 on a Unique (max 3). |
| Sniper's Mark | Charge Profusion I · Mark for Death II (if mace set) | 30% chance extra charge · 40% increased Armour Break taken |
| Armour Breaker (mace) | Armour Demolisher II | 70% more Armour Break |
| Herald of Thunder | keep EA II + Elemental Focus; Deadly Herald (30% more, +20 Spirit) if Spirit allows | |

Avoid: Exploit Weakness (consumes Fully Broken Armour on the first Strike: kills the 25%/50% debuff for the other Strikes), Rapid Attacks on Eviscerate (Strike count, not speed, sets damage), Chain on boss skills (chains need other targets), Ancestral Call on Eviscerate (can't support skills with a usage condition: Eviscerate requires a Frenzy Charge, likely counts `unverified`), Overamplification (shocks reflect to you).

### Support check vs live gems (Redux, 2026-12-12, char lvl 54; enemy = Redux "Pinnacle" preset: 50% ele res, 8063 armour)
Redux now has 1.0 skills, but marks as "not calculated": Eviscerate's Strikes/Frenzy, Brutality II, Prolonged Electrocution's 25% duration, Dismember. Heightened Charges scores 0 there (doesn't model Strikes) → Eviscerate ranked by hand.
- **Eviscerate** (Heightened Charges, Heavy Swing, Brutality II): keep. Next if a 4th socket: Close Combat I (×1.2 if in range) or Chaos Attunement (20% gained as chaos; Brutality II only cuts elemental).
- **Conduit / Arc** (Elemental Penetration, Chain I, Prolonged Electrocution): Pen = **×1.60** in Redux (50% → 20% res). Chain I = **0** on a single target. → swap Chain I for **Elemental Armament II** (+25%, Redux +239 on 954). Prolonged Electrocution: Jolt not scored by Redux; test vs Lightning Attunement (+24%).
- **Charged Slash** (Innervate, EA II, Rapid Attacks II): Rapid Attacks II = ×1.2 (Redux). Innervate scores 0 (conditional). → swap Innervate for **Elemental Penetration** (Redux +278 on 509 = ×1.55 vs 50% res).
- **Rending Dash** (Dismember I, Second Wind I, CDR I): Second Wind I adds 0 average uses (twice the uses, 50% less recovery). → swap Second Wind I for anything; CDR I → **CDR II** (40%).
- **Herald** (EA II, Elemental Focus): Elemental Focus = "cannot inflict Elemental Ailments". Swap for Lightning Attunement (same size gain, keeps ailments).
- **Sand Scour**: consumes a Frenzy Charge if one is there → steals Eviscerate Strikes. Don't use it before Eviscerate on bosses.

## Live tune (Redux, 2026-12-12, lvl 54, enemy = Redux Pinnacle preset)
Applied in Redux (not saved to disk; checkpoint `tree-before-tune` restores the old tree).
Tree (69/69, same budget):
- Out: Spreading Shocks 11578 + Shock Chance 4 (dead: The Storm Lord says lightning hits don't contribute to Shock chance), Defiance 32354 (80% only on Low Life), Saqawal's Talon 62237.
- In: Locked On 56999 (25% increased Damage with Hits vs Rare/Unique, 15% accuracy) via 30829, 11855, 44014.
- Cost: armour 5332 → 4629, cold res −5, EHP 1624 → 1562 (−3.8%).
Gems: Conduit Chain I → Elemental Armament II · Charged Slash Innervate → Elemental Penetration · Rending Dash CDR I → CDR II (kept Second Wind: 2 Dashes = 2 back-to-back Eviscerates inside a 15 s armour-break window) · Herald Elemental Focus → Lightning Attunement.
Result (Redux CombinedDPS): **Arc 954 → 1320 (+38%)**, **Charged Slash 509 → 871 (+71%)**. Eviscerate not scored (Redux doesn't model Strikes); Locked On applies to it too.
Next with more points / weapon set points (both sets, same nodes): Flash Storm 12337 (6 pts: 15% + 6% lightning pen, +18.5% Arc) or Forces of Nature 3985 (5 pts: 15% ele pen for attacks, +18.8% Arc). Pick one: Elemental Penetration support already gives 30%, two pen sources overshoot 50% res.
Kept on purpose: Thunderstruck (electrocute loop with The Storm Lord), The Frenzied Bear (25% inc dmg after consuming Frenzy — Eviscerate keeps it up; Redux scores 0 as condition is off), Relentless (removing it drops 3 nodes and 1193 armour).

### Weapon set points plan (user: 12 unspent, 2026-12-12)
Redux spec 2 "PREVIEW main + weapon set pts (both sets)" = tuned main tree + these 12 as main nodes (Redux has no weapon set allocation tool; level was raised to 70 to place them, then set back to 54). Spec 1 = the real 69-point main tree.
In game: spend each point on the SAME node in set 1 and set 2 (covers Arcs whichever set's passives they read).
1. Flash Storm path, 6: Strength 17118 → Elemental Attack Damage 62510 → 56818 → 51336 → Lightning Penetration 53965 (6%) → **Flash Storm 12337** (15% lightning pen).
2. Attack Speed 97, Attack Speed 52442 (3% each; faster Slash = more Arc triggers).
3. Elemental Attack Damage 8697, 64140.
4. Attack Damage 59915, 13081.
Redux Arc CombinedDPS: 1320 → **2117 (+60%)** at lvl 54 (Flash Storm path alone +37%).

## Path to maps (2026-12-12, from lvl 54)
Redux specs: 1 = tuned main tree (69) · 2 = + 12 weapon set points · 3 = **MAP TARGET ~lvl 72** (95 pts total, main + weapon set). Level reset to 54 after building them.
Spec 3 adds, in order (after spec 2):
1. **Brinerot Ferocity** 9535 (4 pts): 4% attack speed, +8% lightning res, 30% of armour vs lightning.
2. **Mutewind Agility** 50239 (+2 pts, shares path): 3% move speed, +8% cold res, 30% of armour vs cold.
3. **Lightning Rod** 44566 (5 pts): 30% chance lightning hits are Lucky (Redux +10% Arc).
4. Saqawal's Talon 62237 back (+5% cold, 25% armour/evasion), Attack Damage 19223, Colossal Weapon 47363.
Redux at lvl 72: Arc 2487 CombinedDPS, EHP 2144 (vs 1843 for spec 2 at same lvl). Res after tree: cold +1, lightning −15 → still gear-gated for maps.

### Ascendancy (4 left)
- **Lab 3: Deadly Current + Passive Points.** Deadly Current: "Brinerot Arc Chains an additional time. Conduit of the Stormy Seas creates two Conduits" (notes/master-at-arms-nodes.md). Boss damage = Arcs (53k test) → 2 Conduits = 2× Arc cooldowns (0.15 s each) and 20 Conduit hits instead of 10. Biggest jump left. `unverified: both Conduits fire Arcs from one Slash`. Passive Points = +1 passive point and halfway to Manifold.
- **Lab 4: Manifold Master + Tsoatha's Blessing.** Manifold = free mastery per set (set 1 Ruin: Strikes Splash; set 2 Bombardment: +50% Projectile chain chance — `unverified` whether masteries need the matching weapon). Tsoatha = 30% of thrown weapon's lightning added to attacks (Grim Bane: 4-72 lightning → ~1-22 added).
- Skip Formative Years: Blackguard needs Slams, Pit Fighter leeches from phys only, Slumborn needs Heavy Stun.

### Mace in set 3: no (for now)
- Break → Eviscerate tested 35k vs 53k Slash + Conduit (user, 2026-12-11/12), before today's +38% Arc tune, +60% weapon set plan and Deadly Current.
- Fully Broken / Sundered only raise Physical damage taken; boss damage is lightning.
- Re-test only if Eviscerate becomes the boss skill again.

### Gems on the way
- lvl 55 (support tier 5): Close Combat II (30% more within 1 m) → Eviscerate.
- 4th support socket: Conduit + Lightning Attunement (Redux +24.5% Arc at lvl 65), Charged Slash + Lightning Attunement (+29.5%). Skip Ambrosia (eats 35% of mana flask charges per use) and Elemental Focus (no ailments → breaks The Storm Lord loop).
- Level skill gems with uncut gems as tiers unlock (Charged Slash 12, Eviscerate 13, Rending Dash 12, Herald 11).
- More Spirit later (Redux expects 100 by end of campaign) → Deadly Herald on Herald of Thunder (+20 Spirit, 30% more).

## Frenzy Charges for boss damage (2026-12-12)
Problem: Frenzy sits unused on bosses → **The Frenzied Bear (allocated) is off**: "25% increased Damage if you've consumed a Frenzy Charge in the past 8 seconds". Same size as Locked On's 25% (+10.7% Arc in Redux) → ~+10% when on `estimate`.
Fix: **Echoing Strikes** (Redux text: Spell, CD 9.00 s at L20, "Consume all Frenzy Charges to Empower your next Strike… afterimages… Echo the Strike", "1 afterimage, plus 1 additional afterimage per Frenzy Charge Consumed" — not calculated by Redux). poe2db (older): afterimages deal 50% less damage.
- Loop: Rending Dash (3 Frenzy on Unique) → Echoing Strikes → Charged Slash (4 afterimages ≈ 1 + 4 × 0.5 = 3 Slashes in one) → Slash spam → repeat.
- Cooldown Recovery II on Echoing Strikes: 9 s / 1.4 ≈ 6.4 s → under 8 s, Frenzied Bear never drops.
- Afterimage Strikes inside the Conduit radius may trigger Arcs too (`unverified`, Arc CD 0.15 s caps it).
- Spare Frenzy between Echoing casts (Dash refills every ~2.9 s): Eviscerate only if it beats the Slash time it costs — depends on whether 53k is DPS or total (still unknown).
- Slot: Echoing Strikes replaces Sand Scour (Sand Scour eats a Frenzy anyway).
- Skip Viridi's Will: only the skill that consumed the charge gains the lightning (= Echoing Strikes itself).
Redux note: the MCP tools have no weapon-set allocation (alloc_node is main tree only); specs 2/3 show weapon set nodes as main nodes.
**Update (user in-game report, 2026-12-12): Echoing Strikes tested — "sucks". Dropped. Eviscerate "getting better".** → Frenzy spender on bosses = Eviscerate. Loop: Rending Dash (3 Frenzy) → Eviscerate → Charged Slash until Dash is back (~2.9 s with CDR II; Second Wind stores 2 Dashes). Spending every ~3 s keeps The Frenzied Bear on 100% (25% increased damage for every skill, Arcs included). Eviscerate Strikes inside the Conduit radius also trigger Arcs (Lightning Strikes) but use up Conduit hits (10; 20 with Deadly Current) — recast Conduit more often.
**Correction (user, 2026-12-12): Rending Dash only gives Frenzy on kills** (Redux text: "Each enemy killed by this dash grants a Frenzy Charge"). No Frenzy from Dash on a boss. Boss Frenzy sources (Redux text):
- **Sniper's Mark**: CD 6 s, mark lasts 8 s, next Critical Hit activates it → Unique grants 3 Frenzy. Crit chance 5% (Redux, Arc) → with Slash + Arc hits a crit lands within a few seconds `estimate`.
- **Combat Frenzy**: Frenzy on Freeze/Electrocute/Pin, max once per 7.1 s (The Storm Lord makes lightning build Electrocute).
Boss loop: Sniper's Mark → crit → 3 Frenzy → Eviscerate → Slash; recast Mark on cooldown. ~1 Eviscerate per 6 s keeps Frenzied Bear (8 s) on.
Gem change: Sniper's Mark Charge Profusion I → **Cooldown Recovery II** (6 s → ~4.3 s; Profusion does nothing on a Unique, 3 = max Frenzy). Rending Dash keeps CDR II for clear (kills → Frenzy).

## Giant's Blood? (2026-12-12) — verdict: maybe, if Charged Slash is your main damage (corrected same day)
Node text (Redux, Giant's Blood 32349, path 9 points from the tuned tree): "You can wield Two-Handed Axes, Maces and Swords in one hand" / "Triple Attribute requirements of Martial Weapons" / "Inherent Life granted by Strength is halved".
Ascendancy reductions (Redux text): Manifold Master "Martial Weapons have 20% reduced Attribute Requirements"; Vaal Artefacts (1718) "30% reduced", but it costs 5 ascendancy points and only 4 are left after Lessons in War → can't have it with Deadly Current + Manifold.
Attribute math, Saw Blade 44 Str / 32 Dex (Redux item):
- ×3 = 132 / 96. You have 151 / 104 → already OK, no reduction needed.
- With Manifold: ×3 × 0.8 = 106 / 77. Vaal Artefacts adds nothing you need.
Redux test (level 63, tuned spec, second Saw Blade copy in Weapon 2, rolled back after):
| | 1 Saw Blade | 2 Saw Blades (Giant's Blood) |
|---|---|---|
| Life | 1348 | 1237 (path) → 1254 with 2nd blade's +17 Str |
| Brinerot Arc | 1320 | 1310 |
| Eviscerate (Strikes not calculated) | 1049 | 1038 |
| Charged Slash DPS (TotalDPS) | 1587 | **2203 (+39%)** |
- **Correction:** for Charged Slash, Redux "CombinedDPS" = average damage per hit (sidebar "Average Damage"), not DPS. TotalDPS = per hit × attacks per second = real DPS. Two blades = both hit, each with 30% less (skill text) → +39% DPS. The 2H damage nodes still apply (both are 2H swords).
- Readied Spin (Charged Slash from Ready Stance) "Performs 2 additional Hits while Dual Wielding (not calculated)" with 20% less damage → 3 × 0.8 = 2.4 hits per spin vs 1 `hand math` → bigger gain there, Redux misses it.
- Arc: flat (1310 vs 1320). Eviscerate: flat in Redux (Strikes not calculated).
- Cost: 9 points, −111 life at 63 (halved Str life), a second big 2H sword.
- Grim Bane is a **2H** sword (Flourished Longsword = Two Hand Sword base in Redux), not 1H → you already own a second 2H. Saw Blade + Grim Bane in set 1 = free test in game. What then throws the Conduit (set 2 empty?) is `unverified`.
Verdict: real gain if Slash does most of your damage. If Arcs do most of it, the 9 points go further on the map-target nodes (Brinerot Ferocity / Mutewind Agility, Lightning Rod).

## Two one-handers for Charged Slash? (2026-12-12) — verdict: Slash +12%, but Arc and Eviscerate lose
Fair test: level 60, matched crafted rares (same mods, mid rolls, ilvl 60, no runes), 69 points each (craft_rare + test spec, rolled back after).
- 2H tree = your tuned tree + Regalia Longsword.
- Dual tree = tuned tree with the 11 two-hand points (9× Two Handed Damage, Overwhelm, Singular Purpose) moved to: Impair 46696 + path (4), Coated Arms 44330 via 61281, 9217, 16538 (4), Reaving 10602 via 24871 (2), Dual Wielding Damage 65424 (1). Two Falchions.
- Only 1H / dual nodes added. Generic nodes (Flash Storm, Forces of Nature) scored higher, but they help the 2H tree the same, so left out.
| Redux DPS | 2H tree + 2H | Dual tree + 2× 1H |
|---|---|---|
| Charged Slash (TotalDPS) | 5056 | **5667 (+12%)** |
| Brinerot Arc | 4075 | 3423 (−16%) |
| Eviscerate (Strikes not calculated) | 4228 | 3114 (−26%) |
- Slash from Ready Stance: "Performs 2 additional Hits while Dual Wielding (not calculated)", 20% less damage → more gain on the spin, size unknown.
- Arc loses because the dual tree has less increased damage for it (212% vs 247% "MH Total Increased"); Redux scores Arc off the set-1 weapon. In game Arc is "dealt by your thrown weapon" (Grim Bane, 2H) → it would also lose the 2H nodes. Probably a similar loss `unverified`.
- Also lost: Saw Blade's Readied 25% AoE implicit and Fully Broken Armour rune.
Net: only worth it if Charged Slash does most of your damage. With Arcs + Eviscerate on bosses, a wash or worse, plus a respec and two new weapons.
Giant's Blood (above) gets dual Slash hits and keeps the 2H nodes: +39% Slash, Arc and Eviscerate flat.

## REWORK: no-Frenzy (2026-12-12)
User in-game: Eviscerate still weak, Echoing Strikes + Charged Slash weak → stop building around Frenzy. Core stays Charged Slash + Conduit Arcs (53k test).
Redux: spec 4 "REWORK no-Frenzy (69 pts)" + skill set 2 "REWORK no-Frenzy" (spec 1 + skill set "Default" = live character, untouched).
- Tree: The Frenzied Bear 34543 out (only works if a Frenzy was consumed) → Attack Damage 19223 in (+34 Arc in Redux).
- Weapon set points (12, still unspent): Flash Storm path 17118 → 62510 → 56818 → 51336 → 53965 → 12337, then 97, 52442, 8697, 64140, 59915, 13081 (plan above, Redux preview +60% Arc). Biggest gain of the rework.
- Gems off: Eviscerate, Combat Frenzy (frees 30 Spirit), Sniper's Mark (Redux −2.4% Arc; frees a gem group, Redux cap 9).
- Gem in: Earthrend test (Redux text: "Blades can be charged by Chaining Lightning beams", charged blades 43%, 100% → lightning, zap every 0.8 s, 3 targets, limit 10). Test: do Arcs charge the blades? If not, drop it.
  **User in-game report (2026-12-12): Earthrend + Conduit → "nothing happens". Dropped** (disabled in REWORK skill set).
- Kept: Conduit (EP / EA II / Prolonged Electrocution), Charged Slash (EP / EA II / Rapid Attacks II), Rending Dash (clear), Herald of Thunder, Sand Scour (Ready Stance), Shock and Awe.
- Freed 30 Spirit: Deadly Herald on Herald of Thunder (+20 Spirit, 30% more).
- Gear: no change. Res still cold −12 / lightning −23 → tree fix later (Brinerot Ferocity, Mutewind Agility in map plan).
- Ascendancy unchanged: Lab 3 Deadly Current + Passive Points, Lab 4 Manifold Master + Tsoatha's Blessing.
