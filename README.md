# Quiverfall

An original wave-survival archer game, in the spirit of mobile bow-arena games. Everything is in one file, `index.html`. Open it in any browser to play.

- **Move:** WASD or the arrow keys, or drag anywhere on touch screens
- **Shoot:** automatic. Your archer fires at the nearest enemy, even while moving
- **Pause:** P or Esc, or the button in the top-right corner
- **Speed up:** F or the ▶▶ button switches between 1×, 1.5×, 2× and 3× game speed. You can also pick it in the pause menu, and your choice is remembered.

Survive 100 waves. After each wave you choose 1 of 3 upgrades from 24 kinds, such as Multishot, Ricochet, Piercing, elemental arrows, Chain Lightning, Spinning Blades, Death Nova and Guardian Ward. Enemies grow stronger every wave.

Bosses:
- Wave 5: **Gorehound**, which dashes and fires bullet rings
- Wave 10: **Hex Queen**, which fires spirals, summons bats and teleports
- Wave 15: **Stone Titan**, which makes shockwave rings (stand in the gaps) and throws boulders
- Wave 20: **Sol & Luna**, twin bosses with meteors, fire bursts and ice beams. When one twin dies, the other becomes enraged.
- Wave 25: **Venom Matriarch**, a spider boss that spits acid pools, fires webs that slow you, hatches spiderlings and leaps onto you
- Wave 30: **Storm Roc & Grave Warden**, twin bosses. The Roc swoops across the arena dropping feathers, calls lightning strikes and blasts you back with wind. The Warden fires rotating bone streams and homing skulls, sends walls of bones with a gap to slip through, and raises skeleton archers.
- Wave 35: **Inferno Wyrm**, which sweeps fire breath, rains fireballs and swipes its tail
- Wave 40: **Iron Sentinel**, which fires a grid of lasers, homing rockets and spinning turrets
- Wave 45: **Abyssal Kraken**, which slams tentacles, makes whirlpools, sends tidal walls and summons tentacles
- Wave 50: **Celestial Seraph**, which fires rotating holy rays, halo rings and judgement strikes, and dashes at you
- Waves 55–95: earlier bosses return as twin and triple fights
- Wave 100: **The Hollow King**, a three-phase final boss with orbiting blades, volleys, cross-shaped beams, teleports, shadow clones and a bullet storm

**Difficulty modes** (chosen on the main menu):

| Mode | Enemy HP | Enemy damage | Other | Rewards |
|---|---|---|---|---|
| Normal | 1× | 1× | Boss waves heal 30% | 1× |
| Hard | 2.5× | 1.35× | Elites from wave 10, faster bullets, 20% boss heal | 1.5× |
| Nightmare | 6× | 1.8× | More elites, faster foes and bullets, 10% boss heal | 2.5× |
| Inferno | 15× | 2.6× | Most elites, fastest foes, no boss heal, shorter safety after a hit | 4× |

**Lower damage in later and harder levels:** enemy damage now grows much more slowly. Compared with before, you take about 27% less damage at wave 30, 42% less at wave 50 and 86% less at wave 100 on Normal. Harder modes get bigger cuts: on Inferno it's 60% less at wave 30, 73% less at wave 50 and 97% less at wave 100. Enemy HP is unchanged.

**First-clear rewards:** beating wave 100 on a difficulty for the first time gives a one-time reward on a gold victory panel. The permanent bonuses stack, up to +90% damage and max HP in every run:

| Difficulty | Gems | Coins | Permanent bonus | Extra | Title |
|---|---|---|---|---|---|
| Normal | 10,000 | 250,000 | +10% damage and max HP | | Ring Conqueror |
| Hard | 25,000 | 500,000 | +15% | 1 Mythic gear piece | Hardened Champion |
| Nightmare | 40,000 | 1,000,000 | +25% | 3 Mythic gear pieces | Nightmare Slayer |
| Inferno | 75,000 | 2,500,000 | +40% | 3 Mythic gear pieces and every God character | Inferno Sovereign |

The difficulty buttons show 🏆 once beaten, and the description shows the reward or your title. Endless mode doesn't count.

**Scaling in every mode:**
- From wave 11, enemies and bosses gain +5% HP and +2.4% damage per wave, compounding.
- After wave 50 this rises to +12% HP and +5% damage per wave.
- Elite enemies (gold rings, 3× HP) appear from wave 25 on Normal.
- The red *Threat ×N* number shows the total HP multiplier.

## Classes

Pick a class on the main menu. Each has its own attack, its own upgrade cards and its own evolutions, on top of the shared upgrades (damage, speed, HP, elements, lightning, blades, luck, legendaries and so on). Gear that grants an arrow-only skill gives other classes +8% damage instead.

Each class also has a **signature mechanic**, shown by a small meter under the hero:

- **Archer, Focus:** stand still to build up to +50% attack speed.
- **Sword Fighter, Lunge:** every 2.5 s, dashes into a nearby enemy (untouchable mid-dash) and spins for 200% damage. The sword visibly swings, and there's a shield on the back.
- **Whip Wielder, Crack Combo:** lashes knock enemies back. Each landed lash adds +6% attack speed, and at 10 stacks the next lash is a Thunder Crack for 300% that stuns everything it hits.
- **Spear Lancer, Javelin:** every 4th attack hurls a piercing javelin for 250% that pins enemies in place.
- **Gunner, Reload:** after each magazine you reload (shown by an ammo bar) and throw a grenade into the biggest group of enemies.
- **Wizard, Elements and Blink:** orbs cycle Fire (burn), Frost (slow and freeze) and Storm (chain lightning). When an enemy gets too close, the Wizard blinks away and leaves a frost blast behind (every 5 s). The Wizard also hovers.

Each class has its **own look and starting weapon**:

| Class | Look | Starting weapon |
|---|---|---|
| Archer | Feathered cap, quiver and strap | Hunter's Longbow: +10% fire rate, +15% attack speed |
| Sword Fighter | Full knight helm with a red plume, glowing eyes and a shield | Knight's Longsword: +10% damage, longer reach |
| Whip Wielder | Red scarf and buckled belt | Iron Chain Whip: longer reach, and the chain is always out |
| Spear Lancer | Blue cape with gold trim | Steel Pike: +30% crit damage, longer reach |
| Gunner | Backpack, bullet bandolier and scarf | Twin Revolvers: +4 magazine size, faster reload |
| Wizard | Flowing robe, star buttons and a white beard | Ember Staff: +10% damage, bigger orbs |

**The whip chain:** the Whip Wielder's iron chain is always visible. It trails and sways behind the hero with real physics. Enemies it brushes against take 30% damage. On each attack it snaps out to full reach and hits for 45%. It turns green with Serpent Queen and gold when a Thunder Crack is ready. **Chain Hydra** (Epic, take it up to 4 times) adds another chain each time, up to 5. Every chain sways on its own, snaps at a different nearby enemy on each attack, and does its own contact damage.

Every upgrade hand now includes at least one card for your class, and class cards are 2.5× as common.

| Class | Attack | Own upgrades | Evolutions |
|---|---|---|---|
| **Archer** | Arrows at range | Multishot, Front/Diagonal/Side/Rear Arrows, Piercing, Ricochet, Bouncy Walls, Giant Arrows, Hydra Arrows, Eternal Quiver | Barrage, Arrow Wall, Peacock Fan, Railshot, Pinball Wizard, Colossus Arrows |
| **Sword Fighter** | Melee arc slash. 1.5× HP, 15% less damage taken, +35% damage | Wide Arc, Longsword, Heavy Blade, Parry, Iron Will, Combo Strike, Sword Beam, Whirlwind, Blood Rage, Excalibur (mythic) | Heaven Splitter, Thousand Cuts |
| **Whip Wielder** | A long lash that hits every foe along a line | Long Lash, Snap, Binding Lash, Thorn Whip, Twin Lash, Sweeping Lash, Lightning Whip, Whirling Chain, Chain Hydra, Serpent Queen (mythic) | Hundred Lashes, Endless Whip |
| **Spear Lancer** | Long thrust that skewers every foe in a line and knocks them back. +25% HP, +10% crit | Long Haft, Phalanx, Keen Point, Impaler, Javelin Mastery, Twin Thrust, Trident, Whirling Spear, Dragoon Leap, Skypiercer (mythic) | Hundred Thrusts, Javelin Storm; Ascended: Heavenpiercer |
| **Gunner** | Rapid-fire bullets from a magazine | Extended Mag, Speed Loader, AP Rounds, Explosive Rounds, Buckshot, Cluster Grenades, Sentry Turret, Minigun, Railcannon (mythic) | Buckshot Storm, Belt Feed; Ascended: Orbital Strike |
| **Wizard** | Slow homing magic orbs. 15% less HP, +25% damage | Split Bolt, Arcane Haste, Mana Shield, Fireball, Arcane Missiles, Frost Nova, Meteor, Thunderstorm, Archmage (mythic) | Arcane Barrage, Prismatic Bolt |

