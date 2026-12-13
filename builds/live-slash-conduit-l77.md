# Live build — Charged Slash + Conduit (level 77 review)
Status: viable (live character, synced from account into Redux 2026-12-13)
**WARNING (user, 2026-12-13): the weapon set roles and the thrown weapon below are my guesses, and the user says they are wrong. Every per-set number and recommendation here is suspect until redone with the real layout.**
Core loop: set 2 (Carrion Razor) Charged Slash on bosses + Buried Blades; Lightning Strikes fires a Brinerot Arc on each Strike near the Conduit.
Ascendancy (6/8 used): Attack Speed → Lessons in War (Brinerot) → Lightning Strikes, Tsoatha's Blessing; Passive Points → Manifold Master. 2 points open.
Weapon sets / masteries: set 1 Golem Edge (maps, Ruin) / set 2 Carrion Razor (bosses, Malice) / set 3 daggers + Shroud (move, Pinpoint)
Main skills: Charged Slash L17 q20, Conduit of the Stormy Seas L17 (Brinerot Arc), Rain of Steel + Earthrend (Buried Blades), Intimidate, Bloodied Blade (Ready Stance + Rage), Berserk, War Banner, Herald of Ash.

## Redux facts (2026-12-13)
- Redux stores set 3 (`<WeaponSet3>` in the XML, 20 nodes) but never applies it. Tested: removing Sand in the Eyes changed nothing; removing Giantslayer (set 1) cost 436 DPS.
- No tool switches the active weapon set. Set 2 numbers come from a sim: spec 6 "SIM set2 ST (ws2 nodes moved to main)" + item set 4 "SIM set2 ST (Carrion in main hand)". Set 1 and set 3 nodes are removed from it.
- Account sync shows the same support in several skills (Elemental Armament II ×4, Rapid Attacks II ×3, Magnified Area I ×2, Galvanising Blades II ×2, Cooldown Recovery II ×2). This came from the live character, so duplicate supports do work in 1.0 (account sync, 2026-12-13). Closes the open question in `stag-stampede.md`.
- Life 1,758, armour 3,553, chaos res 0, lightning res 69%. Phys max hit 2,061 (Redux, set 1).

## Boss sim (set 2), config
Pinnacle boss, enemy Shocked, Intimidated, Lightning Exposure, 5 Buried Blades in presence. Rage noted per row.

| Change | Slash | Arc | Full DPS (Redux) | Source |
|---|---|---|---|---|
| Live gems, Rage 0 | 13,250 | 9,237 (weapon rate) | 23,365 | Redux |
| Ancestral Call II → Lightning Attunement | 16,410 | — | 26,525 | Redux |
| Elemental Penetration → Close Combat II | 19,248 | — | 29,363 | Redux (assumes close range) |
| Conduit: Cooldown Recovery II → Elemental Armament II | — | 11,546 | 31,696 | Redux |
| Rage 25 | | | 44,873 | Redux |
| Rage 50 (max) | | | 58,097 | Redux |
| Giantslayer path into set 2 (4 pts), Rage 25 | | | 52,024 (+7,150) | Redux |
| Same tree, live gems, Rage 25 | | | 38,383 | Redux |

- Ancestral Call II alone is worth 315 DPS on one target (Redux). Elemental Penetration alone is worth 143.
- Elemental Focus on Slash means Slash cannot Shock (gem text). Shock on bosses must come from the Arcs.
- Each Rage point ≈ +529 Full DPS (≈1.7%). Berserk: "Grants 55% increased Rage effect"; Bladekeeper 2% per blade. Max Rage 50 (Redux).
- Ripping Blade, Heavy Blade, For Battle (set 2) = 0 DPS on a boss (all need kills).

## Hand math (Redux skips these)
- Retreat III: "35% more Projectile Damage if you have Damaged an Enemy with a Melee Hit Recently (not calculated)". Brinerot Arc "Fires 5 Projectiles" → Arc ×1.35.
- Galvanising Blades II: "4% more Melee damage … per Supported Buried Blade within 2 metres, up to 5 (not calculated)" → Slash up to ×1.20 when standing in blades.
- Arc rate: Redux uses the weapon rate (1.575/s); Lightning Strikes fires one per Strike (Slash 1.8125/s). Arc cooldown 0.15 s.
- Swapped gems, Rage 0: Arc 7,331 per hit (11,546 / 1.575) × 1.8125 × 1.35 = 17.9k. Slash 19.2k (×1.2 in blades = 23.1k). Total ≈ 37–41k vs live ≈ 27.6k (13,250 + 9,237/1.575 × 1.8125 × 1.35).

## Jewels (2 sockets empty)
suggest_unique_jewels (Rage 25): Megalomaniac +13.7k Full DPS; Heart of the Well +8.8k; Grand Spectrum (Ruby) ×2 +129 life; Against the Darkness life/res. Prices not checked.

## Open questions
- Deadly Current ("Conduit of the Stormy Seas creates two Conduits"): does Lightning Strikes fire one Arc per Conduit? `unverified`, test in game.
- Rage in a boss fight: what number does the bar sit at?
- Is the boss Shocked most of the time with only the Arcs shocking?
- Conduit uptime without Cooldown Recovery II (Conduit "can be Hit up to 10 times", cooldown 6 s).
- Tsoatha's Blessing: which thrown weapon counts, and does it stay after a set swap? `unverified`.
