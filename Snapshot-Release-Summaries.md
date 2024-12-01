# 0.12.0-INDEV - SNAPSHOT 
Added a new block to crush raw ore into dust, ported the mod to NeoForge 1.21.1 for MCreator 2024.3. Fixed an issue with the kiln crafting system that I missed last update. Fixed another issue with piruff trees not spawning as dense as they used to. Also removed the beach biome for the time being due to datapack generation settings being broken compared to 1.20.6.

# 0.11.0-INDEV - SNAPSHOT 
New Eldenmoor Ocean biome, Piruff Door and Barrel items, Rose Quartz Shards, Piruff Carrot, Wild Piruff Carrots, and raw copper ore variations. New crafting station (Crafting Table) with recipes for Basic Tool and Stone Tables, and Piruff Stick. Added GUI updates and shift-click crafting. Reintroduced wind direction, temperature effects for rice crops, spoilage mechanics for items in barrels, and new spawn points and commands. Added block state variations, item tags, and localization for logs and crafting tables. Updates for copper textures, Recipe Helper, and tables GUI. Optimized chunk generation, improved Prairie Dogs spawning, and procedural changes for soil and beds. Adjusted moss colors and generation of cliffs, rice crops, and various plants. Resolved issues with kiln, wind direction, bed resets, biome generation, rice crop damage, and various crashes. Removed old biomes, vanilla crafting recipes, and Minecraft dirt/flower pot textures. Volcanic biome has generation issues, and rice crops are still in progress. Wild Piruff Carrots have silk touch and fortune effects, and the mod now requires the Mo Tool Tiers mod.