**Mythic evolutions (Ascended):** from wave 30, any mythic you own can Ascend. Its gold Ascended card is guaranteed to appear in your next pick, with an even bigger burst of light when you take it.

| Mythic | Ascends into |
|---|---|
| Solar Lance | **Heart of the Sun**: 3 bigger lances every 2.5 s for 800% damage each |
| Eternal Quiver | **Infinite Armory**: +1 front arrow and +1 multishot; the ghost arrows launch at enemies every 1.5 s |
| Void Rift | **Event Horizon**: rifts open twice as often (up to 5), are bigger, deal double damage and explode for 500% when they collapse |
| Avatar of the Hunt | **Spirit of the Wild**: +40% attack speed; the spirit wisps strike enemies on their own |
| Divine Shell | **Ascension**: shell every 8 s for 4 s; double damage and 2% HP per second while it is up |
| Doom Mark | **Apocalypse**: detonates after 5 hits for 1500% damage (450% on bosses) and spreads marks |
| Excalibur (Sword) | **Sword of Dawn**: +30% damage; every attack also fires a ring of 8 golden sword beams |
| Serpent Queen (Whip) | **World Serpent**: +3 lashes, 25% stronger lashes, and stronger poison that spreads |
| Archmage (Wizard) | **Astral Sage**: +30% cast speed, +2 orbs, and every orb hit sets off an arcane blast |

**Mythic effects:** every mythic upgrade has its own visual effect. Solar Lance charges a sun at your bow and fires a flaming spear. Void Rift opens a swirling black hole. Divine Shell adds golden wings and a pillar of light. Doom Mark puts sigils with stack counters on enemies and detonates in a pentagram. Avatar of the Hunt adds spirit wisps and arrow trails. Eternal Quiver adds orbiting ghost arrows. Excalibur adds radiant golden slashes. Serpent Queen turns the lash into a striking snake. Archmage draws a rune circle under the Wizard and gives the orbs comet trails. Picking any mythic card sets off a burst of light. Mythics also give off glowing embers in their colour. Solar Lance leaves scorch marks and a lens flare, Doom blasts show a skull and red ground cracks, Void Rifts crackle with lightning and implode, Divine Shell adds a halo, falling feathers and god rays, Avatar of the Hunt adds glowing antlers and hoofprints, Eternal Quiver adds a second ring of arrows, Excalibur swings a giant ghost blade, Serpent Queen coils a full snake around you, and Archmage's circle gains orbiting runes.

**Skill evolutions:** once you max out a skill, from wave 15 its evolved form is guaranteed to appear as a glowing card in your next pick. Evolutions never appear at random.

| Skill | Evolves into |
|---|---|
| Blaze Arrows | **Inferno Arrows**: 3× burn damage for 5 s; fire spreads when a burning enemy dies |
| Frost Arrows | **Absolute Zero**: 20% chance to freeze an enemy for 1.5 s; chilled enemies take +30% damage |
| Venom Arrows | **Plague**: poison stacks twice as high, ticks twice as hard and spreads on death |
| Chain Lightning | **Thunder God**: 4 more jumps, longer reach, 80% damage per zap |
| Spinning Blades | **Blade Tempest**: +4 blades, wider orbit, cut twice as often for double damage |
| Piercing | **Railshot**: pierce every enemy, +20% damage |
| Ricochet | **Pinball Wizard**: +4 bounces, each one +25% damage |
| Multishot | **Barrage**: +2 volleys, fired twice as fast, +15% damage |
| Front Arrow | **Arrow Wall**: +3 front arrows |
| Diagonal Arrows | **Peacock Fan**: 4 more fan directions |
| Precision | **Executioner**: +100% crit damage; crits slay non-boss enemies under 20% HP |
| Bloodthirst | **Blood Lord**: double kill healing that ignores the late-game healing penalty |
| Guardian Ward | **Aegis**: recharges twice as fast; a block fires 16 arrows |
| Death Nova | **Supernova**: 50% wider and 2.5× damage |
| Agility | **Phantom**: +10% dodge; a dodge gives 1 s of invulnerability and fires 12 arrows |
| Giant Arrows | **Colossus Arrows**: even bigger, +40% damage, knockback |

**Late-game dangers (all modes):**
- Enemy growth per wave is steeper: from wave 11 it is +5% HP and +2.4% damage, and after wave 50 it is +12% HP and +5% damage. Each harder mode adds a little more on top: Inferno grows by +6.5%/+3% and then +15%/+6.2%.
- From wave 31, regular enemies attack faster, up to 2.2× on Normal and more on harder modes.
- From wave 40, enemies can spawn with modifiers. These are **Armored** (takes half damage), **Volatile** (bursts into bullets on death), **Swift** (+50% speed), **Regen** (heals 3% per second) and **Frenzied** (attacks twice as often). From wave 70 an enemy can have two.
- After wave 50, all healing is weaker: 1.4% less per wave, down to 30%.
- Up to 44 enemies can be on screen.

**Late-game bosses:**
- After wave 15, bosses gain an extra +7% HP and +2% damage per wave, compounding. By wave 100 that's about 315× HP and 5× damage on top of everything else.
- They attack faster (up to 2.5×), move faster and fire up to 2.2× more bullets in their rings.
- From wave 20: **Enraged** after 45 seconds (1.5× attack speed) and **Berserk** after 90 seconds (2.2×).
- From wave 35: **Shielded** and immune at 66% and 33% HP. Each time, the boss fires a huge bullet ring and summons 3 elite guards (4 from wave 70).

New enemies appear as the waves climb: Bombers (wave 12), Totems (18), Wraiths (26), Golems (36), Necromancers (46) and Snipers (56).

After you win you can continue in endless mode, where random pairs of any of the 14 bosses appear every 5 waves.

### 15 more free classes

These are unlocked for everyone from the start. Each has its own attack, signature ability, look, starting weapon, 16-card upgrade set, multi-attack card, two legendary evolutions and an evolved form.

