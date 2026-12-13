# Stag Stampede (Primal Strikes spear + Conduit)
Status: **dead for bossing** (user in-game tests 2026-12-12: only ~1 stag hits a boss, Final Strike fires no Arc). Possible map-clear skill only.
Core loop: Brinerot Conduit gives Shock → Primal Strikes' first two hits on a Shocked enemy conjure Wildwood spirits → Final Strike (twice, from Pronged Spear) consumes Shock, applies Exposure, releases the stampede → every Strike in the Conduit radius also fires a Brinerot Arc.

Theory source: `notes/build-theories-v2.md` §1. This doc is the Redux build of that idea, at L72, measured against the user's current Charged Slash + Conduit setup.

## Ascendancy (8 pts)
| Lab | Take | Note |
|---|---|---|
| 1 | Attack Speed → **Lessons in War: Brinerot** | Conduit of the Stormy Seas. Already owned. |
| 2 | **Lightning Strikes**, **The Storm Lord** | Already owned. **The Storm Lord is a problem here**, see Weak spots. |
| 3 | Passive Points → **Manifold Master** | 3rd weapon set (user ruling: 30 pts per set). |
| 4 | **Deadly Current**, **Tsoatha's Blessing** | Same as storm-eviscerate. Tsoatha: +30% of the thrown weapon's lightning as added attack damage (`notes/master-at-arms-nodes.md` l.69). Small with Grim Bane (~1–22). |

The Storm Lord text (`notes/master-at-arms-nodes.md` l.72, Redux notCounted): "Lightning damage from Hits does not Contribute to Shock Chance … Targets you Electrocute are Shocked."
Primal Strikes never shocks by itself (`build-theories-v2.md` §1, poe2db). So with The Storm Lord, **the only Shock source is Electrocute**. Without it, Arcs shock normally. Ascendancy respec cost: not sure.

## Weapon sets / masteries
| Set | Weapon | Job |
|---|---|---|
| 1 | **Pronged Spear** (L72 base). Implicit: "Grants Skill: Spear Throw / **Final Strikes can be performed twice in succession**" (Redux item text) | Primal Strikes. Same line as the Conviction mastery, so no mastery slot is needed for the double Final. |
| 2 | Grim Bane (2H sword, current) | Throw it as the Conduit, then swap back to set 1. The Conduit "Cannot Attack with thrown weapon until recalled" (granted-skills §1), so don't throw the spear. |
| 3 | later (Manifold Master) | Free. Helix Spear ("Physical Damage with Hits is Lucky") is an option. Phys is only ~16% of the hit, so it's a weak pick `unverified`. |

## Skill set (Redux skill set 4 "STAG Primal L72", gems L17)
- **Primal Strikes** (main): Lightning Attunement, Concentrated Area, Elemental Armament II, Rapid Attacks II.
  - Tested and dropped: Elemental Penetration (+9 only: pen already clamps resistance at 0, Redux).
  - Excluded: Hit and Run (needs 10 m of movement before each use).
- **Conduit of the Stormy Seas**: Elemental Penetration, Elemental Armament II, Prolonged Electrocution, Lightning Attunement (unchanged from the current build).
- Unchanged: Herald of Thunder, Sniper's Mark, Rending Dash, Shock and Awe, Parry.
- Off: Charged Slash, Sand Scour.

Open question (closed 2026-12-13): the same support gem can sit in several skills: the account sync shows Elemental Armament II in 4 skills. See `live-slash-conduit-l77.md`.

## Tree (Redux spec 5 "STAG tree L72 (95 pts)")
Copy of spec 3 "MAP TARGET ~lvl 72", with these changes:
- **Out (2H only):** 52392, 25513, 9164, 14997 (plus its dependents 32561, 47856, 51825), 30123, 34210, Frenzied Bear 34543.
- **In (one-hand: spears count as one-handed):** Coated Arms 44330, Impair 46696, Reaving 10602 (2 pts), One Handed Damage 17316 (via 34201, 24922).
- **Kept:** Brinerot Ferocity, Mutewind Agility, Flash Storm, both Lightning Penetration nodes.
- 95/95 points.

