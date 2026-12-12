# Master at Arms — granted skills + new 1.0 gems

Pulled 2026-12-11; granted skills updated 2026-12-12 from poe2db datamine.

**Status key**
- `in-game` — full gem page on poe2db (levels, costs, requirements) + listed as new/changed in `patch-notes/1.0.0.md`.
- `datamine-only` — poe2db has it from game files but no live confirmation.
- `NOT FOUND` — no poe2db page, no patch note text, not in Redux gem data. Only source is creators reading GGG's reveal images.
- `unverified` — lead only. **Numbers marked unverified are NOT usable** (CLAUDE.md rule 5).

---

## 1. The 6 granted skills — status: `datamine-only` (poe2db, pulled 2026-12-12, game not live yet)

poe2db pages appeared overnight. Text below is copied from poe2db (stat lines; hidden internal stats skipped unless they matter). **Redux still has none of these skills** — PoB can't calculate any of them.
Redux (tree 1_0) node → skill mapping: Lessons in War (635) Redblade/Mutewind/Brinerot · Formative Years (30726) Blackguard Training/Pit Fighter/Slumborn Cunning.

Shared by all 3 Lessons in War skills: **Requires Any non-Talisman Melee Martial Weapon** · Cooldown 6 s · "Cannot Attack with thrown weapon until recalled" · "Reusing this Skill recalls your weapon" · damage "is dealt by your thrown weapon" · level 1-20 (req level 1-90).

### Conduit of the Stormy Seas (Brinerot) — poe2db /us/Conduit_of_the_Stormy_Seas
Attack · Trigger, Melee, Projectile, AoE, Lightning, Duration, Chaining
> Charge your weapon and hurl it at the target location, creating an electrified Conduit. Striking the Conduit Triggers Living Conduits to emerge and fire lightning bolts at enemies. Projectiles that pass through the Conduit cause it to Trigger deadly Brinerot Arcs. Reusing this Skill recalls your weapon.
- Conduit can be Hit up to 10 times (quality +0-4) · duration 30 s (hidden stat `base skill effect duration [30000]`)
- **Living Conduit:** Cooldown 0.20 s (5 uses) · Limit 8 · duration 30 s · disperse after 3 Bolts
- **Living Bolt:** Cooldown 0.25 s · Attack Speed 25% of base · Attack Damage 15-40% of base (L1-20) · Chains 3 · 100% Phys → Lightning · `is source of chaining lightning damage`
- **Brinerot Arc:** Cooldown 0.15 s · Attack Damage 60-187% of base (L1-20) · Fires 5 Projectiles · Chains 5 · 100% Phys → Lightning · `is source of chaining lightning damage`
- No mana cost listed.

### Forge of the Molten One (Redblade) — poe2db /us/Forge_of_the_Molten_One
Attack · Trigger, AoE, Fire, Duration · Cost 14-98 Mana
> Superheat your weapon and hurl it at the target location, encapsulating it in a molten sphere. Standing near the sphere periodically grants you Redblade-Forged, which is Consumed by your Strikes to unleash a fiery flare. Slams that hit the sphere cause an eruption of lava. Reusing this Skill recalls your weapon.
- Molten Sphere can be Slammed up to 6 times (quality +0-4) · sphere duration 10 s
- Gain Redblade-Forged every 0.6 s while within 3 m of the sphere · Redblade-Forged causes Strikes to Trigger a Flare
- **Flare:** Attack Damage 45-163% of base · 100% Phys → Fire · length 5 m · dual wield: both weapons hit separately, 30% less damage
- **Eruption:** Cooldown 0.10 s · Attack Damage 90-326% of base · 100% Phys → Fire · radius 3.2 m · same dual wield rule

### Tempest of the Snowy Peaks (Mutewind) — poe2db /us/Tempest_of_the_Snowy_Peaks
Attack · Trigger, Melee, AoE, Cold, Duration
> Coat your weapon in frost and hurl it at the target location, enveloping it in an icy Tempest. Projectiles that touch the Tempest are copied and Trigger a burst of ice at the end of their flight. Slamming the Tempest Triggers bursts of ice under nearby enemies. Reusing this Skill recalls your weapon.
- Tempest can be Hit up to 10 times · Slamming counts as 2 Hits · Icy Slam targets enemies within 4 m (second stat set says 3 m — not sure which applies) · duration 10 s
- Quality: Copied Projectiles gain added Cold equal to 0-10% of thrown weapon's damage
- **Ice Burst:** Attack Damage 90-326% of base · 100% Phys → Cold · radius 1 m · same dual wield rule
- No mana cost listed.