| Class | Attack | Signature | Look | Evolved form |
|---|---|---|---|---|
| **Mist Ninja** | A fan of spinning shuriken that bounce once | **Smoke Bomb**: 2 s of invulnerability, and foes in the smoke are stunned (every 10 s) | Black hood and mask, red headband and scarf | Shadow Master |
| **Iron Monk** | Full-circle staff spin; every 3rd attack fires a chi wave | **Chi Burst**: a 200% shockwave that pushes foes away and heals you 5% (every 8 s) | Shaved head, prayer marks, bead necklace, orange robe | Grandmaster |
| **Grove Druid** | Homing thorn seeds that poison | **Overgrowth**: roots hold every nearby foe and you heal 10% (every 10 s) | Antlers, leaf hood and cape, leafy staff | Archdruid |
| **Wandering Bard** | Two homing notes that pierce | **Battle Hymn**: +30% damage and attack speed for 5 s (every 12 s) | Feathered purple cap, lute | Maestro |
| **Sea Rover** | Flintlock shots; every 4th is an exploding cannonball | **Broadside**: 8 cannonballs crash onto foes (every 11 s) | Tricorn with skull, eyepatch, red coat | Dread Captain |
| **Northern Raider** | Heavy spinning axes that cut through 2 foes | **Berserker Rage**: +50% damage and +40% attack speed for 5 s, and heal 15% (every 12 s) | Horned helm, orange braided beard, fur cape | Berserker King |
| **Alchemist** | Flasks that shatter into a poison splash | **Transmutation**: the weakest normal foe turns to gold and drops coins (every 10 s) | Goggles, wild hair, apron of vials, satchel | Grand Alchemist |
| **Bone Caller** | Piercing bone spears | **Raise Dead**: 2 skeleton warriors fight for you for 12 s (every 10 s) | Skull mask with green eyes, black robe, skull staff | Lord of Bones |
| **Sun Cleric** | Homing holy orbs | **Sanctuary**: heal 20% and smite 4 foes (every 12 s) | White and gold mitre, sun emblem, sun mace | High Priest |
| **Wandering Ronin** | Crescent katana slashes; every 4th is an arena-wide Iaido draw for 300% | **Moonlight Draw**: a full-circle 250% slash that causes bleeding (every 10 s) | Topknot, red headband, red armour plates, katana | Sword Saint of the East |
| **Frost Witch** | Piercing icicles that chill | **Blizzard**: freezes every foe for 2 s and hits all of them for 150% (every 12 s) | Tall blue witch hat, pale blue hair, ice wand | Winter Empress |
| **Tinkerer** | Bursts of 2 quick nails | **Turret**: build a turret that fires twice a second for 20 s, up to 3 (every 9 s) | Hard hat, goggles, overalls, steaming backpack | Master Engineer |
| **Falconer** | Arrows, while a falcon dives at a foe every 3 s for 200% | **Hunting Call**: 6 falcon dives in a row (every 12 s) | Green hood with a red feather, quiver, falcon | Sky Warden |
| **Chakram Thief** | A chakram that bounces between up to 4 foes | **Whirling Rings**: 8 chakrams burst out in every direction (every 10 s) | Purple bandana and face scarf | Ringmaster Thief |
| **Vampire Noble** | 3 homing bats that heal you on every hit | **Blood Moon**: drain every nearby foe for 150% and heal 15% (every 14 s) | Slicked black hair, red eyes, fangs, high-collared cape | Vampire Lord |

## Cursed Arts expansion (500 gems)

Seven extra classes, unlocked together for 500 gems from the class picker on the main menu. Tap a 🔒 class to read about it and buy the pack. Each account buys it separately. They are original characters inspired by sorcery-battle anime archetypes:

| Class | Attack | Signature | Own upgrades |
|---|---|---|---|
| **Boundless Sorcerer** | Homing Blue orbs pull enemies together; every 3rd is a Red orb that blasts them apart | **Infinity:** enemy shots slow to a crawl near you and fade. Every 8 attacks, a huge Violet Rift pierces everything for 600% | Wider Infinity, Boundless Eyes, Twin Singularity, Gravity Well, Endless Void (mythic: freezes the arena every 12 s) |
| **Rending Monarch** | Invisible cuts on the nearest foe at any range | **Shrine:** every 14 s, a 3 s domain shreds everything in the arena | Crossed Cuts, Four Arms, Cleave, Furnace Arrow, Sanctum of Ruin (mythic) |
| **Iron Fist** | Punches with a delayed second impact; dashes into foes | **Black Spark:** 12% chance for a 250% hit that powers up your next punches | Divergent Fist, Rush, Spark Flow, Iron Body, Soul Shatter (mythic) |
| **Shade Summoner** | Shadow darts | **Shadow Pack:** 2 immortal shadow wolves hunt for you | Pack Bond, Shadow Fangs, Shadow Volley, Shadow Serpent, Adaptive Colossus (mythic: a colossus that grows stronger with every hit) |
| **The Adapter** | Huge cleaver slashes. 1.8× HP | **Adaptation:** its wheel turns each time you're hit: −5% damage taken and +4% damage per turn. Kills teach it enemy types (+3% each, up to +60%) | Great Cleaver, Quick Study, Regenerate, Retaliate, Perfect Adaptation (mythic) |
| **Jackpot Gambler** | Steel balls that bounce off foes and walls | **Jackpot:** random chance plus a meter; 7 s of +80% attack speed, +30% damage, fast healing and no dying | Hot Streak, More Balls, Fever Time, Sure Thing, Endless Fever (mythic) |
| **Null Hunter** | Double katana strikes; dashes into foes. +35% speed, +20% dodge | **Ambush:** the first hit on each enemy deals 300% | Restless, Chain Blade, Nullifying Blade, Soulsplitter, Zero Energy (mythic) |

### Cursed Shrine map

The expansion also unlocks a second map. Pick it under **Map** on the main menu. It's a dark shrine sealed in a red barrier, with a glowing summoning circle, scattered paper talismans, a faded shrine gate, cursed purple-red torches and drifting embers. Your saved run remembers which map it's on.

On this map, curse spirits replace the usual monsters:

| Curse | From wave | Behaviour |
|---|---|---|
| Fly-Head Curse | 1 | Fast, buzzing swarmer |
| Grinning Maw | 1 | Chomping walker |
| Many-Eyed Lump | 3 | Blinks, then fires a ring of eye shots |
| Grudge Doll | 4 | Leaves a cursed pool when it dies |
| Hanging Shroud | 6 | Fades out, can't be hit, reappears next to you and fires |
| Horned Curse | 7 | Telegraphed charge |
| Cursed Womb | 9 | Stationary; keeps birthing Fly-Head Curses |
| Lantern Curse | 12 | Floating lantern that shoots at you |
| Long-Neck Curse | 20 | Dashes at you with its long neck |
| Bloated Curse | 32 | Huge tank that bursts into a ring of shots |
| Watching Eye | 48 | Long-range sniper with a laser sight |

It has its own set of 10 cursed bosses. Every boss wave (every 5 waves) uses only cursed bosses, so no normal-map bosses appear, and each of the first 9 boss waves brings a new one. Later boss waves pair and triple them up in different mixes. Endless mode past wave 100 also draws only from cursed bosses.
- **Plague Mother** (wave 5): births swarms of curses and spits globs that become poison pools.
- **The Veilwalker** (wave 10): fades out, reappears beside you, then sprays rings and spirals.
- **Thousand-Hand Calamity** (wave 15): calls down telegraphed cutting lines across the arena. At half HP it opens a domain that rains cuts on you for 5 s.
- **The Ashen Crown** (wave 20): a volcano-headed curse. Calls telegraphed meteors down around you, scatters embers that leave burning pools and erupts in rings of fire.
- **The Bloom Warden** (wave 25): a masked tree curse with branch horns and flowers. Sends lines of roots bursting up toward you, fires seed volleys and thorn rings. At half HP it opens a Flower Field: it heals 8% and roots erupt all around.
- **The Tide Abyss** (wave 30): an octopus-like sea curse. Fires schools of fish, sends out tidal waves and calls curses to its side. At half HP it opens **Domain: Endless Shore**, and fish rain down from the top of the arena for 5 s.
- **The Grave Pox Deity** (wave 35): a gravestone-headed plague curse. Drops a coffin on your position (move out before it lands), raises Grudge Dolls, Shrouds and Maws, and spits rot pools. At half HP it drops extra coffins around you.
- **The Bloodbound Brother** (wave 40): a cursed-blood fighter with blood orbs circling him. Fires piercing blood beams (shown first as a warning line), accelerating blood orbs, and a Supernova of blood bursts around you.
- **The Adapting Wheel General** (wave 45): a giant with an eight-spoked wheel over its head. Every 7 s the wheel turns and it adapts, taking 12% less damage (up to 60%) and healing 3%. Kill it fast. Attacks with sword cuts, dashes and ground slams.
- **The Four-Armed Tyrant** (wave 100, final boss): a four-armed, four-eyed king of curses. Fires cut barrages, a cross-shaped Cleave, a huge flame beam and dash rings. At half HP it opens **Domain: Shrine of Ruin**, raining cuts on you for 7 s.

### Cursed chests

The expansion also adds two chests to the Armory. They drop only a new set of 16 cursed gear pieces (4 per slot), which can't come from the normal crates. Without the expansion, they show a 🔒 and can't be opened.

- **Cursed Coffer:** 1,500 coins. 62% Rare, 30% Epic, 8% Legendary, with a Legendary guaranteed within 12 opens.
- **Sealed Reliquary:** 120 gems. 68% Legendary, 32% Mythic, with a Mythic guaranteed within 5 opens.

