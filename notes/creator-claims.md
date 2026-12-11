# Creator claims — Master at Arms (filtered)

Sources: `notes/creators/` (zizaran, p4wnhof, dreamcore, magefist). All are launch-day first reactions from the reveal images, with no play testing.
Filter (CLAUDE.md rule 5): only claims that affect **branch choice**, **mastery/weapon choice**, **"broken" combos**, or where **creators disagree**.
Checked 2026-12-11 against `patch-notes/1.0.0.md`, `notes/master-at-arms-nodes.md`, `notes/granted-skills.md`, poe2db, poe2wiki, Redux.

Verdicts: **TRUE** (checked against a higher source) · **LIKELY** (parts verified, rest logical) · **UNVERIFIED** (no source yet) · **DOUBTFUL** (sources point against) · **FALSE**

## Point budget (Redux, tree 1_0) — needed to judge every claim
- 8 ascendancy points (Redux `ascMax: 8`).
- Formative Years = 2. **Defensive Styles and Traditions of Combat both path through Formative Years** (Redux `node_path_cost`: 57008 and 34566 both via 30726). Defensive = 4, Traditions = 4, both = 6.
- Lessons in War = 2, then +1 per element notable.
- Manifold Master = 2 (path node "Passive Points" gives +1 main tree point).

## Branch choice
| # | Claim | Creator | Verdict | Source |
|---|---|---|---|---|
| 1 | Brinerot (lightning) is the standout; Lightning Strikes plays like Static Strike | zizaran 01:44 | UNVERIFIED | Node text TRUE (nodes file, Brinerot). Conduit skill text NOT FOUND (granted-skills §1). **Consensus pick → crowded.** |
| 2 | You can probably take all 4 element notables, maybe from more than one element | zizaran 02:01 | Partly FALSE | Other elements: FALSE, poe2wiki "Taking one will lock you out of the other passives" (wiki, not in-game). All 4 in one element: costs 6 of 8 points (Redux), leaving only Formative Years. |
| 3 | Storm Lord: everything around you is shocked + electrocuted and can't act | p4wnhof 08:15 | LIKELY | Storm Lord text TRUE (nodes file). Electrocution = target cannot perform any action, 5 s (poe2db /Electrocution). Buildup speed unknown. |
| 4 | Storm Lord's shock comes from the ascendancy, so it bypasses "cannot shock" skills (Elemental Sundering, Shock-chain supports) | dreamcore 13:00 | UNVERIFIED | Wording-only guess, creator says unconfirmed. Related: Electrocute support lost "cannot inflict Shock" (patch l.2396); Shock-requiring supports now work on Electrocute (l.2252). |
| 5 | Forge of the Molten One is probably better than free splash (Ruin) | magefist 07:15 | UNVERIFIED | Not either/or: different nodes, both fit (Lessons 2 + Manifold 2). No skill numbers exist. |
| 6 | Heat Mirage echo deals full damage (unlike Echoing Strikes) | zizaran 03:20 | UNVERIFIED | Echoing Strikes "50% less damage with Afterimages" TRUE (poe2db). Mirage penalty unknown, Forge text NOT FOUND. |
| 7 | Thrown weapon can be any non-Talisman martial melee weapon, not spear-only | zizaran 03:57 | **TRUE (datamine)** | All 3 Lessons skills: "Requires: Any non-Talisman Melee Martial Weapon" (poe2db, granted-skills §1). |
| 8 | Max one element on the thrown weapon with the Aldur runes → Molten Offering etc. adds 30% of it to attacks from your other set | dreamcore 11:04 | LIKELY (fire) | Passion of Aldur TRUE: converts Cold+Lightning mods to Fire (poe2db). "+30% of thrown weapon's X damage" TRUE (nodes file). Cold/lightning versions of the rune: not checked. "Only while lodged" / works after set swap: UNVERIFIED. |
| 9 | Myriad Flurry is the slam version; Avalanche is the projectile version | p4wnhof 10:18 | LIKELY | Node text (nodes file): Myriad "no longer copy Projectiles"; Avalanche triggers when projectiles destroy Tempests. Both can be taken. |
| 10 | One with Winter: consume Freeze extra times for big Freeze-consume hits | p4wnhof 10:39 | TRUE (mechanic) | Patch l.1080: Rare 2 / Unique 3 consumes by default, so +1 → 3 / 4. Crescent/Lunar Quarterstaff implicit has the same stat (l.2944); stacking UNVERIFIED. Transcript damage number not usable. |

