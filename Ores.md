Voluminous Energy adds a few ores into the game. Most of these ores have important uses that are necessary as you progress through Voluminous Energy.

Voluminous Energy adds two types of features that place ores in the game: Ore Blobs and Deposits. Ore Blobs are conceptually the same as the blobs present in Vanilla, these are often incorrectly referred to as "veins" (veins are actually long ore trails usually featuring a few raw blocks) and consist of a small clustering of ore blocks, usually in stone or deepslate. Deposits are larger "deposits" of ore that contain the normal material ore on the edges/outer shell of the deposit, with the majority of the deposit consisting of a raw block version of the material. Deposits exist for Copper, Iron, Gold, Bauxite, Cinnabar, Galena, Rutile, and Eighzo.

# Overview

# Properties of the ore blocks
These oreblock properties should be consistent from 1.17.1 through 1.19:

| Ore       | Tool Tag                          | Material Tag                                 | Ore Bearing Ground                                                             |
|-----------|-----------------------------------|----------------------------------------------|--------------------------------------------------------------------------------|
| Saltpeter | minecraft:blocks/mineable/shovel  | forge:blocks/needs_wood_tool                 | forge:ore_bearing_ground/colorless_sand <br> forge:ore_bearing_ground/red_sand |
| Bauxite   | minecraft:blocks/mineable/pickaxe | minecraft:blocks/needs_stone_tool            | minecraft:stone_ore_replaceables <br> minecraft:deepslate_ore_replaceables     |
| Cinnabar  | minecraft:blocks/mineable/pickaxe | minecraft:blocks/needs_iron_tool             | minecraft:stone_ore_replaceables <br> minecraft:deepslate_ore_replaceables     |
| Galena    | minecraft:blocks/mineable/pickaxe | minecraft:blocks/needs_iron_tool             | minecraft:stone_ore_replaceables <br> minecraft:deepslate_ore_replaceables     |
| Rutile    | minecraft:blocks/mineable/pickaxe | minecraft:blocks/needs_diamond_tool          | minecraft:stone_ore_replaceables <br> minecraft:deepslate_ore_replaceables     |
| Eighzo    | minecraft:blocks/mineable/pickaxe | voluminousenergy:blocks/needs_nighalite_tool | forge:ore_bearing_ground/end_stone                                             |

# Ore blob placements

## 1.19-0.3
In 1.19, due to the complete replacement of the `BiomeLoadingEvent` with Biome Modifiers, ore generation has been reworked. There are also balancing changes compared to 1.18.2. For example, in 1.19-0.3 versions, Bauxite is typically more common than Cinnabar.