| Slot | Rare | Epic | Legendary | Mythic |
|---|---|---|---|---|
| Weapon | Hooked Cursed Blade | Soulrend Edge | Inverted Halberd | **Calamity's Finger:** +50% damage, plus an invisible cut on the nearest enemy every 2 s for 300% |
| Armor | Talisman Robe | Shrine Vestments | Veilcloak | **Barrier of the Sealed:** +80% HP, −20% damage taken, and a barrier that blocks a hit every 7 s |
| Ring | Oathbound Ring | Prayer Beads | Ember-Spark Ring (10% chance on every hit to spark for 250%) | **Ring of a Thousand Hands:** +25% damage, +20% crit chance, +100% crit damage, and Doom Mark |
| Boots | Straw Sandals | Shadow-Step Geta | Veilwalker Boots | **Boundless Stride:** +30% speed, +20% dodge, and an Infinity field that slows enemy shots near you |

## Gate Hunters expansion (800 gems)

An original expansion inspired by solo dungeon-hunter stories. It adds four hunter classes, the Shadow Gate map and the System's Hunter Rank. Unlock it once from the class list or the map picker.

| Class | Attack | Signature | Evolved form |
|---|---|---|---|
| **Shadow Sovereign** | Twin-dagger slashes. Every 4th attack throws a piercing shadow dagger. | Kills have a 30% chance to rise as your shadow soldiers (up to 3; every 5th is a big shadow knight). **Rise**: every 15 s, 3 more shadows rise and the whole army goes into a frenzy for 5 s. | Monarch of Shadows: a shadow knight rises every 8 s, and kills can burst into shadow blades. |
| **Flame Magus** | Fireballs that explode for 60% around the target. Every 5th cast drops a meteor. | **Firestorm**: every 10 s, 5 fire pillars erupt under random foes for 300% and set them burning. | Archmage of Flame: fire rains on 4 foes every 4 s. |
| **Blade Dancer** | Long, fast slashes that hit everything in a narrow line. Every 3rd slash sends out a piercing sword wave. | **Sword Dance**: every 12 s, 10 lightning-quick slashes hit random foes for 220% each. | Sword Saintess: crits can unleash a fan of sword waves. |
| **Iron Vanguard** | A wide shield bash that knocks foes back. Takes 20% less damage. | **Bulwark**: every 10 s, gain a barrier worth 35% of max HP and send out a 250% shockwave that pushes foes away. | Unbreakable Wall: a barrier every 5 s, and getting hit shakes the ground. |

Each class has its own 16-card upgrade set, a multi-attack card, two legendary evolutions and extra class cards:

- **Shadow Sovereign:** Shadow Legion (+2 soldiers) and Shadow Extraction (higher rise chance and stronger soldiers).
- **Flame Magus:** Greater Fireball.
- **Blade Dancer:** Longsword Form.
- **Iron Vanguard:** Reinforced Bulwark.

### Shadow Gate map

The arena is a dark blue dungeon behind a Gate, with a glowing rune circle and a slowly swirling portal at its centre.

- **Gate monsters:** Gate Goblins, Steel-Fang Hounds, Soldier Ants, Frost Elves, High Orcs, Goblin Shamans, Cursed Knights, Stone Gatekeepers and Naga Spearcasters.
- **New bosses:**
  - **The Smiling Colossus** fires telegraphed eye lasers and stomps out rings of shots.
  - **The Crimson Knight Commander** makes chained dashes and fires sword-wave fans.
  - **The Ant Tyrant** lunges, sprays acid that leaves pools, and calls swarms of Soldier Ants.
- **The System:** entering a Gate shows a System message. Every 10 waves, your **Hunter Rank** rises (E → D → C → B → A → S → National → Monarch I–III → Absolute) for +8% damage and max HP and a 30% heal. Your current rank is shown in the corner of the arena.

### Gate crates

The expansion adds two crates to the Armory. They drop only a new set of 16 hunter gear pieces (4 per slot), which can't come from any other crate. Without the expansion, they show a 🔒 and can't be opened.

- **Gate Supply Crate:** 1,800 coins. 60% Rare, 31% Epic, 9% Legendary, with a Legendary guaranteed within 12 opens.
- **S-Rank Gate Cache:** 140 gems. 66% Legendary, 34% Mythic, with a Mythic guaranteed within 5 opens.

| Slot | Rare | Epic | Legendary | Mythic |
|---|---|---|---|---|
| Weapon | Hunter's Steel Dagger | Venom Fang Dagger | Knight-Killer Blade | **Fang of the Hell Lord:** +55% damage, +12% crit chance, and a 12% chance on every hit to strike again with black lightning for 250% |
| Armor | E-Rank Hunter Coat | Guild Raid Plate | Crimson Knight's Mail | **Mantle of the Shadow Sovereign:** +85% HP, −20% damage taken, +10% dodge, and a shadow barrier that blocks a hit every 7 s |
| Ring | Mana Stone Ring | Ring of the Reawakened | Dungeon Core Band | **Sovereign's Signet:** +30% damage, +20% crit chance, +100% crit damage, and a shadow blade on the nearest enemy every 2 s for 300% |
| Boots | Raid Boots | Stealth Treads | Wolf-Hide Greaves | **Swift Shadow Striders:** +32% speed, +22% dodge, and a field that slows enemy shots near you |

## Every class has its own upgrades

Each class has its own set of upgrade cards. No two classes share a card.

- The 31 general upgrades (Attack Boost, Blaze Arrows, Arrow Storm and the rest) now belong to the **Archer** only.
- Every other class gets **16 upgrades of its own** on top of its existing class cards, so you only ever see cards for the class you're playing. These 16 are:
  - 4 basics: damage, attack speed, health and a heal;
  - 5 rare, 4 epic, 2 legendary and 1 mythic.

The new upgrades work through triggers, and each card mixes them in its own way:

- on hit, on a critical hit, on a kill, when you are hit;
- every few attacks, on a timer, at the start of a wave.

Some of the effects:
- fire, bleeding, poison, slowing, stuns and curses (a cursed foe takes more damage);
- lightning chains and lightning strikes, blasts, meteors and beams;
- rings of your class's own projectiles, homing shots, spins, pushes and pulls;
- barriers, healing, short bursts of extra damage or attack speed, bonus coins, finishing off weak foes, and growing stronger every wave.

Every class also has a **multi-attack** card that repeats its whole attack right after each attack, with one more repeat per level (max 3). The Archer has Multishot, the Sword Fighter Combo Strike and the Spear Lancer Twin Thrust. The others have Double Crack (Whip Wielder), Double Tap (Gunner), Echo Cast (Wizard), Afterimage (Boundless Sorcerer), Relentless Cuts (Rending Monarch), One-Two (Iron Fist), Twin Shadows (Shade Summoner), Second Swing (The Adapter), Let It Ride (Jackpot Gambler) and Flurry (Null Hunter).

Other cards give extra damage only in some situations: against bosses, or burning, wounded or full-health foes; while moving, while standing still, or while low on HP.

**Sword Fighter:** Riposte (Rare), Serrated Edge (Rare), Duelist's Honour (Rare), Lion Crest (Rare), Squire's Cheer (Rare), Shield Bash (Epic), Rally (Epic), Crusader's Zeal (Epic), Sundering Blow (Epic), Judgement (Legendary), Last Stand (Legendary), Sunsteel Oath (Mythic).

**Whip Wielder:** Scorpion Tail (Rare), Entangle (Rare), Tamer (Rare), Showstopper (Rare), Crowd Pleaser (Rare), Snapback (Epic), Lasso (Epic), Static Leather (Epic), Ringleader's Cut (Epic), Fire Whip (Legendary), Whirlwind Lash (Legendary), Nine Tails (Mythic).

**Spear Lancer:** Impale (Rare), Finishing Thrust (Rare), Boar Hunter (Rare), Lunge Step (Rare), Barbed Head (Rare), Cavalry Charge (Epic), Hold the Line (Epic), Thunder Lance (Epic), Vigilance (Epic), Falling Star Lance (Legendary), Spear Wall (Legendary), Heaven Piercer (Mythic).

