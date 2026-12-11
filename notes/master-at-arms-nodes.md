# Master at Arms (Duelist) — Ascendancy Nodes

Source: PoB Redux output, 2026-12-11. 36 nodes: 28 notables, 8 small. Start node has no stats.
**PoB does not calculate** the 3 choose-one notables, Warband nodes, or Traditions of Combat.
Total ascendancy points: assumed 8 — **confirm in game / Redux.**

## Tree layout and costs
Cost = ascendancy points to reach the node from an empty tree, counting every node on the way.

### Branch 1 — Weapons
- Passive Points (1) → **Manifold Master (2)**
- Manifold Master → each Weapon Mastery (3)

### Branch 2 — Elements
- Attack Speed (1) → **Lessons in War (2)**
- Lessons in War → 16 notables (3 each): the 12 element notables + 4 Warband nodes

### Branch 3 — Defense / culture
- Armour and Evasion (1) → **Formative Years (2)**
- Armour and Evasion (3) → **Defensive Styles (4)**
- Attack Damage (3) → **Traditions of Combat (4)** → Maraketh / Vaal / Karui Artefacts (5 each)

## Choose-one notables (not calculated by PoB)
- **Lessons in War**
  - Redblade → Skill: Forge of the Molten One
  - Mutewind → Skill: Tempest of the Snowy Peaks
  - Brinerot → Skill: Conduit of the Stormy Seas
- **Formative Years**
  - Blackguard Training → Skill: Blades of the Blackguard
  - Pit Fighter → Skill: Blood of the Arena
  - Slumborn Cunning → Skill: Sand of the Dunes
- **Defensive Styles**
  - Restraint: Prevent 0.5% of Life Loss from Hits per Rage, up to 50%, then lose that much Life over 4 seconds; 30% less effect of Rage.
  - Abundance: Life Leech can Overflow maximum Life; 80% less Life Leeched while on Full Life.
  - Bait and Switch: Deflect Hits you take if you haven't Deflected Recently; Deflecting grants a Frenzy Charge if you haven't Deflected Recently.

## Other notables
- **Traditions of Combat**: Choose a culture from which to learn and unlock passive benefits.
- **Warband: Introduction / Training / Fighting / Mastery** (4 nodes): Select a Warband to reveal new Passive Skills.
- **Manifold Master**: Gain an additional Weapon Set. Select 1 free Weapon Mastery for each Weapon Set. Martial Weapons have 20% reduced Attribute Requirements. 6 Passive Skill Points become Weapon Set Skill Points.

## Weapon Masteries
Weapon link is from the node icon only. No node text requires that weapon to be equipped. **Verify in game.**

| Mastery | Icon weapon | Text |
|---|---|---|
| Ruin | Mace | Strikes deal Splash Damage. Generate 1 Glory when you kill an enemy. Warcries Empower an additional Attack. |
| Consideration | Quarterstaff | +15% to Block chance. 10% increased Spirit. Fissures Branch an additional time. |
| Pinpoint | Crossbow | 20% more Ignite duration. 20% increased Cooldown Recovery Rate. 20% less Movement Speed Penalty from using Skills while moving. |
| Conviction | Spear | 20% of Blood Loss on enemies Leeched as Life on Killing Blow. Physical Damage with Hits is Lucky. Final Strikes can be performed twice in succession. |
| Bombardment | Bow | Repeatable Attacks have 20% chance to Repeat an additional time. Projectiles have 50% additional chance to Chain. Targets can be affected by +1 of your Poisons at the same time. |
| Malice | Dagger | Hits with Empowered Attacks Impale. Ambushing Hits inflict Corrupted Blood equal to 30% of Damage. +5 to Maximum Darkness. |
| Determination | Sword | Intimidate enemies in your Presence on kill. Parried Debuff lasts +1 second. Your Strikes are Vampirically Boosted once every 6 seconds. |

## Element notables (off Lessons in War)
### Redblade (fire)
- **Molten Offering**: Gain added Fire Attack damage equal to 30% of thrown weapon's Fire damage.
- **Forged in Pain**: Molten Eruptions grant Redblade-Forged on Hit.
- **Heat Mirage**: Consuming Redblade-Forged causes a Forged Mirage to Echo the Strike.
- **From the Ashes**: Ignites you inflict spread to other Enemies that stay within 1.5 metres for 0.5 seconds.

### Mutewind (cold)
- **Mountain's Favour**: Gain added Cold Attack damage equal to 30% of thrown weapon's Cold damage.
- **Avalanche**: Tempests destroyed by Projectiles Trigger Icy Slam under enemies within their radius.
- **Myriad Flurry**: Create 3 Tempests with 40% less Durability. Tempests no longer copy Projectiles.
- **One with Winter**: Freeze you inflict can be Consumed +1 times before being removed.

### Brinerot (lightning)
- **Tsoatha's Blessing**: Gain added Lightning Attack damage equal to 30% of thrown weapon's Lightning damage.
- **Deadly Current**: Brinerot Arc Chains an additional time. Conduit of the Stormy Seas creates two Conduits.
- **Lightning Strikes**: Conduit of the Stormy Seas also Triggers Brinerot Arc when you use a Strike within its radius.
- **The Storm Lord**: Lightning damage from Hits does not Contribute to Shock Chance. Lightning damage from Hits Contributes to Electrocution Buildup. Targets you Electrocute are Shocked.

## Small nodes
- Passive Points: Grants 1 Passive Skill Point.
- Attack Speed: 4% increased Attack Speed.
- Attack Damage: 15% increased Attack Damage.
- Armour and Evasion (×2): 15% increased Armour and Evasion Rating.
- Maraketh Artefacts: Cold Damage from Hits also Contributes to Flammability and Ignite Magnitudes. Hits from your Sand Disks inflict 1 Wind Blade. 15% increased Strength.
- Vaal Artefacts: 10% chance to Aggravate Bleeding on targets you Hit with Attacks. Martial Weapons have 30% reduced Attribute Requirements. Life Leech recovers based on your Fire damage as well as Physical damage.
- Karui Artefacts: +200 to maximum Life. Attacks gain added Physical damage equal to 15% of their Life Cost. Using a Mana Flask grants Guard equal to 100% of Flask's recovery amount for 4 seconds.

## Open questions
- [x] Total ascendancy points: **8** (Redux `ascMax: 8`, 2026-12-11)
- [ ] Text of the 6 granted skills (Forge, Tempest, Conduit, Blades, Blood, Sand) — not on poe2db / patch notes / Redux yet. See `granted-skills.md`.
- [ ] What Warband and Traditions of Combat reveal in game
- [~] Can you take element notables from a branch you didn't pick? — **No** per poe2wiki ("Taking one will lock you out of the other passives"). Wiki, not in-game: confirm.
- [ ] Do Weapon Masteries need that weapon equipped? — node text doesn't say so. Mastery lines copy weapon implicits (see `creator-claims.md` #15).
- [~] Manifold Master: masteries free? — **Yes**, one free per weapon set per poe2wiki.
- [~] Manifold Master weapon set points: **user ruling 2026-12-11** (game not out yet; verify at launch) — converts 6 regular passive points into weapon set points → 30 per set, **all 3 sets**, main tree −6. **Redux does not subtract the 6 from the main tree** and only tracks sets 1 and 2: with Manifold allocated, Redux main tree budget is 6 too high. Correct by hand.
- [x] Path: Defensive Styles and Traditions of Combat both route **through Formative Years** (Redux `node_path_cost`). Both = 6 points.
