<p align="center"><img src="assets/banner.png" alt="Sinful Suns — a Doom II total conversion"></p>

# Sinful Suns

**A Doom II total conversion built from a short-story collection about eight dead alien civilizations.**

Eight races each fell to a different sin: despair, gluttony, lust, envy, sloth, greed, wrath and pride. In this conversion their remains are revived as Hell's troops. Every monster, weapon and ammo pickup replaces a vanilla Doom II one, using only creatures, tools and lore from the stories.

<p align="center"><img src="assets/cover.png" width="460" alt="Sinful Suns cover art: a black sun ringed by eight dead suns"></p>

> **You need a Doom II IWAD** (`DOOM2.WAD`) and **[GZDoom](https://zdoom.org/downloads) 4.10 or newer**. [Freedoom: Phase 2](https://freedoom.github.io/) also works. No Doom assets are included in this repository.

---

## Contents

| Path | What it is |
|---|---|
| `story/sinfulSuns.doc` | The story draft. Eight stories, one per sin, plus a prologue and epilogue. This is the only source of lore for the mods. |
| `bestiary/Sinful_Suns_bestiary.pdf` | The illustrated bestiary: eight cards, one per species (I Despair to VIII Pride). |
| `bestiary/Sinful_Suns_arsenal.pdf` | The arsenal: nine cards in the same style, one per weapon. |
| `bestiary/Sinful_Suns_scripture.pdf` | The scripture cards: eight cards pairing each species' angelic vision and demonic counterpart with King James Version verses. Part of the expanded lore, not the collection. |
| `mods/sinfulsuns_monsters.pk3` | **Mod 1.** The monster total conversion: 20 monsters with 8-direction sprites. |
| `mods/sinfulsuns_weps.pk3` | **Mod 2.** The weapon total conversion: 9 weapons, ammo, pickups and a player class. |
| `src/monsters/` | Mod 1 source: ZScript, sound map and the 3D art pipeline. |
| `src/weapons/` | Mod 2 source: ZScript, sound map, sprites and the art pipeline. |
| `src/scripture/bible.py` | Script that draws the scripture cards (needs the art pipeline in `src/monsters/art-source`). |
| `src/cover/cover.py` | Script that draws the cover and banner. |
| `assets/` | Cover art, banner and gallery images used by this README. |

## Quick start

```
gzdoom -iwad DOOM2.WAD -file mods/sinfulsuns_monsters.pk3 mods/sinfulsuns_weps.pk3
```

Either mod runs on its own. Load them in the order shown. Both replace vanilla actors, so they should not be combined with other total conversions.

To spawn things from the console, use `summon` with a class name from the tables below (for example `summon BloatedCrag`).

---

## Mod 1: the monsters

**20 monsters, each replacing a Doom II monster in the same combat role.** Hit points and hitboxes stay close to the originals, so existing maps play the way they were designed. The monsters come from the eight species in the collection, with variants (juveniles, elders, corrupted forms, machines) where there weren't enough species.

<p align="center"><img src="assets/monsters.png" width="800" alt="All 20 monsters, rendered from 3D models"></p>

### Roster

| Replaces | Monster | HP | Species | Notes |
|---|---|---|---|---|
| Zombieman | Pizon Clanner | 20 | Pizon (Despair) | Shredder sliver. Ambush-placed ones sleep folded and wake slowly. |
| Shotgun Guy | Pizon Purger | 30 | Pizon | Three slivers per blast. Less eager to fire at long range. |
| Heavy Weapon Dude | Pizon Hunter-killer | 70 | Pizon (machine) | Sustained shredder fire. |
| Wolfenstein SS | Pizon Servitor Drone | 50 | Pizon (machine) | Rivet burst. Can rebuild one dead Hunter-killer. |
| Imp | Fallit Fire-bearer | 60 | Fallit (Lust) | Marsh-gas fireball or claw. Once per life, a false distress signal alerts monsters. |
| Demon | Fallit Ravener | 150 | Fallit (corrupted) | Mindless rusher. |
| Spectre | Juvenile Slatworm | 150 | Slatworm (Sloth) | Hidden in dust until it rears. Takes 50% more damage while reared. |
| Lost Soul | Lancer | 100 | Rav ancestor (Greed) | Flying charger with a visible vent-flare warning. |
| Cacodemon | Rav | 400 | Rav | Jamming shriek, spear pass. Sends a phantom sound from elsewhere when alerted. |
| Pain Elemental | Corrupted Floater Calf | 400 | Floater | Releases larvae (six at most). Lightning cage when hurt. |
| Revenant | Garçon Infiltrator | 300 | Garçons (Envy) | Homing nanoswarms and claws. |
| Hell Knight | Garden Razor-bearer | 500 | The Garden (Wrath) | Caustic packets and glass razors. |
| Baron of Hell | Garden Fratricide Elder | 1000 | The Garden | Two packets per volley. Eats dead Razor-bearers to heal 200. |
| Mancubus | Bloated Crag | 600 | Crag (Gluttony) | Isotope bolt volleys. Goes critical on death and blasts everything nearby. |
| Arachnotron | Garçon Station Keeper | 500 | Garçons | Rapid plasma. Guards its post and returns to it. |
| Arch-vile | Lightbringer Throwback | 700 | Lightbringers (Pride) | Unmaking flare (break line of sight). Raises the dead. |
| Spider Mastermind | The Long-dreamer | 3000 | Pizon | Sustained fire. At half health it dreams for 4 s at half damage and wakes two Clanners. |
| Cyberdemon | The Primary | 4000 | Garçons | Breaching charges. At half health a plea turns nearby garçons on each other for 5 s. |
| Commander Keen | Hanging Sleeper | 100 | Pizon | Harmless, as Keen is. Kill them all to open the door. |
| Icon of Sin | Hell | 250 | The Lightbringers' dimension | A sinful sun spawns monsters. Same boss mechanics as the original. |

All attacks have readable warnings (a visible wind-up, a sound cue or both). Attack, behavior and sound details beyond the stories were invented and are labeled that way in the design notes.

### Class names for `summon`

`PizonClanner`, `PizonPurger`, `PizonHunterKiller`, `PizonServitorDrone`, `FallitFireBearer`, `FallitRavener`, `JuvenileSlatworm`, `Lancer`, `Rav`, `FloaterCalf`, `GarconInfiltrator`, `GardenRazorBearer`, `GardenFratricideElder`, `BloatedCrag`, `GarconStationKeeper`, `LightbringerThrowback`, `TheLongDreamer`, `ThePrimary`, `HangingSleeper`, `HellMind`.

### Art

All sprites are original renders: each monster is a small 3D model (ellipsoids and triangles) rendered by a Python script from 8 directions with walk, attack, pain, death, gib and special frames. About 1,600 images, plus projectile and effect sprites. The eight bestiary cards were the design reference.

### Known limitations

- Sounds are stand-ins taken from the IWAD (`SNDINFO` maps each new name, so you can swap in real files).
- Hell's face wall still uses the vanilla texture. Only the sprites are new.
- Tested on Freedoom 2 with GZDoom 4.14.2. Not yet playtested on MAP07 or MAP30.

---

## Mod 2: the weapons

**Nine weapons, replacing every standard Doom weapon, built from the tools and weapons the stories describe.** The premise (an invented framing): Heaven reaches out to a humble soul of quiet courage, and the Ledger lends it relics of the fallen. Each weapon keeps its slot's role, rhythm and ammo.

<p align="center"><img src="assets/arsenal.png" width="620" alt="The nine weapon cards"></p>

### Arsenal

| Slot | Weapon | Replaces | Ammo | Stats |
|---|---|---|---|---|
| 1 | Glass Razor | Fist | none | 2–20 per stab, range 64. The pheromone packet multiplies this by 10. |
| 1 | Plasma Torch | Chainsaw | none | 2–20 every 4 tics. Builds heat; vents at 100 for 70 tics. |
| 2 | Rivet Driver | Pistol | magazine | 5–15 per rivet. A tap fires one, and holding fires a 3-rivet burst. |
| 3 | Seed Caster | Shotgun | 1 pod | 7 seeds × 5–15. Hit monsters glow for 5 s. |
| 3 | Caustic Sprayer | Super Shotgun | 2 pods | 20 droplets × 5–15 within 512 units, then a 5 s burn. |
| 4 | Shredder Rifle | Chaingun | magazine | 3–15 per sliver. Spins up from about 4 to 12 shots a second. |
| 5 | Breaching Charge Launcher | Rocket Launcher | 1 charge | Speed 14, direct 20–160, blast 128 over radius 160. |
| 6 | Ion Carbine | Plasma Rifle | 1 cell | 5–40 per bolt. After 30 shots in one burst, bolts become 8–64. |
| 7 | Creation Engine | BFG 9000 | 40 cells | As the BFG: 100–800 core and 40 rays at everything in view. |

You start with the Rivet Driver, the Glass Razor and 50 magazines (player class `SinPlayer`).

### Pickups

| Replaces | Becomes |
|---|---|
| Clip / Box of bullets | Rivet magazine / crate |
| Shells / Box of shells | Seed pods / crate |
| Rocket / Box of rockets | Breaching charge / stack |
| Cell / Cell pack | Isotope cell / pack |
| Berserk | Pheromone packet (switches to the razor, ×10 damage) |

### Mechanics

- **Plasma Torch:** heat builds while cutting, the flame turns white-hot at 60, and at 100 it vents for 70 tics. It cools by 1 per 2 tics when idle.
- **Seed Caster:** seeds mark hit monsters with a faint glow for 5 s (handled by an event handler).
- **Caustic Sprayer:** the burn deals 3 damage every 18 tics for 5 s and refreshes instead of stacking.
- **Shredder Rifle:** spin builds over 20 shots and bleeds off when you stop.
- **Ion Carbine:** the charge counter resets when you release the trigger.

### Art and tech notes

First-person sprites are renders of the same 3D models, with gloved hands and sleeves added. Weapon pickups use the same models, scaled down. Only the stats above and the pickups are in the first release.

### Known limitations

- Charges opening weak walls was planned but needs map support and is **not built**.
- Soulsphere and armor reskins are not included.
- Sounds are IWAD stand-ins mapped in `SNDINFO`.
- Tested with scripted behavior checks (ammo use, damage, heat, spin, glow, burn, pickup replacement), not a full playthrough.

---

## Expanded lore: scripture cards

In the expanded cosmology, the virtuous and corrupted of each race are reanimated as angels or demons, and the visions of the angelic ones indirectly inspired the Bible. Early witnesses described emissaries as wonders: a garçon became the ophanim, a slatworm a seraph, a Crag the burning bush. Each card pairs the angelic vision with a demonic counterpart and quotes both from the King James Version. The identifications are invented worldbuilding. The verses are real.

<p align="center"><img src="assets/scripture.png" width="820" alt="The eight scripture cards"></p>

---

## Source rules

The lore is limited to the collection:

1. Only creatures, tools and lore found in the stories.
2. Gameplay inventions (attack timings, sounds, new mechanics) are labeled **INVENTED** in the design notes.
3. Where the stories were silent, the design left a gap rather than borrowing from other works.

The bestiary documents each species' appearance, abilities, temperament, weaknesses and relationships, with a quote from the text.

## Building from source

Requires Python 3 with `numpy` and `pillow`.

```
# Monster sprites (about 3 minutes), then pack the mod
cd src/monsters/art-source && python3 build_art.py && mv sprites ..
cd .. && zip -r ../../mods/sinfulsuns_monsters.pk3 zscript.zs zscript sprites SNDINFO README.txt

# Weapon sprites (sprites for projectiles and effects are already included), then pack the mod
cd src/weapons/art-source && python3 fp.py && cp wsprites/* ../sprites/
cd .. && zip -r ../../mods/sinfulsuns_weps.pk3 zscript.zs mapinfo SNDINFO README.txt zscript sprites

# Cover and banner (needs the monster sprites built above)
cd src/cover && python3 cover.py
```

The `art-source` folders hold the renderer (`art.py`), the models and the frame tables. See each folder's `README.txt` for details.

## Credits and license

- **Story and setting:** Jave Harron (author listed in the document properties).
- **Mods, renders and documentation:** built with Claude (Anthropic).
- Requires Doom II or Freedoom; neither is included. Doom is a trademark of id Software.
- **License:** not chosen yet. Add a `LICENSE` file before publishing. Code and art can be licensed separately from the story.