**Gunner:** Incendiary Rounds (Rare), Cryo Rounds (Rare), Laser Sight (Rare), Bounty Hunter (Rare), Tactical Roll (Rare), Frag Rounds (Epic), Tesla Coil (Epic), Support Drone (Epic), Adrenaline (Epic), Airstrike (Legendary), Executioner Rounds (Legendary), Orbital Cannon (Mythic).

**Wizard:** Hex (Rare), Ember Glyph (Rare), Rime Glyph (Rare), Arcane Study (Rare), Familiar (Rare), Mirror Image (Epic), Soul Siphon (Epic), Gravity Snare (Epic), Arcane Burst (Epic), Ball Lightning (Legendary), Stopped Clock (Legendary), Astral Rain (Mythic).

**Boundless Sorcerer:** Inward Pull (Rare), Outward Burst (Rare), Null Step (Rare), Infinite Distance (Rare), Sight Lock (Rare), Collapse (Epic), Absolute Stillness (Epic), Ripple Field (Epic), Echo Orb (Epic), Violet Void (Legendary), Untouchable (Legendary), Boundless Expanse (Mythic).

**Rending Monarch:** Deep Gash (Rare), Flay (Rare), Carnage (Rare), Dread Wave (Rare), Hunger (Rare), Crown of Spite (Epic), Cleaving Net (Epic), Blood Price (Epic), Dismantle (Epic), Rain of Blades (Legendary), Abyssal Flame (Legendary), Sovereign Malevolence (Mythic).

**Iron Fist:** Dazing Blow (Rare), Counterpunch (Rare), In Your Face (Rare), Combo Meter (Rare), Grit (Rare), Ground Pound (Epic), Flow State (Epic), Bruiser (Epic), Shockwave Knuckle (Epic), Champion's Heart (Legendary), Thunder Fist (Legendary), Hundred Fists (Mythic).

**Shade Summoner:** Nightshade (Rare), Ambush (Rare), Shadow Veil (Rare), Howl (Rare), Eclipse Mark (Rare), Bat Swarm (Epic), Swamp Tongue (Epic), Scatter (Epic), Venom Bloom (Epic), Shadow Tide (Legendary), Night Raptor (Legendary), Shadow Monarch (Mythic).

**The Adapter:** Scar Tissue (Rare), Learned Counter (Rare), Sweeping Arc (Rare), Big Game (Rare), Stomp (Rare), Evolve (Epic), Constant Mending (Epic), Crushing Wheel (Epic), Static Hide (Epic), Eight-Fold Wheel (Legendary), Divine Strike (Legendary), Undying Form (Mythic).

**Jackpot Gambler:** Loaded Dice (Rare), Double Down (Rare), Coin Shower (Rare), Wild Card (Rare), All In (Rare), Slot Spin (Epic), Lucky Break (Epic), Insurance (Epic), Roulette (Epic), Chain Reaction (Legendary), The House Always Wins (Legendary), Mega Jackpot (Mythic).

**Null Hunter:** Tracker (Rare), Snare Trap (Rare), Pounce (Rare), Sixth Sense (Rare), Serrated Chain (Rare), Apex Predator (Epic), Throwing Knives (Epic), Bloodhound (Epic), Silent Ambush (Epic), Smoke Bomb (Legendary), Soul Splitter (Legendary), Body Unbound (Mythic).

## Ultra characters (3,000 gems each, fusion 5,000)

Four brand-new standalone characters, each unlocked separately from the class menu. Each is far stronger than a normal class: about double the base damage and health. Each has its own attack, signature ability, look, 16-card upgrade set, multi-attack card and legendary evolutions, and can also be evolved.

| Ultra | Attack | Signature | Look |
|---|---|---|---|
| **Starborn Emperor** | 3 piercing homing star orbs; every 5th attack opens a Black Hole that drags foes in and erupts | **Big Bang**: every 14 s, a supernova hits everything near you for 800% | Starry night cape, rotating star wheel, crown of light rays, star scepter |
| **Dragon God** | A wide cone of dragonfire that burns everything in it | **Dragon Dive**: every 10 s, a blazing dive into the biggest group for 400%, setting them alight | Red dragon wings and swishing tail, horns, scales, claws |
| **Chrono Reaper** | A huge scythe sweep for 120% that reaps normal foes below 12% HP | **Time Stop**: every 12 s, time freezes for 3 s; foes stop, their shots vanish and you deal 50% more damage | Hooded black cloak, floating hourglass, glowing scythe |
| **Storm Titan** | Lightning that chains through 5 foes and can stun | **Tempest**: lightning strikes a random foe every 1.2 s, and every wave starts with a 30% max-HP barrier | Storm clouds overhead, horned helm, braided beard, armour, thunder hammer |

Evolved forms: Cosmic Sovereign, Elder Dragon God, Lord of Endings and Primordial Titan.

### More cursed ultras (3,000 gems each)

These are four original characters inspired by other famous cursed-energy fighters. Like the other Ultras, each has its own attack, signature, look, 16-card upgrade set, multi-attack card, 2 legendary evolutions and an evolved form.

| Ultra | Attack | Signature | Look |
|---|---|---|---|
| **Queen-Bound Swordsman** | Katana slashes. The Cursed Queen spirit claws a foe every 1.4 s for 150%, and every 5th slash she slams the ground for 300% | **Pure Love**: every 14 s, the Queen fires a huge pink beam through the biggest group for 900% | White uniform, katana, and a giant pale spirit with long black hair, a toothy grin and clawed arms |
| **Curse Shepherd** | Homing curse-spirit orbs. Each normal foe you kill has a 35% chance to be absorbed as a curse, up to 12, and more curses fire more orbs | **Maelstrom**: every 12 s, a black spiral drags foes in and hits for 250% plus 60% per stored curse | Black monk robe with a gold sash, hair bun, earrings, curses circling you |
| **Soul Sculptor** | Palm strikes. A normal foe below 35% HP is reshaped: it dies and bursts, hurting the foes around it. Every 4th strike fires a piercing spike arm | **Domain: Perfect Form**: every 16 s, a 4 s domain freezes every foe. Each one takes 60% every half second, and normal foes below 50% HP are reshaped | Stitched face, long blue-grey hair, mismatched eyes |
| **Deadly Judge** | Gavel blows that can stun, with a shockwave every 4th hit. A puppet judge floats beside you | **Domain: Deadly Sentencing**: every 15 s, a courtroom finds the strongest foe (or the boss) GUILTY. It is frozen and takes 50% more damage for 8 s, and you get the Executioner's Sword: it kills normal foes outright and deals double damage to bosses | Dark suit, red tie, gold badge, gavel; the gavel becomes a glowing sword |

Evolved forms: Queen Fully Unleashed, Master of Curses, Perfected Soul Body and Judge of the Final Court.

### Fusion ultra: Boundless Monarch (5,000 gems)

The Boundless Sorcerer and the Rending Monarch fused into one body. It is an original character inspired by that pairing.

- **Stats:** base damage ×2.4 and max HP ×2.2, on top of both classes' bonuses.
- **Weapon:** Twin Seals gives +10% crit chance, a wider Infinity and longer cuts.
- **Attack:** every attack fires the blue and red void orbs *and* carves cursed cuts into the nearest foe. The Violet Rift still opens every 8 attacks.
- **Kept from both classes:** Infinity slows enemy shots around you. The Shrine domain fires every 14 s. The Boundless Infinity domain (key E or automatic) is available without evolving.
- **Upgrades:** draws from both upgrade pools, including both multi-attack cards and all legendary evolutions.
- **Signature, Violet Cleave:** every 12 s, a giant violet beam tears through the biggest group for 600% and leaves cuts on everything it hits.
- **Look:** split hair (white spikes and red spikes), one glowing blue eye and one glowing red eye, cursed markings, a shadow cape with clawed arms, a faint galaxy ring, and a blue orb and a red orb orbiting.
- **Evolved form, Sovereign of the Void Shrine:** kills have a 25% chance to rain cursed blades, and every 5 s nearby foes are dragged together.

## Omega characters (10,000 gems each)

Omegas are a new tier above Ultras: the strongest characters in the game. Each is unlocked separately in the **Ω Omega characters** section of the class menu. They are original characters inspired by the top sorcery-battle anime fighters.