### Blades of the Blackguard (Blackguard Training) — poe2db /us/Blades_of_the_Blackguard
Attack · Trigger, Melee, Sustained, Duration · Cost 0 · Cooldown 0.50 s (5 uses) · Attack Damage 30-94% of base · Requires Any Martial Weapon, Unarmed
> Your Blackguard training showed you the power of shocking brutality. Your Slams Trigger Blades of the Blackguard to erupt at their target location, dealing damage to nearby targets. These blades can be charged with Chaining Lightning beams, causing them to fire their own periodic Chain Lightning.
- Triggered when you use a Slam · 1 Blade eruption per 2.5 m² of Slam area, up to 5 · eruption radius 1 m · duration 8 s · limit 10 · charge 4 s when Hit by Lightning beams
- **Charged Blades:** Attack Damage 12-43% · 100% Phys → Lightning · zap every 0.8 s · 3.5 m · 3 targets · `is source of chaining lightning damage`
- Hidden: `is buried blade stat set`; Type list includes **BuriedBlade**.

### Blood of the Arena (Pit Fighter) — poe2db /us/Blood_of_the_Arena
Buff · Persistent, Physical · Type includes HasReservation (**Spirit cost not shown on poe2db**)
> Your formative years were bathed in blood. Your Physical Hits cause Blood Loss, and Leech Life based on the target's Blood Loss.
- 20% of Physical damage dealt by your Hits causes Blood Loss (quality +0-5%)
- 25-35% of Blood Loss on enemies Leeched as Life on Killing Blow (L1-20)
- 11-20% of Blood Loss Consumed is Leeched as Life (L1-20)

### Sand of the Dunes (Slumborn Cunning) — poe2db /us/Sand_of_the_Dunes
Attack · Trigger, AoE, Sustained, Duration · Attack Damage 20-58% of base
> Barely scraping a living surrounded by the sands of a harsh desert has taught you many tricks. Trigger a Sand Disk when you Heavy Stun a target.
- Cannot Stun enemies · Sends out +1 Sand Disks · Disks gain up to 150% more AoE over duration · Hit every 0.15 s · duration 1.4 s · disks do not move · 100% trigger on Heavy Stun
- No cooldown listed.

### Creator readings vs datamine
- Zizaran's Forge/Tempest/Blackguard numbers match the datamine. Good reader.
- Blood of the Arena: dreamcore "32% / 18%" and zizaran "30%" are inside the 25-35% / 11-20% level ranges. Not wrong, just different gem levels.

---

## 2. New 1.0 gems that matter for Master at Arms

`patch-notes/1.0.0.md` lines 51-95: new sword skills — Arcane Parry, Blade Conduit, Blade Plunge, Bloodied Blade, Charged Slash, Cyclone, Earthrend, Echoing Strikes, Engage, Eviscerate, Gladiator's Prowess, Haemorrhage, Intimidate, Perforate, Rain of Steel, Rending Dash, Sand Scour, Sandblast, Seething Metal, Slicing Winds, Shock and Awe, Skewer, Worldcutter. Lines 2106+: new supports (incl. Wind Blades l.2246, Prolonged Electrocution l.2206).

Pulled so far (poe2db, level shown on page). All `in-game`.

### Earthrend — poe2db /us/Earthrend
Attack · AoE, Melee, Trigger, Sustained, Duration · Tier 3 · Requires One Hand Sword, Two Hand Sword
> Gouge the ground with your sword, creating a damaging fissure that causes a blade to erupt at its terminus. If used from Ready Stance, instead create a series of blades along the length of the fissure.
- Fissure: Triggers Buried Blade at fissure end location
- Eruption (Attack Damage 66% @ L13): "A blade erupts from the ground, damaging nearby enemies and persisting for a duration. Blades can be charged by Chaining Lightning beams, causing them to fire their own Chain Lightning at nearby targets." Eruption radius 1 m · Blade duration 8 s · Limit 10 active Blades · Blades charge for 4 s when Hit by Lightning Beams
- Charged Blades: Converts 100% Physical to Lightning · Zaps every 0.6 s · 3.5 m radius · 3 targets

