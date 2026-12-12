# Breaker Eviscerate (3 weapon sets: mace breaks, sword kills, thrower for Conduit)
Status: testing — **user in-game report 2026-12-12: Eviscerate 35k on an armour-broken boss vs 19k unbroken (×1.84).** **Correction (user, same day): the 35k already had 20% quality + Heavy Swing + Brutality II + Heightened Charges.** So no ×1.59 left to add. Break alone = 35 / (19 × 1.12 × 1.42) ≈ **×1.16** if the 19k had no quality, or 35 / (19 × 1.12) ≈ ×1.64 if it did. Open: did the 19k test have quality? Was Sunder used? Below 53k Slash + Conduit either way: Slash + Conduit stays boss damage.
Core loop: 2H mace Armour Breaker → Fully Broken Armour → Sunder → Sundered Armour → swap to sword → Rending Dash → Eviscerate into a target taking +50% phys.
Ascendancy (8 pts): have Lessons in War → Brinerot, Lightning Strikes, The Storm Lord, Attack Speed (4). Lab 3: Passive Points → Manifold Master (2). Lab 4: Deadly Current (1) + Tsoatha's Blessing (1).
Weapon sets / masteries: set 1 Saw Blade 2H sword (Conviction) / set 2 2H mace (Ruin) / set 3 thrown weapon for the Conduit (Bombardment).
Main skills: Eviscerate (set 1), Armour Breaker + Sunder (set 2), Conduit of the Stormy Seas (set 3), Charged Slash + Rending Dash (set 1).

## Why it might be strong
Eviscerate is 100% physical (tags: Physical). Armour break buffs physical hits only.
- **Fully Broken Armour**: "negates all Armour, and causes increased Physical damage taken from Hits" (poe2db /us/Fully_Broken_Armour). 25% increased phys taken (`patch-notes/1.0.0.md:1070`). Duration 15 s (`:1068`).
- **Sundered Armour**: additional 25% increased phys taken (`:1072`, poe2db /us/Sunder). Only on targets already Fully Broken. Same duration as FBA, refreshes it (poe2db /us/Sundered_Armour, `:1684`). "Modifiers to Fully Broken Armour also apply to Sundered Armour."
- FBA + Sundered = 50% increased phys taken → **×1.5** on Eviscerate (×1.45/1.20 = ×1.21 if Shock's increased damage taken is also on the boss and adds with it; Shock number not checked for 1.0).
- Saw Blade rune: "Bonded: 40% increased effect of Fully Broken Armour" → 1 + 0.5 × 1.4 = **×1.7** if it works. `unverified`: (a) what "Bonded" needs, (b) the rune is on the sword but the mace inflicts the debuff, so it may not count.
- Armour negated: extra, unknown size (boss armour values not checked). This could be the hidden reason Eviscerate tested low (19k).

## Skills (poe2db, pulled 2026-12-12)
| Skill | Data |
|---|---|
| Armour Breaker | Strike, T3, 1H/2H mace. 181% @ L20. "Hits Break (11—4918) Armour" (L1-20, steep). Knocks back. Quality: breaks 0-20% more armour. Attack speed 100% + 0.15 s added (`:1844`). |
| Sunder | Slam, Payoff, T9, req lvl 31, 1H/2H mace. Wave 653%, shockwave 265% @ L20. "Inflicts Sundered Armour on hitting Fully Armour Broken targets, causing 25% additional increased Physical damage taken." Cannot break armour itself. 100% speed + 0.7 s added (`:1872`). |
| Boneshatter | Strike, T1. 312% strike, 724% shockwave @ L20. Heavy Stuns Primed targets (Crushing Blow), shockwave 50% more from Uniques, 3 Endurance on Unique. Cannot cause stun buildup itself. |
| Mark for Death II (support) | Marked enemies take 40% increased Armour Break (`:2502`). Goes on Sniper's Mark (already used). |
| Cruel Methods 42981 | Break 40% increased Armour, 15% inc phys. 5 pts from live tree (Redux node_path_cost). Put it in set 2 weapon set points only. |

## Heavy stun: verdict
No heavy stun payoff touches Eviscerate. In-tree payoffs found: Rolling Slam 2nd slam 50% more vs heavy stunned, Perfect Strike quality 30% more, Skewer Weakness 16%, Hammer of the Gods Glory. None scale Eviscerate.
Heavy stun = a free window (boss "cannot act", poe2db /us/Heavy_Stun), not a multiplier. Phys and player melee each give 50% more heavy stun buildup (same page), so Eviscerate already builds stun.
Boneshatter is optional: add it only if gem slots allow.
Formative Years skipped: Blackguard blades trigger on Slams only (Sunder yes, Armour Breaker/Boneshatter are Strikes). Slumborn Sand Disk 58% @ L20 is weak. Deadly Current (2 Conduits) is worth more.

## Boss loop (after Lab 3)
1. Set 2: Armour Breaker until the boss's armour bar shows Fully Broken.
2. Sunder once → Sundered (+25%), timer back to 15 s.
3. Set 1: Rending Dash (3 Frenzy on Unique) → Eviscerate. **No Conduit out yet**: Eviscerate Strikes hit the Conduit (user in-game report, 2026-12-11).
4. Set 3: throw Conduit → set 1 Charged Slash until Frenzy is back.
5. Sunder again before 15 s runs out (refresh). Repeat.
The Conduit combo barely gains from the break: Charged Slash converts 75% to lightning, and Arcs are 100% lightning. Armour break buffs Eviscerate and the 25% phys left on Slash.

## Weak spots
- Setup tax: 2 swaps + several mace hits before damage. Unknown how many Armour Breaker hits a boss needs (boss armour not known, break at gem L12 not pulled).
- Eviscerate and Conduit fight each other (Strikes hit the Conduit), so you can't run both at once.
- Gem/support slots: 2-3 more skill gems.
- Armour Breaker knocks back: annoying on packs.

## Hand math
Basis: 19k Eviscerate (user in-game test, 2026-12-11; unit unknown: DPS or total).

| Step | Mult | Running |
|---|---|---|
| Start | — | 19k |
| FBA + Sundered | ×1.5 | 28.5k |
| Heavy Swing over Close Combat (single-target doc) | ×1.12 | 32k |
| 20% quality (9 → 12 Strikes) | ×1.42 | 45k |
| Rune 40% FBA effect, if it carries | ×1.13 (1.7/1.5) | 51k |
| Armour negated | ? | ? |

Beats 53k only if armour removal is big or the rune works. Test before committing.

## Open questions
- How many Armour Breaker hits fully break a boss at gem L12?
- Does the Saw Blade "40% increased effect of FBA" apply when the mace inflicts it? What does "Bonded" need?
- Does Eviscerate teleport-target the Conduit?
- Do masteries need the matching weapon (Conviction on a sword)?

## Test now (no Lab 3 needed)
Put a 2H mace in set 2 in place of the thrower for one boss. Armour Breaker until Fully Broken → Sunder → swap → Rending Dash → Eviscerate. Compare against 19k (same unit). If it's above 30k before quality and Heavy Swing, armour was eating damage → this build is live.