## Mastery / weapon choice
| # | Claim | Creator | Verdict | Source |
|---|---|---|---|---|
| 11 | Ruin (Strikes splash) + Cyclone = clear solved | dreamcore 02:27, p4wnhof 04:18 | TRUE (mechanic) | Cyclone has the **Strike** tag (poe2db). Ruin text (nodes file). **Consensus → crowded.** |
| 12 | Pinpoint's less move-speed penalty makes Cyclone faster | zizaran 09:48, p4wnhof 06:29 | UNVERIFIED | Cyclone channels "moving forward" (poe2db). Whether it has the penalty this stat reduces: unknown. |
| 13 | One mastery per weapon set, and it only works while that set is out | dreamcore 01:42 | Half TRUE | "One … free for each weapon set" (poe2wiki). Only-active-on-its-set: UNVERIFIED. |
| 14 | Manifold Master gives 30 weapon set points per set | dreamcore 01:04, zizaran 08:21 | **USER RULING 2026-12-11** (not in-game: game not out yet) | Ruling: 6 regular passive points convert → 30 per weapon set, **all 3 sets**; main tree −6. Matches node text + poe2wiki ("converts 6 regular passives"). **Redux gap:** shows 30 but does NOT remove the 6 main tree points; tracks only sets 1+2. Verify at launch. |
| 15 | Masteries are weapon-themed (Malice = daggers, etc.) | p4wnhof 04:32 | TRUE + new find | Mastery lines **copy weapon implicits**: Conviction = Forked Spear (l.3042) + Bladed Spear (l.3046) implicits; Ruin Glory = Jade Club implicit (l.3088). No node text requires the weapon (nodes file). |
| 16 | Vaal Artefacts fire-leech fits fire builds (Oro's Sacrifice) | magefist 06:55 | TRUE (text) | Vaal Artefacts text (nodes file). |

## "Broken" combos
| # | Claim | Creator | Verdict | Source |
|---|---|---|---|---|
| 17 | Blood of the Arena makes every phys hit Bleed, so Bloodied Blade always gives Blood Stance with no parry | p4wnhof 01:12 | **DOUBTFUL (datamine)** | Datamined text: "Your Physical Hits cause **Blood Loss**" — no Bleeding (poe2db /Blood_of_the_Arena). Bloodied Blade needs "inflicted **Bleeding**" (poe2db). |
| 18 | Bait and Switch gives a free Frenzy charge every few seconds, so you skip parry for stances | p4wnhof 03:12 | LIKELY | Node text TRUE (Redux). Bloodied Blade: consuming Frenzy → explosion on every target → inflicts Bleeding → Blood Stance. Sand Scour: Frenzy consumed → Sand Stance (both poe2db). Length of "Recently": not checked. **Better route than #17.** |
| 19 | Blood of the Arena + Herald of Blood = every phys kill explodes, clear solved | dreamcore 06:53 | LIKELY | Herald explodes kills "with Blood Loss" (poe2db). Blood of the Arena → Blood Loss (creator reading). 1.0 Herald: no corpse destroy, +Bleed magnitude, +20% phys (patch l.2050, l.1272). poe2db Herald page is stale. **Consensus-ish (3 creators hype Blood of the Arena).** |
| 20 | Blackguard blades = Earthrend Buried Blades, so leap slam then Blade Plunge to explode them all | p4wnhof 02:07 | **LIKELY (datamine)** + catch | Blackguard hidden stat `is buried blade stat set`, Type includes **BuriedBlade** (poe2db). Blade Plunge explodes "All Buried Blades". **Catch: Blade Plunge requires a Single Two Hand Sword** → set swap. |
| 21 | Blackguard blades + lightning branch = charged blades firing chain lightning | zizaran 07:08 | **LIKELY (datamine)** | Living Bolt and Brinerot Arc both carry `is source of chaining lightning damage`; Blackguard blades "charged with Chaining Lightning beams" (poe2db). Hidden-stat match, not tooltip proof. |
| 22 | Abundance ≈ 1.5× life all the time; reserve a sliver of life to dodge "80% less while on Full Life" | dreamcore 09:12 | UNVERIFIED | Node text TRUE (Redux). Overflow cap not found. Don't use the 1.5×. |
| 23 | Karui Artefacts + Blood Magic / life costs = big added phys | p4wnhof 12:23 | TRUE (text) | Karui text (nodes file). Scale unknown. |

## Where creators disagree
- **Best pick:** zizaran → Brinerot / lightning strike. dreamcore → Blood of the Arena is "the main node". p4wnhof → Blood of the Arena / Blackguard (no element pick). magefist → Forge (fire) + Vaal + Abundance.
- **Blood of the Arena numbers:** killing-blow leech 30% (zizaran) vs 32% (dreamcore). Captions; check in game.
- **Element notables:** zizaran assumes multi-pick; wiki says choosing one element locks the others.
- **Manifold points:** settled by user ruling, see #14.

## Crowded / expensive (consensus)
Ruin + Cyclone · Blood of the Arena (+ Herald of Blood) · Brinerot lightning.

## To check in game at launch
1. 6 granted skills: datamined 2026-12-12 (granted-skills §1). Confirm tooltips + Blood of the Arena Spirit cost.
2. Manifold Master: 30 per set (all 3) + main tree −6 — user ruling, confirm.
3. Do Blackguard blades count as Buried Blades for Blade Plunge?
4. Does Blood of the Arena inflict Bleeding or only Blood Loss?
5. Do Brinerot Arcs charge Blackguard blades?