### Blade Plunge — poe2db /us/Blade_Plunge
Attack · AoE, Melee, Trigger, Sustained, Physical, Duration, Channelling · Tier 5 · **Requires Single Two Hand Sword**
> Plunge your blade into the ground, damaging nearby targets and sending out multiple fissures that Trigger Buried Blade when they end. All Buried Blades explode after you finish Channelling. Channelling for an additional attack time primes the Buried Blades, causing their explosions to deal more damage in a larger area. Using this Skill from Blood Stance or Sand Stance creates Blood Pools or sand disks around the Buried Blades…
- Creates 3 fissures · Max channel 4 s · Explosion radius 1.7 m · Primed explosions 100% more damage, +0.6 m radius
- Charged Blade explosions convert 60% Phys → Lightning and fire lightning bolts (chain 2, 5 targets)

### Bloodied Blade — poe2db /us/Bloodied_Blade
Attack · AoE, Melee, Strike, Physical, Channelling · Tier 1 · One Hand Sword, Two Hand Sword
> Whirl forward and perform two slashing Strikes. Hitting a Parried target causes an explosion of gore that inflicts Bleeding, and consuming a Frenzy Charge to use this Skill causes the explosion from every target Hit. Holding down the Skill places you in Ready Stance, or Blood Stance if it inflicted Bleeding.

### Sand Scour — poe2db /us/Sand_Scour
Attack · AoE, Melee, Strike, Sustained, Channelling · Tier 1 · One Hand Sword, Two Hand Sword
> Step backwards and slash forward while flinging sand, Blinding enemies and Heavy Stunning enemies that are Primed for Stun. Consumes a Frenzy Charge if possible to additionally fire Sand Disks. … can be held to enter Ready Stance after use, or Sand Stance instead if an enemy was Heavy Stunned or a Frenzy Charge was Consumed.

### Cyclone — poe2db /us/Cyclone
Attack · AoE, Melee, **Strike**, Sustained, Channelling, Wind · Tier 7 · Requires Dual Swords, Two Hand Sword
> Channel to spin rapidly, damaging targets around you and moving forward. Overlapping an Elemental Ground Surface takes on that Element, applying the Elemental Ground Surface's Debuff to enemies Hit. Using this Skill from Blood or Sand Stances causes blood waves or sand disks to fly out for the first few seconds of Channelling.

### Echoing Strikes — poe2db /us/Echoing_Strikes
Spell · Buff, Duration · Tier 9 · One Hand Sword, Two Hand Sword · Cooldown 12.8 s
> Become swift and deadly, Consuming your Frenzy Charges on use to Empower your next Strike to create afterimages that use that same Strike in additional locations.
- 50% less damage with Afterimages · 2 afterimages + 1 per Frenzy Charge consumed

### Blade Conduit — poe2db /us/Conduit (Conduit Ref)
Attack · AoE, Lightning, Duration, Nova · Tier 9 · One Hand Sword, Two Hand Sword · Cooldown 6 s
> Use your Sword as a conduit for Lightning, calling down a surging Nova around you, leaving behind Shocked Ground.
- Converts 100% Phys → Lightning · radius 3 m · Shocked Ground 4 s

### Herald of Blood — changed in 1.0. **poe2db page is STALE.**
- `patch-notes/1.0.0.md` l.2050: "No longer destroys the corpses of enemies it causes to explode. Now grants 10-29% increased Magnitude of Bleeding you Inflict at gem levels 4-20, and no longer grants 43-59% Chance to Aggravate Bleeding."
- l.1272: "Now has Buff grants 20% increased Physical damage (previously 15%)."
- poe2db /us/Herald_of_Blood still shows corpse destroy + 43-59% aggravate → pre-1.0. Trust patch notes.
- Core (poe2db, unchanged by patch): "killing an enemy with Blood Loss will cause a bloody explosion … partially based on their accumulated Blood Loss." 30 Spirit. Any Martial Weapon.