# 0.10.0-INDEV - SNAPSHOT 
### SEPTEMBER 1, 2024
New additions include Piruff Sticks from Piruff Leaves, crop and temperature settings, rice crop mechanics, and Rose Quartz items. Piruff Cups were added with tool table integration, along with config support for drink/food effects. Fixes addressed issues with grass blocks, Piruff Vines, Leaves, the temperature system, drops, tools, and damage. Changes were made to creative tab order, grass generation speed, and the temperature system, with some registry names updated. Unused loot tables, tile entity support, old temperature procedures, and max light requirements for crops were removed. Known issues involve Volcanic biome pre-generation. Additional notes include tall grass dropping rice seeds, Moss Carpet placement, and upcoming temperature config updates (#111).

# 0.9.0-INDEV - SNAPSHOT 
### AUGUST 4, 2024
New volcanic biome features have been added, along with a jigsaw structure for Prairie Dog Dens. Basic mechanics for a thirst system have been introduced, including a new overlay for thirst bar icons. The old volcanic biome features have been removed, and a fix has been implemented for Prairie Dogs that could previously walk while in the standing state. However, there is a known issue where crops are not growing at the moment.

# 0.8.0-INDEV - SNAPSHOT 
### JULY 1, 2024
In the latest update, several key changes have been implemented: a new Creative Tab has been added specifically for tool parts, enhancing organization within the inventory interface. Additionally, prairie dogs have been introduced into the game world as new creatures for players to interact with. To streamline gameplay and interface usability, tool parts have been relocated to this newly established tab. On the flip side, the update has seen the removal of old crop mechanics and temporary withdrawal of weed support, with potential for reintroduction in future updates. Known issues include crops currently not growing, possibly linked to recent changes, and minor behavioural quirks in prairie dogs, such as walking while in a standing state. These adjustments reflect ongoing efforts to refine gameplay mechanics and enhance player experience in subsequent iterations of the game.

# 0.7.0-INDEV - SNAPSHOT 
### JUNE 9, 2024
In this update, a new biome called Volcanic has been added along with Basalt and Marble block recipes to the Basic Stone Table. Various types of copper dust items and their corresponding blocks have been introduced, along with a recipe helper tool. Additionally, a system for unlocking recipes using scoreboards and functions has been implemented. Changes include renaming procedure names for the Basic Tool Table GUI and alterations to textures for Basalt, Polished Basalt, Piruff Logs, and Stripped Piruff Logs, including the replacement of Piruff Log textures.

# 0.6.0-INDEV - SNAPSHOT
### MAY 13, 2024
In this update, the main focus was upgrading MCreator to the latest build (2024.1) and migrating from Minecraft Forge (1.20.1) to NeoForge (1.20.4). The source code has been reset to clean up unneeded files and fix merge errors between the two API versions.

# 0.5.0-INDEV - SNAPSHOT 
### MAY 8, 2024
In this update, several additions have been made to the game, including the remainder of marble blocks and new stone materials such as basalt, marble, and shale, each with subtypes like cobbled, mossy cobbled, polished, and raw. Additional features like buttons, pressure plates, slabs, stairs, and walls for these subtypes have been introduced. A basic stone table with recipes for marble, basalt, and shale has been included, with more to come later. A new command (/tob) has been added to aid with function scripts, alongside support for world temperature and wind speed for the Season Device, and the introduction of weather temperature and a temperature function. The temperature overlay has been removed, and temperature procedures have been adjusted to run via the "minecraft:tick" function tag rather than on world or player tick updates. The temperature system has been fixed and corrected.

# 0.4.0-INDEV - SNAPSHOT 
### APRIL 1, 2024
In this update, a new drill block has been added, now powered by Forge Energy. Alongside, new marble-themed blocks, including Marble, Polished Marble, Cobbled Marble, and Mossy Cobbled Marble, have been introduced. Ghost Berries, a new food item granting invisibility upon consumption, and Ghost Berry Bushes, found in the Piruff biome, have been added. Additionally, a Recipe Helper for the Basic Tool Table has been implemented. Bug fixes include addressing issues with beds causing block removal when facing south and player sleep not affecting world time in custom dimensions. Critical issues with Gradle loading have been resolved by adjusting GitHub files and reverting to backed-up files from a previous version. This will most likely be the last Forge version as MCreator's update is soon to be released for NeoForge.

# 0.3.0-INDEV - SNAPSHOT 
### MARCH 4, 2024
In the latest update, several new features have been introduced to the game: a dynamic world variable influenced by wind direction, speed, and temperature; new Piruff tree structures and vine blocks; the addition of moss blocks, moss carpets, and Piruff saplings; the inclusion of solar panel blocks, copper cables, and battery blocks; and updated textures for rice crops. These additions expand gameplay possibilities and enhance the overall experience for players.

# 0.2.0-INDEV - SNAPSHOT 
### FEBRUARY 3, 2024
In the latest update, several features and optimizations have been implemented in the game. Notable additions include a creative tab for various blocks, resources, tools, and decorations, as well as world variables like wind speed, direction, temperature, and season-based elements. Custom tool decor blocks, beds, hanging and ground lanterns, and a system for variable seasons and temperature have been incorporated. Additionally, new recipes for items like Kiln and Phosphorite Stone have been introduced, along with support for separate inventories in different dimensions. Fixes have been made for issues like season starting inaccuracies, incorrect block generation, and typo corrections. Lantern functionality has been improved to turn on and off based on specific times and can be set with right-click or shift + right-click actions.

# 0.1.0-INDEV - SNAPSHOT 
### JANUARY 1, 2024
The update brings a wealth of new content and mechanics to enrich gameplay. It introduces a new dimension alongside dirt and grass blocks, diverse flora such as aster, goldenrod, and wild indigo, and various terrain features including sand, stone, and fertile soil. Players can now explore grassland biomes, shrub variants, and encounter piruff trees and forests. Additionally, there are additions to resource gathering with pure coal ore, silk touch for bushes, and crystals, alongside agricultural expansions like rice crops and crop weeds. Crafting enthusiasts will appreciate new building materials like clay, bricks, and thatch blocks, as well as the introduction of the kiln multi-structure crafting station. Overall, these additions enhance the game's depth and offer players exciting new avenues for exploration and creativity.