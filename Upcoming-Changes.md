# UPCOMING (September 1st, 2024)
### ADDED
- Added Piruff Sticks, now part of drops for Piruff Leaves.
- Added crop settings config file and settings.
- Added basic growth, health and damage mechanics for rice crops through config settings.
- Added advanced mechanics for rice crops for water and light.
- Added temperature support for both local and global sides.
- Added global temperature support for wind, time, weather, and season.
- Added local temperature support for height, snowfall and biome.
- Added biome temperature tags which categorize biome temperature.
- Added local temperature support for blocks, players and entities.
- Added settings config file with some temperature settings.
- Added placement condition for Moss Carpet so that it helps with mining Piriff trees.
- Added Rose Quartz Block, Rose Quartz Budding, and Rose Quartz Cluster.
- Added Piruff Cup, and Piruff Water Cup.
- Added Piruff Cup to the Basic Tool Table.
- Added config support for drink/food effects.

### FIXED
- Fixed some cases of grass turning to dirt when they should haven't.
- Fixed Piruff Vines being able to float.
- Fixed Piruff Leaves not dropping saplings or sticks.
- Fixed some issues with the grass block spamming console.
- Fixed issues with the old temperature system.
- Fixed tall grass always dropping seeds.
- Fixed the issue of wooden sickels not working correctly.
- Fixed issue where tall grass would not drop loot when broken by hand.
- Fixed issue with dehydration damage damaging armor items.

### CHANGES
- Changed the creative tab ordering and organized the tabs.
- Changed grass block plant generation speed.
- Changed and redesigned the entire temperature system.
- Changed some function registry names to follow a specific name system.

### REMOVED
- Removed unused loot tables for Rice Crops.
- Removed tile entity support for Grass Blocks.
- Removed old temperature procedures, things may have broken.
- Removed maximum light requirement for crops.

### KNOWN ISSUES
- The Volcanic biome has some pre-generation issues regarding features. It may be a Minecraft-related issue.

### NOTES
- Tall grass now has a 1 in 8 chance of dropping rice seeds.
- Rice crops do not take damage for the first blockstate stage.
- Moss Carpet now requires a solid top face of the block to be placed.
- Settings config file may be restructured or removed in the future.
- Additional temperature configuration is planned at a later date as seen in this discussion [#111](https://github.com/MCreator-Examples/Tale-of-Biomes/discussions/111)

# TASKS
### CROP DAMAGE SYSTEM
- [x] Add rice crop water requirement.
- [x] Add rice crop light requirement.
- [ ] Add rice temperature requirement.
- [ ] Add rice crop fertilizer requirement.
- [ ] Add rice crop pH requirement.
- [ ] Add rice crop diseases.
### CROP GROWTH SYSTEM
- [ ] Add growth mechanics if the plant is not taking damage.
### CROP ITEM QUALITY
- [ ] Add a thee level item quality for rice.