### Mechanics checked
- **Blood Loss** (poe2db /us/Blood_Loss): "All Physical damage over time taken by a target (including Bleeding) is accumulated as Blood Loss." Blood Loss ≠ inflicting Bleeding.
- **Deflect** (poe2db /us/Deflect): Deflected Hits prevent 40% of the damage.
- **Freeze consume** (`patch-notes/1.0.0.md` l.1080): Normal/Magic 1 consume, Rare 2, Unique 3 by default.
- **Bleeding** (l.1048, l.1050): base magnitude 30% of pre-mitigation phys hit per second (was 15%); 8 s base duration on monsters.
- **Corrupted Blood rework** (l.1036): debuff, doubles life loss as it's removed; cap half max Life.
- **Electrocution** (poe2db /us/Electrocution): ailment that prevents the target performing any action, 5 s default. Only specific skills/effects let Lightning build it up.
- **Passion of Aldur** rune (poe2db): "Weapon: Transforms all Cold and Lightning modifiers on the item into equivalent Fire modifiers." Rare weapon, augment socket, drop level 65.

---

## 3. vaal.tools vs poe2db — sword skill nerfs (pulled 2026-12-12)

vaal.tools: "Early 1.0 Datamine: Errors possible. Fixes rolling in over the day." Every skill page: "This skill has not yet been reviewed." Footer "PoE2 v1.0.0". Treated like poe2db (user, 2026-12-12). **Where they differ, vaal.tools numbers are lower → looks like the newer datamine. Use vaal.tools until in-game text.**

| Skill | poe2db (older?) | vaal.tools (newer?) | Change |
|---|---|---|---|
| Cyclone | 78% @ L20 | **56% @ L20** (29-56%), 330% atk speed, 15.5-49.28 mana/s | **NERF ~28%** |
| Sand Scour | 218% @ L20 | **187% @ L20**; Sand Disks 20-62% | NERF |
| Blade Plunge | 155% plunge / 244% explosion @ L13 | **94% plunge / 120% explosion @ L20**; Lightning Bolts 32-80%; Charged Blades 17-43% | **BIG NERF** |
| Echoing Strikes | 2 afterimages + 1/Frenzy, CD 12.8 s | **1 afterimage + 1/Frenzy, "Requires at least one Frenzy Charge"**, CD 11.2-9.0 s | NERF |
| Earthrend | 66% / 66% @ L13 | fissure 36-94%, eruption 30-78%, charged 15-43% | level mismatch, can't compare |
| Bloodied Blade | 187% @ L20 | 60-187%; Explosion 65-265% | same |
| Conduit of the Stormy Seas | — | identical to poe2db (Arc 60-187%, 5 proj, chain 5, CD 0.15 s) | same |
| Blades of the Blackguard | — | identical (30-94%, charged 12-43%) | same |
| Blood of the Arena | — | identical; listed as "PoE2 Spirit Gem", reservation not shown | same |

### Other vaal.tools sword skill pages (L20 values)
- **Charged Slash** — Lightning, Projectile, Melee, AoE, **Strike** · T1 · 15% more Attack Speed · **203%** · Converts 75% Phys → Lightning · 325% more chance to Shock · Projectiles 187%, Chains 3 · Readied Spin 306%, 40% less Attack Speed
- **Perforate** — Strike · 130% atk speed · 140% · drill 400% more Bleed magnitude, 100% more AoE w/ 2H · Blood Waves 265% · Sand Disks 156%
- **Haemorrhage** — Strike, Payoff · 125% atk speed · 81% · Ruptures Bleeding 200% (Final Strike 400%)
- **Worldcutter** — Strike, Staged · 2H sword only · 2.66 s attack time · 290% · max 3 stages, 150% more damage per extra stage
- **Shock and Awe** — Buff · Requires 50 Glory · 5 Glory when you Shock · 10 s buff · 2-47 added Attack Lightning @ L20 · Charged Bolts 94%, chain 3, CD 0.10 s (3 uses)
- **Rending Dash** — Travel · CD 4.1 s · 217% · consumes target's Blood Loss (lose 35-50% of it as Life) · grants Frenzy: 1 normal/magic, 2 rare, 3 unique

### Patch-note context that matters (vaal.tools mirror of 1.0.0, same as `patch-notes/1.0.0.md`)
- Bleeding sources **removed from the passive tree**; Bleed I–IV supports "Can no longer be obtained"; jewels can't roll bleed chance.
- Two-hand martial weapons now ~1.3× a one-hander (was ~1.4×); 2H added-damage explicit mods ~9% lower.
- Many mace skills lost their attack speed penalty: Sunder, Earthquake, Earthshatter now 100% of base. Leap Slam min use time 0.65 s.
- Shock-requiring supports (Coursing Current, Electromagnetism, Thrill of the Kill, Static Shocks) now also work on Electrocute. Innervate: 25% damage as lightning for 5 s on shock/electrocute.
- Patch notes page has in-page "Updates for 10/12/26" and "11/12/26" — no matching changes for our skills.