[Up-to-date world generation entries can be found here for 1.19 for all features.](https://github.com/MikeTheShadow/VoluminousEnergy/tree/1.19-exp/src/main/resources/data/voluminousenergy/forge/biome_modifier)

| JSON entry                  | Whitelisted Biome tag           | Blacklisted Biome tag             | Triangular placement | Count | Bottom Anchor | Top Anchor | Rarity |
|-----------------------------|---------------------------------|-----------------------------------|----------------------|-------|---------------|------------|--------|
| bauxite_ore_beach           | `minecraft:is_beach`                | none                              | true                 | 8     | 62            | 92         | 0      |
| bauxite_ore_mountain_high   | `minecraft:is_mountain`             | `forge:is_snowy`                  | true                 | 9     | 208           | 256        | 0      |
| bauxite_ore_mountain_medium | `minecraft:is_mountain`             | `forge:is_snowy`                  | true                 | 6     | 144           | 196        | 0      |
| bauxite_ore_mountain_low    | `minecraft:is_mountain`             | `forge:is_snowy`                  | true                 | 10    | 96            | 140        | 0      |
| bauxite_ore_overworld       | `minecraft:is_overworld`            | none                              | false                | 10    | 10            | 60         | 0      |
| cinnabar_ore_beach          | `minecraft:is_beach`                | none                              | true                 | 2     | 62            | 92         | 1      |
| cinnabar_ore_mountains      | `minecraft:is_mountain`             | none                              | true                 | 7     | 102           | 292        | 0      |
| cinnabar_ore_overworld      | `minecraft:is_overworld`            | none                              | false                | 9     | -64           | 320        | 0      |
| eighzo_ore_end              | `minecraft:is_end`                  | none                              | false                | 3     | 10            | 36         | 0      |
| galena_ore_overworld        | `minecraft:is_overworld`            | none                              | false                | 3     | -48           | 12         | 0      |
| rutile_ore_overworld        | `minecraft:is_overworld`            | none                              | false                | 3     | -64           | -32        | 0      |
| saltpeter_ore_badlands      | `minecraft:is_badlands`         | `minecraft:is_beach`,`forge:is_water` | true                 | 1     | 55            | 77         | 10     |
| saltpeter_ore_hot_sandy     | `forge:is_hot`,`forge:is_sandy` | `minecraft:is_beach`,`forge:is_water` | false                | 4     | 55            | 320        | 0      |

NOTE: The biome must be tagged with ALL whitelisted tags (comma separated) to be added to the biome. If the biome is tagged with AT LEAST ONE of the blacklisted tag, the ore blob will not generate in that biome.

NOTE: Before v1.19-0.3.1.0 Forge namespaces (`forge:`) were used for tags: `is_overworld`, `is_beach`, `is_mountain`, and `is_end`. These tags were switched to use `minecraft:` after Forge 41.0.80 removed these tags (See Forge PR #8711).

## 1.18.2-0.3
This version is almost identical to how it was in the Betas for 1.18.1, with the exception that sand tags have been updated to respect how they work in Forge. As in, Colourless Sand and Red Sand are considered a subset of sand.

| Ore       | Weight<br>/Count | Bottom Anchor | Top Anchor | Size | Discard | Tool Tag                          | Material Tag                                 | Biome Attributes                             | Ore Bearing Ground                                                             |
|-----------|------------------|---------------|------------|------|---------|-----------------------------------|----------------------------------------------|----------------------------------------------|--------------------------------------------------------------------------------|
| Saltpeter | 4                | 55            | 320        | 33   | 0       | minecraft:blocks/mineable/shovel  | forge:blocks/needs_wood_tool                 | BiomeCategory.DESERT <br> BiomeCategory.MESA | forge:ore_bearing_ground/sand/colorless_sand <br> forge:ore_bearing_ground/sand/red_sand |
| Bauxite   | 16               | 10            | 60         | 8    | 0       | minecraft:blocks/mineable/pickaxe | minecraft:blocks/needs_stone_tool            | Not Nether or End                            | minecraft:stone_ore_replaceables <br> minecraft:deepslate_ore_replaceables     |
| Cinnabar  | 9                | 1             | 320        | 6    | 0       | minecraft:blocks/mineable/pickaxe | minecraft:blocks/needs_iron_tool             | Not Nether or End                            | minecraft:stone_ore_replaceables <br> minecraft:deepslate_ore_replaceables     |
| Galena    | 3                | -48           | 12         | 6    | 0       | minecraft:blocks/mineable/pickaxe | minecraft:blocks/needs_iron_tool             | Not Nether or End                            | minecraft:stone_ore_replaceables <br> minecraft:deepslate_ore_replaceables     |
| Rutile    | 3                | -64           | -32        | 4    | 0.75    | minecraft:blocks/mineable/pickaxe | minecraft:blocks/needs_diamond_tool          | Not Nether or End                            | minecraft:stone_ore_replaceables <br> minecraft:deepslate_ore_replaceables     |
| Eighzo    | 1                | 1             | 36         | 4    | 1       | minecraft:blocks/mineable/pickaxe | voluminousenergy:blocks/needs_nighalite_tool | BiomeCategory.THEEND                         | forge:ore_bearing_ground/end_stone                                             |

## 1.18.1-0.3 Betas
Starting with 1.18.1-0.3, newer 1.18(.1) features and tags added in Forge 39.0.18 are now used in ore generation of Voluminous Energy ores.
This includes the usage of the new Discard mechanic, which discards (regular) ore blobs that are exposed to air (instead of completely surrounded by stone), and uses tags for ore-bearing grounds for better interoperability. 


| Ore       | Weight<br>/Count | Bottom Anchor | Top Anchor | Size | Discard | Tool Tag                          | Material Tag                                 | Biome Attributes                             | Ore Bearing Ground                                                             |
|-----------|------------------|---------------|------------|------|---------|-----------------------------------|----------------------------------------------|----------------------------------------------|--------------------------------------------------------------------------------|
| Saltpeter | 4                | 55            | 320        | 33   | 0       | minecraft:blocks/mineable/shovel  | forge:blocks/needs_wood_tool                 | BiomeCategory.DESERT <br> BiomeCategory.MESA | forge:ore_bearing_ground/colorless_sand <br> forge:ore_bearing_ground/red_sand |
| Bauxite   | 16               | 10            | 60         | 8    | 0       | minecraft:blocks/mineable/pickaxe | minecraft:blocks/needs_stone_tool            | Not Nether or End                            | minecraft:stone_ore_replaceables <br> minecraft:deepslate_ore_replaceables     |
| Cinnabar  | 9                | 1             | 320        | 6    | 0       | minecraft:blocks/mineable/pickaxe | minecraft:blocks/needs_iron_tool             | Not Nether or End                            | minecraft:stone_ore_replaceables <br> minecraft:deepslate_ore_replaceables     |
| Galena    | 3                | -48           | 12         | 6    | 0       | minecraft:blocks/mineable/pickaxe | minecraft:blocks/needs_iron_tool             | Not Nether or End                            | minecraft:stone_ore_replaceables <br> minecraft:deepslate_ore_replaceables     |
| Rutile    | 3                | -64           | -32        | 4    | 0.75    | minecraft:blocks/mineable/pickaxe | minecraft:blocks/needs_diamond_tool          | Not Nether or End                            | minecraft:stone_ore_replaceables <br> minecraft:deepslate_ore_replaceables     |
| Eighzo    | 1                | 1             | 36         | 4    | 1       | minecraft:blocks/mineable/pickaxe | voluminousenergy:blocks/needs_nighalite_tool | BiomeCategory.THEEND                         | forge:ore_bearing_ground/end_stone                                             |

## 1.17.1 and 1.18-0.2
In 1.17, for preparation for 1.18, the ore generation system in Minecraft has been overhauled along with the management of tool tiers.

Feature generation is now generated uniformly (triangularly is supported in 1.18) between a top vertical anchor (maximum y-value), and a bottom anchor (minimum y-value) and will generate between these anchored y-values. 

"Harvest levels" no longer exist. Changing them in the config file (if it's still present in the version you're using) is futile, as only when loading Voluminous Energy in an IDE and running the DataGen task will consider these values (which will require you to create a new jar file). 0.2 versions for 1.17 and 1.18 may still have these entries in the Config file and should be ignored if you're not compiling a new jar file. If you're looking to modify the "Harvest Level" in 1.17+ Since these are tags, you'll need to use a mod that can edit tags or (I think, this is speculation) use a data pack and set the replace value to true for each material tag listed in the table below, but you'll need to retag every block in the game that uses these tags when creating your JSON or else those blocks may end up untagged when using your datapack. 

Here is the updated table using the attributes present in 1.17.1:
| Ore       | Weight<br>/Count | Bottom Anchor | Top Anchor | Size | Tool Tag                          | Material Tag                                 | Biome Attributes                  | Spawns in      |
|-----------|--------|---------------|------------|------|-----------------------------------|----------------------------------------------|-----------------------------------|----------------|
| Saltpeter | 4      | 55            | 256        | 33   | minecraft:blocks/mineable/shovel  | forge:blocks/needs_wood_tool                 | Desert, Badlands, Eroded Badlands | Sand, Red Sand |
| Bauxite   | 16     | 10            | 60         | 8    | minecraft:blocks/mineable/pickaxe | minecraft:blocks/needs_stone_tool            | Not Nether or End                 | Stone          |
| Cinnabar  | 9      | 1             | 256        | 6    | minecraft:block/mineable/pickaxes | minecraft:blocks/needs_iron_tool             | Not Nether or End                 | Stone          |
| Rutile    | 3      | 1             | 16         | 4    | minecraft:blocks/mineable/pickaxe | minecraft:blocks/needs_diamond_tool          | Not Nether or End                 | Stone          |
| Galena    | 3      | 12            | 32         | 6    | minecraft:blocks/mineable/pickaxe | minecraft:blocks/needs_iron_tool             | Not Nether or End                 | Stone          |
| Eighzo    | 1      | 1             | 36         | 4    | minecraft:blocks/mineable/pickaxe | voluminousenergy:blocks/needs_nighalite_tool | End                               | End Stone      |
## 1.16.5 and earlier
| Ore       | Weight | Bottom Offset | Height Offset | Maximum Height | Cluster Size | Harvest Level | Light Level | Tool    | Biome attributes | Spawns in |
|-----------|:-------|:--------------|:--------------|:---------------|:-------------|:--------------|:------------|:--------|:----------|:---|
| Saltpeter | 4      | 55            | 0             | 256            | 33           | 1             | 0           | Shovel  | Desert, Badlands, Eroded Badlands | Sand, Red Sand |
| Bauxite   | 16     | 10            | 0             | 60             | 8            | 1             | 0           | Pickaxe | Not Nether or End | Stone |
| Cinnabar  | 9      | 1             | 0             | 256            | 6            | 2             | 0           | Pickaxe | Not Nether or End | Stone |
| Rutile    | 3      | 1             | 0             | 16             | 4            | 3             | 0           | Pickaxe | Not Nether or End | Stone |
| Galena    | 3      | 12            | 0             | 32             | 6            | 2             | 4           | Pickaxe | Not Nether or End | Stone |
| Eighzo    | 1      | 0             | 0             | 36             | 4            | 5             | 0           | Pickaxe | End | End Stone |


# Bauxite Ore
Bauxite Ore is an important ore in Voluminous Energy. It is the chief ore of Aluminum. As a chief ore, Bauxite needs to be processed using the Electrolyzer to break Bauxite into its elemental components. Bauxite may also contain trace amounts of Rutile or even pure Titanium.

Bauxite Ore by default spawns between Y60 and Y10, and it has a default cluster size of 8.

# Cinnabar Ore
Cinnabar Ore is the chief ore of Mercury, but it can also be useful as a source of Sulfur. Cinnabar spawns at any Y-level and it has a default cluster size of 6.

# Galena Ore
Galena is the chief ore of Lead and Silver. It glows slightly with a light level of 4 (this can be customized in the config file). By default, Galena spawns between Y32 and Y12. It has a default cluster size of 6.

# Rutile Ore
Rutile is a rare ore, it is the chief ore of Titanium. By default, it spawns below Y12. It has a default cluster size of 4.

# Saltpeter Ore
Saltpeter Ore spawns in hot, dry, sandy areas such as Deserts. It spawns above Y55 and only spawns in the sand. It has a default cluster size of 33.

# Eighzo
Eighzo is a rare ore that spawns in the End. It spawns below Y36 and spawns in End Stone. It has a default cluster size of 4.