## Test gear (Redux item set 3 "STAG spear L72")
Only the weapon changes; everything else is the user's current gear. Crafted to match the baseline 2H sword's mod tiers:
- **Spear:** Pronged Spear ilvl 72, 145% increased Physical, Adds 26–45 Physical, Adds 5–132 Lightning, 24% Attack Speed, +51 Accuracy, +29 Dex.
- **Baseline sword:** Lithe Blade ilvl 72, 145%, Adds 34–58 Physical, Adds 7–183 Lightning, 24% AS, +51 Accuracy, +29 Str.

## Redux numbers (L72, Pinnacle boss, enemy Shocked config ON, same config both)
| Build | Skill | Per hit | Rate | Redux DPS |
|---|---|---|---|---|
| Baseline (spec 3 / items 2 / skills 3) | Charged Slash | 9,534 | 2.38/s | **22,719** |
| Baseline | Brinerot Arc | 9,858 | — | (17,299 at the weapon's 1.75/s: wrong rate) |
| Stag (spec 5 / items 3 / skills 4) | Primal Strikes, Normal Strikes only | 9,177 | 2.23/s | 20,438 |
| Stag | Brinerot Arc | 6,051 | — | (14,522: wrong rate) |

Shock off (baseline): Slash 18,932, Arc 8,215 per hit.

What Redux misses:
- **Arc rate.** Redux uses the weapon attack rate. In game: one Arc per Strike in the Conduit (cooldown 0.165 s).
- **Primal Spirits and Final Strike.** Redux can only show "Normal Strikes" (no tool to switch the skill's stat set).
- **Stampede, Pronged double Final, Conduit Shock uptime, The Storm Lord.**
- Config has every quest reward off (Spirit 1, low resistances). This hits both builds the same; the DPS comparison is fair, but absolute numbers are a bit low.

**Redux trap found:** the live skill set runs Charged Slash on weapon set 2. With Grim Bane in the swap slot, Slash read 6,042 (wrong weapon). To fix it, the Lithe Blade was put in "Weapon 1 Swap" of item set 2 too.

## Hand math
Skill ratios (Primal L20 text in Redux; poe2db for the stampede):
- Final Strike: 312%, 60% converted to lightning, 35% less attack speed → **≈1.33× a normal hit = 12,178**.
- Spirit: 434%, 100% lightning → **≈2.07× a normal hit = 18,951**.
  - Lightning is worth more than phys here: phys is cut by armour (×0.83), lightning sits at 0 resistance (×1.2 with Exposure, pen and shock).
  - Assumes spirits get the same modifiers as the player hit. `unverified`
- Cycle: 2 normals (0.448 s each) + 2 Finals (0.69 s each) = **2.28 s**. 4 Strikes → 4 Arcs.
- Per cycle without the stampede: 2×9,177 + 2×18,951 + 2×12,178 + 4×6,051 = **104,815**.
- Stampede: N spirits × 18,951. Total spirits 7 and "+50% final" are poe2db datamine only. `unverified`

| Spirits in the stampede that hit | No +50% | With +50% |
|---|---|---|
| 0 | 46.0k | 46.0k |
| 2 | 62.7k | 71.0k |
| 4 | **79.3k** | 96.0k |
| 7 | 104.3k | 133.4k |

**Baseline:** Slash 22,719 + Arc 9,858 × 2.38 Strikes/s = **46.2k** (shock on), 38.5k (shock off).

**No Shock on the target:** no spirits, no stampede. Stag = (2×9,177 + 2×12,178 + 4×6,051) / 1.2 / 2.28 ≈ **24.5k**, vs baseline **38.5k**.

## Verdict
- **Shock up and the stampede connects:** about 1.4–2.9× the current build. 4 of 7 spirits, no bonus = **~1.7×**.
- **Stampede misses:** ties the current build.
- **No Shock:** loses badly (~0.64×).
- Everything hangs on Shock uptime, and **The Storm Lord makes that worse** (Arcs can't shock, only Electrocute can).

## Why it might be strong
- Final Strike Exposure: −50% resistance in-skill. Redux shows −25 vs a Pinnacle boss (curse effect halved).
- Spirits are fully lightning: the best type for this tree.
- Pronged Spear's implicit gives the double Final with no mastery cost.
- Arcs still trigger on every Strike.

## Weak spots
- **Shock dependency + The Storm Lord** (above). Biggest risk.
- **Arc damage drops 39%** (6,051 vs 9,858): the spear is a 1H base with lower flat damage.
- **Melee, stand-still combo:** 2.28 s per cycle and the boss must be Shocked when the first two hits land.
- **Clear:** not measured. Primal Strikes is a single-target combo skill; packs rely on spirits and Arcs. `unverified`
- **Respec:** 10 nodes on the tree, plus a new spear (crafted test spear = like-for-like with the current sword tier).
- **Defence:** same as the current build (the tree swap only touches damage nodes).

## Open questions / in-game tests
1. Do the first two Primal hits conjure spirits when the target is Shocked only through The Storm Lord's Electrocute?
2. How many of the 7 stampede spirits hit a single boss? Does the +50% final exist (poe2db hidden stat)?
3. Does the 2nd Final Strike (Pronged) also release a stampede, or only the first (Shock already consumed)?
4. Is Final Strike Exposure −50% reduced on bosses in game the way Redux halves it?
5. Ascendancy respec cost for The Storm Lord.
6. Can the same support gem go in two skills?

## In-game test results (user in-game report, 2026-12-12)
| # | Test | Result |
|---|---|---|
| 1 | Spirits/stampede with only The Storm Lord's Shock | **Yes.** Stampede came out hitting the boss inside the Conduit. |
| 2 | Shock uptime | Electrocute buildup on the boss ~95% of the time; full Electrocute ~20–40%. Real Shock uptime unknown: the first two strikes "refresh Shock duration", so it may run above the Electrocute uptime. |
| 3 | Stags that hit one boss | **~1.** Stags spread out (charge 8.6 m long, 1.8 m wide). Built for AoE clear. No known support to bunch them up (`unverified`). |
| 4 | Stampede with no Shock | **No.** |
| 5 | Arcs per Primal hit | First two strikes yes, **Final Strike no**. So 2 Arcs per cycle, not 4. |
| 6 | Gem text | In-game, gem level 12: normal 169%, Final 211%, Spirits 266%. Same text as Redux. Redux L20 = 250/434/312. No stag count or "+50%" line in game. |
| 7 | Same support in two skills | Not sure (not settled). |
| 8 | 2nd Final Strike stampede | Not sure (needs Pronged Spear / Conviction). |
| 9 | Exposure on bosses | Not tested. |
| 10 | Storm Lord respec cost | User: price is fine. |

### Hand math redone with the results
- 1 stag in the stampede, 2 Arcs per cycle, cycle 2.28 s, same Redux hits (normal 9,177, Final 12,178, Arc 6,051).
- Spirit: 18,951 using the L20 ratio (434/250). Using the in-game L12 ratio (266/169): 17,189. The Redux gem is L17, so the real value sits between.
- Boss Shocked: (2×9,177 + 2×12,178 + 2×18,951 + 1×18,951 + 2×6,051) / 2.28 = **49.0k** (46.7k with the L12 ratio).
- Boss not Shocked: (2×9,177 + 2×12,178 + 2×6,051) / 1.2 / 2.28 = **20.1k**.

| Shock uptime | Stag | Current (Slash + Arcs) |
|---|---|---|
| 30% | 28.8k | 40.8k |
| 60% | 37.5k | 43.1k |
| 95% | 47.6k | 45.8k |

Current build per uptime p = p × 46.2k + (1−p) × 38.5k.

**Verdict:** even with Shock almost always up, Stag only ties the current build on a boss. At realistic uptime it loses 15–30%. The stampede is a clear tool, not a boss tool. Stag is dead as a boss build; the earlier "~1.7×" assumed 4 stags hit and 4 Arcs per cycle, and both were wrong.