### More vaal.tools sword pages (2026-12-12, L20 values, datamine)
- **Eviscerate** — Sword, Melee, AoE, Physical, **Strike**, Conditional · T11 · 1H/2H sword · 85 mana · 140% atk speed · **265%** (L40 1176%)
  > "Consumes your Frenzy Charges to teleport to enemies around you and Strike them. Killing blows Dismember enemies and increase the rest of the Skill use's effectiveness."
  - "Requires 1 Frenzy Charge" · "You cannot gain Frenzy Charges while using this Skill"
  - "Strikes 3 times per Frenzy Charge Consumed, with 480% more Attack Speed"
  - Kills add Strikes: normal +1, magic +2, rare/unique +3 · zone 6 m, +10% per Killing Blow up to 100%
  - "Deals 5% more damage per previous Strike during Skill use"
  - Quality: +0-1 Strike per Frenzy; 0-10% chance to not remove Frenzy Charges
- **Engage** — Strike, Payoff · T1 · 187%, explosion 367% · consumes Parried → 1-3 Frenzy Charges
- **Skewer** — Travel, Strike · T7 · 70% atk speed · 281% · Weakness 8% of max Life (16% if Heavy Stunned)
- **Seething Metal** — Spirit 30 · Projectile, Trigger, Persistent · T4 · 327% · "Liquefies a Buried Blade every 2 seconds" → 6-9 floating swords (12-18 s); CDR speeds it up
- **Slicing Winds** — Strike, Wind · T7 · 66% · Wind Blade on hit · buff: 2-4 added sword phys per Frenzy consumed
- **Sandblast** — Strike · T13 · needs 100 Glory · big 10 s sand disk 36%
- **Gladiator's Prowess** — channel Strike · T9 · **Dual Swords only** · 156%, explosion 245% inflicts Bleeding, 3 sand disks 47%
- **Intimidate** — Warcry · T3 · CD 8 s · empowers 1 attack per 10 enemy Power (max 50) · Intimidate 8 s · empowered attacks Trigger shockwave 145%
- **Arcane Parry** — Spirit 30 · imbues Parry in 4 s → Arcane Wave 398%, inflicts Parried, mana leech
- **Rain of Steel** — T13 · needs 40 Glory · 50% atk speed · 362% · 15 projectiles that Trigger Buried Blade, +5 blade limit; charged blades 43%
- **Blade Conduit** — Lightning Nova · T9 · CD 6 s · 65% atk speed · **374%** · 100% Phys → Lightning · Shocked Ground 3 m, 4 s
- **Blood Rage** — **Spear skill** (no weapon req shown) · T7 · 33 Life · CD 8 s · consumes all Rage, 5% surpassing chance per Rage to gain a Frenzy Charge
- **Cyclone note:** "Elemental cyclones Gain 50% of damage as damage of the corresponding Type" (overlapping an elemental ground).

## 4. Primal Strikes — `in-game` (user tooltip paste, 2026-12-12, gem level 12)
Attack, Melee, Strike, AoE, Lightning, Payoff · Level 12 · Cost 20 Mana · Attack Speed 80% of base · Attack Damage 169% · Requires Level 46, 82 Dex · **Requires: Spear**
"Perform a Lightning-charged stab that can be chained into a combination of up to three attacks. The first two attacks conjure a charging Wildwood spirit if they Hit a Shocked enemy and refresh Shock duration. The third attack is a large swipe that inflicts Elemental Exposure, and can Consume Shock to conjure a stampede of spirits."
- Normal Strikes: Converts 40% of Physical damage to Lightning damage · +0.5 metres to Melee Strike Range
- Final Strike: Attack Damage 211% · Inflict Elemental Exposure on Hit, lowering Total Elemental Resistances by 50% · 35% less Attack Speed · Converts 60% of Physical damage to Lightning damage · +1.7 metres to Melee Strike Range · Consume Shock on Hit
- Spirits: Attack Damage 266% · Converts 100% of Physical damage to Lightning damage · Charge length is 8.6 metres · Charge width is 1.8 metres
- No stag count and no "+50%" line in the tooltip (both were poe2db hidden stats).
- User in-game report: Final Strike does not trigger Brinerot Arc (Lightning Strikes); the first two strikes do. ~1 stag hits a single boss.
