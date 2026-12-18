# StartingChoices

![Starting Choices](https://raw.githubusercontent.com/SinisterEthan/StartingChoices/main/screenshots/banner.jpg)

A new character picks a starting class before anything else, gets that class's beginner gear and wakes up at a random spot in the Meadows.

## Recommended mods

StartingChoices works on its own, but it is best played alongside mods built around these classes:

- **RtD** mods, such as [RtDMMO](https://thunderstore.io/c/valheim/p/Soloredis/RtDMMO/) and [RtDLegends](https://thunderstore.io/c/valheim/p/Soloredis/RtDLegends/)
- **Dreanegade**'s mods, such as [Warrior Glory](https://thunderstore.io/c/valheim/p/Dreanegade/Warrior_Glory/), [Hunter Legacy](https://thunderstore.io/c/valheim/p/Dreanegade/Hunter_Legacy/) and [Magic Supremacy](https://thunderstore.io/c/valheim/p/Dreanegade/Magic_Supremacy/)
- [Eitrbound](https://thunderstore.io/c/valheim/p/OblitusEsMods/Eitrbound/) and [DualWeapons](https://thunderstore.io/c/valheim/p/OblitusEsMods/DualWeapons/), also by OblitusEs

## Features

- **Class picker on the first spawn:** a new character sees the picker first (the valkyrie intro is skipped). A Class Token in the inventory opens it again if the picker was closed.
- **Seven classes, all Meadows tier:** armor, weapons, food and building materials. Nothing in a kit goes past Meadows level.
- **Random Meadows spawn:** each new player starts somewhere else in the Meadows, at a configurable distance from the start temple. That spot becomes their respawn point in that world (a bed still wins).
- **Kits you can edit:** every kit lives in `BepInEx/config/StartingChoices/classes.yml`. Add, remove or change items (modded items too), or turn classes off.

## The classes

Every class also gets a hammer, a torch, 50 wood, 20 stone and 15 flint. Every class except the Warrior gets a stone axe.

| Class | Gear | Food |
|---|---|---|
| Tank | Hard leather cuirass, greaves and cap, deer hide cape, tower shield, club, flint spear | Health |
| Warrior | Quilted gambeson, leather trousers, wooden shield, rusty sword, flint axe | Health and stamina |
| Ranger | Woodsman's tunic, trousers, hood and cloak, bow, wood and flint arrows, flint knife. Steadier bow draw | Mostly stamina |
| Rogue | Shadow tunic, leggings and hood (quieter, harder to spot), deer hide cape, Flint Fangs (a pair of flint daggers) | Stamina |
| Mage | Apprentice robe, trousers and hood, Apprentice Staff (flame jet), Apprentice Wand (small magic bolts) | Eitr and stamina |
| Battle Mage | Scholar's coat and breeches, rusty sword, Ward Staff (a damage ward on you and nearby allies) | Eitr and health |
| Necromancer | Blood robe, skirt and hood, Drain Dagger (heals you for part of each hit), Bone Totem (calls up to two bone boars for two minutes) | Eitr, health and stamina |

## Screenshots

![Tank](https://raw.githubusercontent.com/SinisterEthan/StartingChoices/main/screenshots/tank.jpg)

![Warrior](https://raw.githubusercontent.com/SinisterEthan/StartingChoices/main/screenshots/warrior.jpg)

![Ranger](https://raw.githubusercontent.com/SinisterEthan/StartingChoices/main/screenshots/ranger.jpg)

![Rogue](https://raw.githubusercontent.com/SinisterEthan/StartingChoices/main/screenshots/rogue.jpg)

![Mage](https://raw.githubusercontent.com/SinisterEthan/StartingChoices/main/screenshots/mage.jpg)

![Battle Mage](https://raw.githubusercontent.com/SinisterEthan/StartingChoices/main/screenshots/battlemage.jpg)

![Necromancer](https://raw.githubusercontent.com/SinisterEthan/StartingChoices/main/screenshots/necromancer.jpg)

## Install

Install with r2modman, Thunderstore Mod Manager or Gale. For a manual install, put `Starterclass.dll` in `BepInEx/plugins`. It needs BepInExPack_Valheim, Jotunn and YamlDotNet.

Every player needs the mod: the Class Token and the class gear are new items.

## Configuration

Restart the game after changing anything. Every file here is per player, on the client: on a server, give everyone the same files.

### Mod config: `BepInEx/config/OblitusEs.StartingChoices.cfg`

| Section | Setting | Default | What it does |
|---|---|---|---|
| General | `OpenPickerOnFirstSpawn` | true | Open the class picker when a new character first spawns. |
| General | `ConsumeTokenOnPick` | true | Remove the Class Token once a class is picked. |
| General | `AllowReselect` | false | Let a character use a Class Token again; each pick gives that class's gear again. |
| General | `TeleportOnReselect` | false | Picking again also moves you to a new random spawn. |
| General | `IncludeExistingCharacters` | false | Give a token to characters made before the mod was installed. |
| General | `RemoveVanillaStartItems` | true | No vanilla rag clothes; new characters get only the token, then their kit. |
| General | `HideWorldBeforePick` | true | Dark screen behind the picker until you stand at your spawn. |
| General | `SkipValkyrieIntro` | true | No Valkyrie flight for new characters. |
| General | `PickerScale` | 0 | Picker size: 0 fits the screen, otherwise a fixed scale. |
| General | `UpdateDefaultClassesFile` | true | Replace an older default `classes.yml` (yours is kept as `classes.yml.bak`). |
| Spawn | `RandomSpawn` | true | Move a new character to a random spot after picking. Off: the normal spawn. |
| Spawn | `SpawnCenter` | StartTemple | Where distances are measured from: `StartTemple`, `WorldCenter` or `"x, z"`. |
| Spawn | `SpawnBiomes` | Meadows | Biomes the random spawn may pick, comma separated. |
| Spawn | `MeadowsSpawnMinRadius` | 200 | Nearest distance from the centre, in metres. |
| Spawn | `MeadowsSpawnMaxRadius` | 1500 | Furthest distance from the centre, in metres. |
| Spawn | `SetSpawnPointToClassSpawn` | true | After death, respawn at the class spawn instead of the start temple. A bed still wins. |
| Spawn | `SpawnMaxAttempts` | 200 | Random spots tried before giving up and staying at the start temple. |
| Spawn | `SpawnMinHeightAboveWater` | 2 | Metres above sea level; keeps out lakes, rivers and shore. |
| Spawn | `SpawnMaxSlope` | 2.5 | Largest height difference over 4 m; keeps out cliffs. |
| Gear | `CraftableGear` | false | Let the class gear be crafted, with the recipes in `gear.yml`. |
| Gear | `PovArmourStaysArmour` | true | Path of Valheiman: the starter armor stays plain armor. |
| Gear | `KeepOwnSpellCosts` | true | Path of Valheiman: the staffs, wand and totem keep this mod's costs. |
| Gear | `DrainDaggerLifesteal` | 0.2 | Share of each drain dagger hit that heals you. |
| Gear | `DrainDaggerScale` / `DrainDaggerHoldOffset` | 1.15 / -0.03 | Skull knife size, and its grip in the hand. |
| Gear | `DaggerHolsterOffset` | 0.25, -0.12, -0.03 | Where the sheathed flint daggers hang. |
| Gear | `SummonDamageMultiplier` | 0.5 | Bone boar damage compared to a normal boar. |
| Gear | `SummonBonusDamage` | 2 | Flat damage the bone boar adds to each hit. |
| Gear | `MaxSummons` | 2 | How many bone boars one player can have at once. |
| Balance | `FlameTicksPerSecond` | 4 | Apprentice Staff: flame hits per second while held. |
| Balance | `FlameReach` | 9 | Apprentice Staff: flame reach, in metres. |
| Balance | `FlameSetsOnFire` | true | Apprentice Staff: sets what it hits burning. |
| Balance | `WandBoltSpeed` / `WandBoltRange` | 30 / 30 | Apprentice Wand: bolt speed (m/s) and range (m). |
| Balance | `WardAbsorb` / `WardAbsorbPerSkill` | 30 / 0.5 | Ward Staff: damage soaked, plus extra per skill level. |
| Balance | `RogueStealthModifier` / `RogueNoiseModifier` | -0.25 / -0.25 | Shadow Tunic: harder to spot, and quieter. |
| Balance | `RangerBowStaminaModifier` | -0.1 | Woodsman's Tunic: bow draw stamina. |
| Balance | `BoneBoarHealth` / `BoneBoarSeconds` | 60 / 120 | Bone boar health, and how long it stays. |
| Balance | `BoarGuardRadius` / `BoarLeashRadius` | 15 / 22 | Bone boar: attacks enemies this close to you, gives up past this distance. |
| Balance | `BoarFollowDistance` / `BoarRunDistance` / `BoarTeleportDistance` | 3 / 8 / 60 | Bone boar: how it follows you. |
| Debug | `VerboseLog` | false | Extra log lines. |

### Item numbers: `gear_defaults.yml` and `gear.yml`

Both files are in `BepInEx/config/StartingChoices/`.

`gear_defaults.yml` lists every item this mod adds, with its numbers:
- damage, armor, durability and weight
- movement and eitr regen
- attack cost in stamina, eitr and health
- food values
- crafting recipe

It is rewritten on every start, so don't edit it. Copy the blocks you want to change into `gear.yml` and edit them there. Anything you leave out keeps the mod's value.

```yaml
items:
  SC_RustySword:
    damage: { slash: 14 }
    durability: 200
  SC_ApprenticeStaff:
    damage: { fire: 3 }        # per flame hit
    attack_eitr: 1.5           # per flame hit
  SC_TankArmor:
    armor: 4                   # never below 1
    movement: -0.02
  SC_MushroomBroth:
    food: { health: 12, eitr: 30, duration: 1500 }
    recipe: { station: piece_cauldron, level: 1, items: { Mushroom: 3, Raspberry: 2 } }
```

Recipes are only used when `CraftableGear` is on. Materials from other mods work in recipes too.

### Custom kits: `classes.yml`

Also in `BepInEx/config/StartingChoices/`. Each class lists its items by prefab name. Any item works, including items from other mods. A name that isn't found is skipped, with a warning in the log. `common_items` go to every class.

```yaml
  - id: ranger
    display_name: Ranger
    items:
      - { prefab: OtherMod_HunterBow, equip: true }   # an item from another mod: use its prefab name
      - { prefab: ArrowFlint, amount: 60 }
      - { prefab: ArmorLeatherChest, quality: 2, equip: true }
    spawn: { min_radius: 300, max_radius: 900, center: StartTemple, biomes: "Meadows" }
```

`spawn` is optional. Leave it out to use the Spawn settings above.

Console commands (with devcommands): `sc_list`, `sc_pick <class>`, `sc_reset`, `sc_reload`, and `sc_showcase <class>` for screenshots (puts on that class's armor and weapons, turns you to face the camera and hides the HUD; `sc_showcase off` ends it).

## Compatibility

- **Path of Valheiman:** the starter armor stays plain armor (`PovArmourStaysArmour`). The staffs, wand and totem keep this mod's own costs (`KeepOwnSpellCosts`).
- **Servers with ValheimEnforcer or similar version checks:** update the pack and the server together.

## Coming from Starterclass

StartingChoices used to be called Starterclass. On the first start, your settings, your `classes.yml` and each character's chosen class carry over by themselves. The old files are left in place. Settings from StartingChoices 0.1.0 (`com.oblitus.startingchoices.cfg`) carry over the same way into `OblitusEs.StartingChoices.cfg`. Remove an old Starterclass or StartingChoices dll if it is still installed: while both are there, StartingChoices stays off and says so in the log.

## Credits

Made by OblitusEs. The class gear is built from Valheim's own items, repainted and reshaped.

## Feedback

Bugs, ideas and questions: [OblitusEs mods Discord](https://discord.gg/NYysUcywHZ).
