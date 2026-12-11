# Weapon sweep — Master at Arms, non-sword weapons (2026-12-12)

Why: P1/P2 only looked at the 23 new sword skills. This checks mace, quarterstaff, spear, crossbow, bow against the ascendancy engine.
Source: poe2db skill list (/us/Skill_Gems) + individual gem pages, L20, 2026-12-12. Most of these skills are early-access skills carried into 1.0 with patch changes (poe2db version history).

## The engine fact that decides everything
- **Brinerot Arc: CD 0.15 s → max ~6.7 Arcs per second.** 187% of the thrown weapon, 5 projectiles, chain 5 (granted-skills §1).
- Arcs trigger two ways: **Strikes inside the Conduit radius** (needs Lightning Strikes) or **projectiles that pass through the Conduit** (base skill text, no notable needed).
- So Arc damage is capped by the cooldown, not by the main skill. **The best partner is whatever keeps Arcs at the cap all the time.**
- P1 (Eviscerate) hits the cap only during its ~1 s burst. Charged Slash filler runs ~1.5 triggers/s, a quarter of the cap.
- **Correction to P1:** a skill cooldown is normally per skill, not per object. If the Arc CD is shared, Deadly Current's 2nd Conduit does **not** double Arcs. `unverified`, but treat P1's "2 Conduits" rows as best case only.

## Verdict per weapon
| Weapon | Best candidates (L20) | Feeds Arcs? | Verdict |
|---|---|---|---|
| **Crossbow** | **Rapid Shot** T5: 550% attack speed, 94% per bolt, 100-bolt clip, 60% phys → fire, "can be used instantly in any set" | Yes. ~8.8 bolts/s at 1.6 APS > 6.7 cap. Projectiles through the Conduit, from range. | **Winner. New P3.** Pinpoint mastery is the crossbow mastery and all 3 lines fit (CDR, less move penalty, ignite). |
| Bow | Lightning Arrow T1: 250%, beams to 4 more enemies (chaining lightning). Tornado Shot, Rain of Arrows. | Partly. ~1-1.5 arrows/s per use; needs extra projectiles to cap. | Second choice. Bombardment mastery fits. Lower trigger rate than Rapid Shot. |
| Spear | Lightning Spear T3: 343% + 5 bolts 234%, Frenzy split ×3. Rapid Assault T5: 6 stabs 78% + final 312%, spearhead explosion 546%. | Lightning Spear ~1/s: low. Rapid Assault: 6 Strikes per use ≈ 3.6 Strikes/s with Lightning Strikes. | The real melee/range hybrid, but neither half caps Arcs. Behind P1 and P3. |
| Quarterstaff | Flicker Strike T13: 327%, +2 Strikes per Power Charge. Falling Thunder T1: slam 437% + 3 projectiles per Power Charge. | Flicker: Strikes, bursty like Eviscerate. | Flicker ≈ Eviscerate but 654% per charge vs Eviscerate's 795% + ramp, and MaA has Frenzy tools (Rending Dash), not Power. **Eviscerate wins.** |
| Mace | Slams (1.0: Earthquake/Sunder/Earthshatter now 100% attack speed). Pairs with Redblade (Forge Eruption 326%, sphere slammed 6× per cast) or Blackguard (slam-triggered blades 94%, CD 0.5 s). | Slams are not Strikes; no projectiles → no Arcs. | Forge caps at 6 eruptions per cast (~1,956%) + Flares. Weaker than the Arc cap. **Skip.** |

## Why Mutewind (cold) is not the projectile answer
Tempest copies projectiles + Ice Burst 326%, no Ice Burst CD listed. But "Tempests destroyed by Projectiles" (Avalanche text) shows projectiles **use up** Tempest durability (10). So ~10 Ice Bursts per 6 s ≈ 3,260%. Conduit text says projectiles "pass through"; no destruction wording. `unverified`, but Brinerot looks uncapped by durability, Mutewind looks capped.

## Kill-switch for P3 (check first at launch)
**Do projectiles passing through the Conduit use up its 10 hits?** If yes: max 10 Arcs per cast (CD 6 s, 5 s with Pinpoint) → P3 drops hard. If no: P3 is the strongest build we have.