Every Omega has:
- about 3× base damage and 3× max HP, plus 20% damage reduction;
- **Omega Rebirth:** once per run, a lethal hit brings you back at full HP instead;
- an **Omega Ultimate** that charges for 25 s of battle and fires by itself. A small Ω gauge under your character shows the charge;
- a signature move, its own attack and look, a 16-card upgrade set, a multi-attack card, 2 legendary evolutions and an evolved form.

| Omega | Attack | Signature | Omega Ultimate | Look |
|---|---|---|---|---|
| **Limitless Sovereign** | Homing Blue orbs that drag foes together. Every 3rd attack detonates Red on the nearest foe for 350%. Infinity erases enemy shots near you | **Hollow Purple**: every 9 s, a giant purple beam for 1400% | **Domain: Endless Void**: every foe freezes for 5 s and takes 120% every half second | White spiky hair, black blindfold (glowing blue eyes in the domain or when evolved), dark uniform, blue and red orbs |
| **Cursed Sovereign** | Dismantle cuts up to 3 foes each attack. Every 3rd attack Cleaves the nearest foe for 300% plus 6% of its max HP | **Flame Arrow**: every 12 s, a fire beam for 1600% that sets foes alight | **Domain: Shrine of Endless Cuts**: for 6 s, cuts rain on every foe in the arena | Pink spiky hair, four red eyes, face markings, four arms, white kimono; a fanged shrine appears behind you |
| **Heavenless Breaker** | Wide chain-blade sweeps. Every 4th attack throws a piercing spear. 35% faster with +15% dodge | **Blitz**: every 8 s, flash through up to 6 foes for 500% each | **Heavenly Pact Unbound**: for 6 s, double attack speed, double damage and no damage taken | Black hair, mouth scar, black shirt, a purple curse coiled around your shoulders |
| **Black Spark Vessel** | Rapid punches. Each hit has a 15% chance of a **Black Flash** for +400%. Each one gives +2% damage for the run (up to 25) and doubles the chance for 4 s | **Divergent Fist**: every 10 s, a delayed second impact for 600% | **Soul Strike Barrage**: for 6 s, pummel every foe near you, with a guaranteed Black Flash every 5th blow | Pink hair with a dark undercut, red hood, navy hoodie, scars under the eyes |
| **Eight-Spoke Divine General** | Huge sword swings. Every 6 s in battle the wheel turns: +8% damage, +3% damage reduction, a 5% heal and a 300% shockwave (up to 10 turns per run) | **Wheel Turn** | **Total Adaptation**: for 6 s, no damage taken, double damage and a 30% heal | Giant white body, head wings, a golden eight-spoked wheel over the head, a glowing sword |

Evolved forms: Sovereign Beyond Limits, Heian Calamity, Unbound Breaker, Awakened Vessel and Wheel of Totality.

## Evolving your character

Every class you own can be evolved once from the class menu for 400 gems, and stays evolved on that account. An evolved class gets:

- +25% damage and +25% max HP;
- a glowing aura and a halo;
- a new signature ability:

| Class | Evolved form | Ability |
|---|---|---|
| Archer | Sky Marksman | Every 5 s, a ring of 8 arrows |
| Sword Fighter | Paladin King | Holy lightning every 6 s, 5% less damage taken |
| Whip Wielder | Beast Queen | Every 5th attack chains lightning through 4 foes |
| Spear Lancer | Dragoon Lord | A meteor every 5 s |
| Gunner | Walking Arsenal | A homing rocket every 3 s |
| Wizard | Archmage | 4 meteors every 6 s |
| Boundless Sorcerer | The Boundless Apex | **Domain Expansion: Boundless Infinity** (below) |
| Rending Monarch | Demon Sovereign | Kills can strike 6 random foes |
| Iron Fist | Spark Master | Critical hits explode |
| Shade Summoner | Night Sovereign | Shadow pulls every 6 s, dart volleys every 4th attack |
| The Adapter | Ascended Beast | Getting hit gives you a barrier |
| Jackpot Gambler | High Roller | Kills can spin a random blast, ring, chain or strike |
| Null Hunter | Apex Hunter | +25% damage while moving, +10% move speed |

### Evolved character designs

Each evolved form has its own look. The class menu shows an animated preview of the class next to its evolved form.

- **Sky Marksman:** white-and-gold feathered wings, a laurel circlet, light arrows rising behind, golden eyes.
- **Paladin King:** a flowing red cape, gold pauldrons, a jewelled crown and a giant spectral sword hovering behind.
- **Beast Queen:** a spiky plum fur mane, cat ears with a gem tiara, amber eyes and orbiting lightning.
- **Dragoon Lord:** blue dragon wings, a horned helm with a red plume and a glowing visor.
- **Walking Arsenal:** a jetpack with flickering thrusters, a shoulder rocket pod, a cyan visor and a blinking antenna.
- **Archmage:** a rotating rune circle, a tall starry hat, a long white beard and orbiting spell orbs.
- **The Boundless Apex:** the blindfold comes off to show glowing blue eyes, with white hair, a starry galaxy ring and orbiting blue and red orbs.
- **Demon Sovereign:** curved demon horns, a dark crimson cape, four clawed shadow arms, red eyes and rising embers.
- **Spark Master:** a red headband with flowing tails, black-red lightning crackling around the body and glowing fists.
- **Night Sovereign:** a hood with violet eyes, a crescent moon behind and two shadow wolves at the sides.
- **Ascended Beast:** a huge rotating golden eight-spoked wheel, and a white mask with four eye slits and fins.
- **High Roller:** a top hat with a tucked card, a gold monocle that glints, and orbiting cards and coins.
- **Apex Hunter:** a trailing red scarf, green eyes, rising green aura and an orbiting chain blade.

### Domain Expansion: Boundless Infinity

The evolved Boundless Sorcerer's eyes blaze and a domain meter appears under the health bar.

- **Charging:** the meter fills in 30 s, and faster with kills.
- **Casting:** it casts by itself when 4 or more foes or a boss are out. You can also press E.
- **What happens:** space folds into an endless starry void, with nebulae, spiralling stars, streams of information and a great eye opening at its centre.
  - Every foe, bosses included, is held in place and their shots vanish.
  - You are untouchable.
  - Every foe takes 90% damage every 0.4 s.
  - After about 5.5 s the domain collapses for 500% damage to everything.

## 9 more upgrades for every character

Every one of the 46 playable characters has 9 extra upgrade cards of its own, 414 in all, each named and themed for that character. All of them have evolutions too.

**No repeats within a character.** Each card picks its effect from a pool of options and skips any trigger and effect pair (or damage condition) that the character already has. No character has two upgrades that do the same thing, and neighbouring characters get different versions. There are 81 different designs across the 414 cards.

| Card | Rarity | Options it picks from |
|---|---|---|
| Element strike | Rare | The character's element (burn, bleed, poison, chill, stun, curse or zap) on hits, on crits, every 4th attack, when hit, or every 4 s |
| Edge | Rare | Bonus damage to near or far foes, crowds, wounded or healthy foes, elites, while moving or still, at full HP or below half HP |
| Precision | Rare | Crit stats, or crits that strike again, curse, chain lightning or grant attack speed |
| Momentum | Rare | Attack speed on kills, untouchable on hits, rage on kills, haste each wave, or damage while moving |
| Burst | Epic | Kills or crits that fire a ring, explode, chain lightning, drop a meteor or spin a random effect |
| Signature strike | Epic | A timed lightning strike, meteor, pull or blade rain, or another strike if the character already has that one |
| Guard | Epic | Barriers, knockback, regeneration, healing or a freeze when hit |
| Fifth-strike special | Legendary | Every 5th attack: a beam, spin, fan, blast, smite or chain lightning |
| Mythic | Mythic | Big damage and HP, plus permanent growth, random effects, crit blasts, meteor showers, freezes or a beam |

Examples:
- **Sword Fighter:** Edge of Dawn, Thunder Oath, Crescent Cyclone, Saint of Blades.
- **Frost Witch:** Frost Kiss, Frozen Squall, Icicle Fan, Eternal Winter Queen.
- **Cursed Sovereign:** Shrine Cut, Rain of Dismantles, Fire Arrow Ray, King of Calamity.

## Stronger upgrades

