# Chests Config
Information for configuring custom chests in `chests.yml`.

## Pattern Templates
In `patterns`, you may specify recipe patterns to reuse throughout the rest of the config. This is useful if you're going to use a pattern more than once.

### Default Pattern Templates
```yml
patterns:
  surround:
    - OOO
    - OIO
    - OOO
  surround_dual:
    - CSC
    - SIS
    - CSC
```

## Chests
In `chests`, you may specify the custom chests that you want. The name of the configuration section (inside the `chests` section) is the id of your chest.

| Node | Required | Default Value | Explanation |
| ---- | -------- | ------------- | ----------- |
| `name` | **true** |  | The display name of your chest (color codes with `&` or `§` are allowed) |
| `permission` | false |  | The permission required to craft and place down this chest |
| `id` or `type` | false | `minecraft:chest` | The item & block type of the chest. See [here](https://github.com/xXAndrew28Xx/MoreStorage/wiki/Minecraft-Item-Type-Format) for info about the item type format. |
| `lore` | false |  | The lore of the chest item |
| `slots` or `rows` | **true** |  | The amount of slots (if not a multiple of 9, the user will be prevented from using the slots at the end of the row) or rows in the size of this chest |
| `recipe` | false |  | A recipe that can be used to craft this chest, use `recipes` for multiple recipes. See [this page](https://github.com/xXAndrew28Xx/MoreStorage/wiki/Recipe-Format) for recipe format. |
| `recipes` | false |  | Recipes that can be used for this chest, use `recipe` when only doing one recipe. see [this page](https://github.com/xXAndrew28Xx/MoreStorage/wiki/Recipe-Format) for recipe format. |
| `whitelist` | false |  | A list of item types ([id strings]((https://github.com/xXAndrew28Xx/MoreStorage/wiki/Minecraft-Item-Type-Format))) that this chest is only allowed store. (A defined whitelist will take precedence over a blacklist) |
| `blacklist` | false |  | A list of item types ([id strings]((https://github.com/xXAndrew28Xx/MoreStorage/wiki/Minecraft-Item-Type-Format))) that this chest **is not** allowed to store. |
| `blast-proof` | false | `false` | Whether this chest will be immune from explosions (from things like TNT and creepers).
| `require-top-clearance` | false | `true` | Whether this chest requires the block above to be not occluding (solid), to be able to opened |
| `allow-hoppers` | false | `true` | Whether to allow hoppers to work properly with this custom chest |

### Default Chests Config
```yml
patterns:
  surround:
    - OOO
    - OIO
    - OOO
  surround_dual:
    - CSC
    - SIS
    - CSC

chests:
  coal_chest:
    name: "&8&lCoal Chest"
    rows: 4
    recipes:
      normal:
        pattern: surround
        O: minecraft:coal
        I: minecraft:chest
  stone_chest:
    name: "&7&lStone Chest"
    rows: 5
    recipes:
      normal:
        pattern: surround
        O: minecraft:stone
        I: minecraft:chest
      upgrade:
        pattern: surround_dual
        C: minecraft:stone
        S: minecraft:stick
        I: chest:coal_chest
  iron_chest:
    name: "&lIron Chest"
    rows: 6
    recipes:
      normal:
        O: minecraft:iron_ingot
        I: minecraft:chest
        pattern: surround
      upgrade:
        pattern: surround_dual
        C: minecraft:iron_ingot
        S: minecraft:glass
        I: chest:coal_chest
  gold_chest:
    name: "&6Gold Chest"
    rows: 7
    recipes:
      normal:
        pattern: surround
        O: minecraft:gold_ingot
        I: minecraft:chest
      upgrade:
        pattern: surround_dual
        C: minecraft:gold_ingot
        S: minecraft:glass
        I: chest:iron_chest
  diamond_chest:
    name: "&b&lDiamond Chest"
    rows: 12
    recipes:
      normal:
        pattern:
          - GGG
          - GCG
          - DDD
        G: minecraft:glass
        C: chest:iron_chest
        D: minecraft:diamond
      upgrade:
        pattern:
          - GGG
          - DCD
          - GGG
        G: minecraft:glass
        C: chest:gold_chest
        D: minecraft:diamond
  obsidian_chest:
    name: "&5&lObsidian Chest"
    rows: 12
    blast-proof: true
    recipes:
      normal:
        pattern: surround
        O: minecraft:obsidian
        I: chest:diamond_chest
```