Every effect-based upgrade card (about 2,200 cards, evolutions included) got a boost:

- Stat bonuses are 25% bigger. For example, Whetstone went from +20% to +25% damage.
- Bonus damage against foes (burning, bosses, far away and so on) is 25% bigger.
- Trigger chances are 20% higher, up to 75%.
- Timed effects fire about 15% more often.
- Every triggered effect hits 30% harder.

Card descriptions show the new numbers.

## God characters (25,000 gems each)

The top tier, above the Omegas. Gods have ×4.3 to ×4.6 damage and ×4 to ×4.4 HP, take 30% less damage, and **rise again twice per run**. A ✦ gauge under them fills over 20 s of combat and fires their God Ultimate. Each god has its own attack, signature move, 17 upgrade cards (no repeated effects), an evolution for every non-common card, an awakening, and its own look with a crown and aura.

| God | Attack | Signature | God Ultimate (every 20 s) |
|---|---|---|---|
| **Radiant Sun God** | Three burning sun orbs; every 3rd attack sends a scorching ray | **Solar Flare** (9 s): a colossal sunbeam for 1800% that burns | **Supernova:** a second sun burns every foe for 160% every 0.5 s for 6 s while you heal |
| **Thunder God of the Peaks** | Hammer blows that chain lightning 35% of the time | **Heavenfall** (8 s): lightning strikes 6 foes for 600% each | **Endless Storm:** 6 s of nonstop lightning while you can't be hurt |
| **Death God of the Underworld** | Wide scythe sweeps; every kill claims a soul (+1% damage, up to 60) | **Final Judgement** (10 s): normal foes below 25% HP die, the rest take 500% | **Gate of the Dead:** hands of the dead hit every foe for 110% every 0.4 s and heal you |
| **Sea God of the Abyss** | Three piercing, slowing tridents; every 4th attack a knockback wave | **Tidal Wave** (9 s): a huge wave for 1500% that hurls foes away | **Maelstrom:** a whirlpool drags every foe to the middle and grinds them |
| **Time God of Eternity** | Homing clock hands that slow; every 3rd attack a clock bomb | **Time Stop** (12 s): every foe and shot freezes for 3 s | **End of an Era:** time halts for 5 s, every foe takes 100% every 0.25 s, and you rewind to full HP |

**Nothing is lost while the cloud save connects.** Connecting can take a few seconds. Anything you do in that time (opening crates, forging, equipping, buying, spending or earning coins and gems) is merged into your cloud progress when it arrives, instead of being replaced by it.

## Performance

- At most 250 projectiles are in flight at once. Extra shots add their damage to an arrow already in flight, so huge builds keep their damage without flooding the screen.
- Effects (at most 180), particles (300 to 400) and ground marks (100) are capped, and particles over the limit are skipped instead of being shuffled out of a list.
- Glows are drawn once per colour and reused, instead of building a new gradient every frame.
- If frames stay slow for a few seconds on a high-resolution screen, the game switches to standard resolution automatically.

- **No more page zoom on phones:** text boxes use 16px text, so tapping them doesn't zoom in. Double-tap and pinch zoom are blocked, and the page snaps back to normal size when you leave a text box.

In testing, a maxed-out archer at wave 60 went from about 1,100 ms per frame to about 40 ms in a test browser without a graphics card, and the God and Omega characters run at 60 fps.

## Admin commands

The owner's **Player 1** account, and only when signed in with the owner's Claude login, sees a red 🛠 Admin box. Other accounts and other people never see it.

- **Main menu:** +100,000 coins, +10,000 gems, unlock all characters (including expansions, Ultras and Omegas), awaken all characters, unlock all gear, max forge all gear, max luck.
- **Other accounts:** the admin box lists your other accounts with their gem counts. You can remove any number of gems, or set an account to 0. The change is saved to that account's cloud save and wins the next time it loads.
- **Pause menu during a run:** god mode, full heal, clear the wave, pick a bonus upgrade without ending the wave, ×2 damage, and jump to any wave.

## Every upgrade can evolve

Every upgrade above Common (Rare, Epic, Legendary and Mythic, for every class and the shared pool, including multi-attack cards) has an evolution: about 1,140 in all.

- **How to get one:** max out the upgrade, and from wave 15 its evolution is guaranteed to appear in your next pick. Mythic upgrades **Ascend** instead, from wave 30.
- **What an evolution does:** an upgrade with an effect becomes 60% stronger and triggers more often, and gains a new bonus that fits it. For example, Axe Cleave's evolution also makes critical hits cause bleeding. A pure stat upgrade applies its bonus a second time. Multi-attack cards add one more follow-up attack and +10% attack speed.
- **Hand-made evolutions:** the classic class upgrades got their own, such as Perfect Riposte (Parry), Absolute Infinity (Wider Infinity), Six Arms of Ruin (Four Arms), Inferno Orb (Greater Fireball), Infinite Jackpot (Endless Fever) and Heavenly Body (Zero Energy).
- **The guide's Evolutions page** now shows the evolutions for your current class plus the ones any class can get.

## Legendary evolutions

Every legendary upgrade now has an evolution, 49 in all. As with other evolutions, once you own a legendary at its max level its evolution is guaranteed to appear as a card from wave 15.

- **Legendaries from the class sets** (2 per class): the evolution makes the original effect 60% stronger and makes it trigger more often (twice as often for timed and every-few-attacks effects). It also adds a new effect. For example:
  - Airstrike becomes **Carpet Bomb**: kills can drop meteors.
  - Eight-Fold Wheel becomes **Perfect Wheel**: also heals you and gives you barriers.
- **Older legendaries:** each gets its own evolution. For example:
  - Arrow Storm becomes **Tempest of Arrows**: the ring fires every 2nd attack.
  - Dragoon Leap becomes **Skyfall**: you leap every 3 s.
  - Sentry Turret becomes **Rocket Sentry**: a faster turret, plus homing rockets.
  - Meteor becomes **Armageddon**: extra meteor showers.
  - Phoenix Heart becomes **Eternal Flame**: a second revive and health regeneration.

## Luck

Upgrades you already have (but haven't maxed) are 1.5× as likely to be offered again, so it's a little easier to level up and evolve the cards you've picked.

Luck improves crate odds, makes rare upgrade cards show up more often, and raises coin, gem and heart drop rates.
- **Permanent:** raise your Luck level (up to 10) in the Armory with coins.
- **Lowering it:** tap the − button next to Luck in the Armory to turn it down, for a tougher run. Levels you have paid for are remembered, so raising it back up to that level is free.
- **In a run:** pick up Four-Leaf Clover (Rare, +2 luck, can be taken 3 times), Midas Touch (Epic, +3 luck and double-value coins) or Fortune's Favor (Legendary, +6 luck and a gem for every wave you clear).

## Shared upgrades for every class

On top of each class's own cards, 47 more upgrades can show up for **every** character, including the expansion classes, Ultras and Omegas.

- **Common (stack up to 5):** Honing Stone (crit damage), Leather Padding (damage reduction), Lucky Coin (luck), Steady Mending (regeneration), Focused Mind (crit chance), Long Stride (speed and dodge).
- **Rare:** Static Charge, Jagged Barbs, Cinder Touch, Frostbite, Viper Fang and Hexing Strike (hits can zap, bleed, burn, slow, poison or curse). Also:
  - Fight or Flight: attack speed when hit.
  - Bloodrush: damage on kills.
  - Scavenger: heals on kills.
  - Bounty Board: bonus coins.
  - Thornmail: shards when hit.
  - Big Game Hunter: more damage to elites.
  - Momentum: more damage while moving.
  - Anchored Stance: more damage while standing still.
  - First Blood: more damage to healthy foes.
- **Epic:**
  - Echo Volley: extra bolts every 5th attack.
  - Orbiting Shards: a ring of bolts every 4 s.
  - Skyward Strike: lightning strikes.
  - Aftershock: kills can explode.
  - Gale Burst: knocks foes back when you are hit.
  - Runic Ward: a barrier every 9 s.
  - Pocket Vortex: drags foes together.
  - Cyclone Spin: a spin attack.
  - Giant Slayer: more damage to bosses.
  - Culling Blow: finishes weak foes.
  - Second Strike: crits strike twice.
  - War Cry: damage and attack speed at the start of each wave.
  - Back to the Wall: more damage below half HP.
  - Crowd Breaker: more damage while surrounded.
- **Legendary:**
  - Meteor Call: meteors.
  - Blade Monsoon: strikes 6 foes at once.
  - Prism Beam: a huge beam.
  - Wild Magic: random effects.
  - Frozen Moment: freezes the arena.
  - Crown of Thorns: armour, and a blast when hit.
  - Soul Hoarder: kills permanently grow your damage.
- **Mythic:**
  - Omnistrike: damage, attack speed and exploding kills.
  - Eternal Engine: a homing bolt every 3 s and regeneration.
  - Grim Harvest: finishes weak foes and hits them harder.
  - Avatar of War: damage, HP, crit and a barrier every wave.
  - Living Tempest: chain lightning and meteor barrages.
- **New evolutions** (fully level the matching legendary to unlock them):
  - Endless Cataclysm, from Meteor Call
  - Thousand Blade Storm, from Blade Monsoon
  - Prism Cannon, from Prism Beam
  - Chaos Incarnate, from Wild Magic
  - Crown of the Undying, from Crown of Thorns
  - Soul Devourer, from Soul Hoarder

## Legendary upgrades

There are 9 rare, powerful upgrades, shown as glowing gold cards: Arrow Storm, Starfall, Dragon's Breath, Hydra Arrows, Holy Aura, Time Warp, Berserker Soul, Godslayer and Phoenix Heart. Each can be picked once per run. They rarely appear after a normal wave. The first pick after every boss always offers one.

## Mythic upgrades

Mythic is the rarest tier: 6 upgrades shown on shimmering cards with shifting colours. They are Solar Lance, Eternal Quiver, Void Rift, Avatar of the Hunt, Divine Shell and Doom Mark. They can only appear from wave 8 on, and very rarely after normal waves. From wave 10 on, the second pick after every boss always offers one.

## Coins, gems and the Armory

Enemies drop coins, and every cleared wave pays a coin bonus. Gems are rarer: bosses drop a few, and normal waves sometimes give one. Your coins and gems are kept between runs, saved in your browser. Accounts that existed before the Omega update get a one-time gift of 50,000 gems, shown in a message on the menu.

Spend them in the **Armory**, which you can open from the main menu or the game-over screen. You can't buy gear directly. Every item comes from a crate:

| Crate | Cost | Common | Rare | Epic | Legendary | Mythic | Pity |
|---|---|---|---|---|---|---|---|
| Iron Crate | 250 coins | 70% | 25% | 4.5% | 0.5% | – | Epic or better guaranteed by the 20th open |
| Royal Crate | 15 gems | – | 55% | 35% | 10% | – | Legendary guaranteed by the 10th open |
| God Crate | 150 gems | – | – | – | 65% | 35% | Mythic guaranteed by the 4th open |

Mythic gear only comes from God Crates. There are 6 pieces: Sunforged Godbow, Voidstring, Aegis of the Titans, Ouroboros Ring, Doomsayer's Seal and Celestial Striders. Most start each run with a Mythic upgrade already active. Mythic duplicates add +8 forge levels.

Opening a crate plays an animation. The crate drops in and shakes harder and harder while glowing in the colour of the best item inside. Legendary and Mythic pulls get a longer build-up and a "Something rare is inside…" tease. Then the crate bursts open with a flash, light rays and sparks, and your item pops out. Tap the crate to skip. You can open 1, 10 or 50 crates at a time. When you open several, the results are grouped and sorted by rarity. The pity counter resets whenever you get that rarity or better, including by luck. A duplicate adds forge levels to the item you already own: +1 for Common, +2 for Rare, +3 for Epic and +5 for Legendary. If that would go past level 10, the extra levels are paid out as coins.

There are 40 pieces of gear across the Bow, Armor, Ring and Boots slots, from starter gear to Legendaries such as Eclipse Longbow, Worldtree Bow, Dragonscale Armor, Phoenix Feather, Starfall Ring and Windwalkers. You equip one piece per slot. You can **forge** the equipped piece in any slot (bow, armor, ring or boots) up to **level 20**. Levels 1–10 cost coins, and levels 11–20 cost gems (12 gems for level 11, rising to 405 for level 20; about 1,700 gems for all ten). Each level adds the same bonus as before, so a level-20 piece gives twice the bonus of level 10. Duplicates from crates still only fill levels up to 10.

The first time the game loads in a browser, that save is set to 100,000 coins and 5,000 gems.

## Accounts

Several people can play on the same device, each with their own progress. Tap the **👤 name · switch** button at the top of the main menu to open Accounts. There you can:
- create an account (up to 8)
- switch to another account with **Play**
- rename an account
- delete one: tap Delete, then Sure?

**Passwords:** an account can have a password. Set it when you create the account, or with **Add password** on the account you're playing. Use **Password** to change it, and save it blank to remove it.
- A locked account asks for its password when the game opens and when someone switches to it.
- Its coins and gems are hidden in the list, and other people can't rename or delete it.
- Once unlocked, it stays unlocked until the tab is closed.
- Passwords are stored only as a salted hash in this browser. They keep other players out of your account, but they aren't real security: anyone with browser developer tools could get around them, so don't reuse an important password.

Each account keeps its own coins, gems, gear, forge levels, luck, class and difficulty choice, best wave and saved run. New accounts start with the same 100,000 coins and 5,000 gems. Your existing progress becomes the first account, "Player 1".

## Guide and saving

**New accounts start from zero.** A brand-new account (or a fresh save) starts with no coins or gems. The bonus gem gifts went only to saves that already existed at the time.

**Cloud save.** When the game runs as a Claude artifact, every account's progress (gems, coins, unlocks, gear, best wave and the account list) is also saved privately with your Claude account. When the game opens, it compares the browser's copy with the cloud copy and keeps the newer one. So if the browser's storage is wiped, or you open the game somewhere else (another device, the app, or the artifact's own page), your progress comes back by itself. The cloud also remembers which account you were playing, and backs up a run in progress so you can resume it. All of this works even in a browser that keeps nothing between visits. A line under the menu shows the cloud save status. Where the cloud isn't available, progress is saved in the browser as before.

- **Guide** (open it from the main menu or the pause screen) has four tabs:
  - Your run: current stats, equipped gear and every upgrade you've picked
  - Upgrades: every upgrade, grouped by rarity
  - Foes: every enemy and boss
  - Rules
- **Resuming:** your run is saved at the start of every wave. Use *Save & quit* in the pause menu, or just close the game, then press *Resume run* on the main menu to continue from the start of that wave. *Abandon run* (after a confirmation) deletes the save. So do falling, winning and starting a new run.

## Cursed God characters

Five more God-tier classes, inspired by sorcery anime and given original names, sit in their own **✦ Cursed God characters** row of the class list. Each costs 25,000 gems and plays like the other Gods: base damage about ×4.5, an ultimate gauge that fires every 20 s for 6 s, and rising again twice per run. Each has 12 unique upgrade cards, a multishot card, evolutions and its own awakening.

| Class | Attack | Signature | God Ultimate |
|---|---|---|---|
| Starmass Sorceress | Two heavy star orbs; Star Mass slam on every 3rd attack | **Black Hole**: drags foes in and crushes them | **Unlimited Mass**: double damage, and stars rain on foes |
| Amber Thunder Sage | Melee lightning staff that charges foes | **Discharge**: strikes every charged foe for 500% | **Mythical Beast Amber**: can't be hurt, double attack speed and damage, nonstop bolts |
| Glacial Retainer | Three piercing ice spears; freeze on every 3rd attack | **Frost Calm**: freezing wave for 1400% | **Ice Fall**: shatters enemy shots, and ice blocks crush foes |
| Perfect Sphere Bride | Fan of construct shards plus a construct lance | **True Sphere**: 3000% plus 5% max HP on the toughest foe | **Chamber of Perfection**: can't be hurt, and every foe takes damage nonstop |
| Thousand-Year Mind | Homing poison spirits plus an anti-gravity pulse | **Maximum Spiral**: spiralling beam for 2000% | **Thousand-Year Cradle**: every foe held in place and damaged nonstop |
