# UPCOMING (September 1st, 2024)
### ADDED
- Added Piruff Sticks, now part of drops for Piruff Leaves.
- Added growth_time, max_health, and damage_time rice crop config settings.
- Added basic growth, health and damage mechanics for rice crops through config settings.
- Added temperature support for both local and global sides.
- Added global temperature support for wind, time, weather, and season.
- Added local temperature support for height and biome.
- Added biome temperature tags which categorize biome temperature.
- Added local temperature support for blocks, players and entities.

### FIXED
- Fixed some cases of grass turning to dirt when they should haven't.
- Fixed Piruff Vines being able to float.
- Fixed Piruff Leaves not dropping saplings or sticks.
- Fixed some issues with the grass block spamming console.

### CHANGES
- Moss Carpet now requires a solid face under it to be placed.
- Tall grass and flowers have slower generations on natural grass blocks.
- Reworked the temperature system.

### REMOVED
- Removed unused loot tables for Rice Crops.
- Removed tile entity support for Grass Blocks.
- Removed old temperature procedures, things may have broken.

### KNOWN ISSUES
- The volcanic biome has some pre-generation issues regarding features.
- In some cases, the PlayerTemperatureProcedure.java causes functions not to work.
- World temperature is not working as it should.

# TASKS
### CROP DAMAGE SYSTEM
- [x] Add rice crop water requirement.
- [ ] Add rice crop light requirement.
- [ ] Add rice crop fertilizer requirement.
- [ ] Add rice crop pH requirement.
- [ ] Add rice crop diseases.
### CROP GROWTH SYSTEM
- [ ] Add growth mechanics if the plant is not taking damage.
### CROP ITEM QUALITY
- [ ] Add a thee level item quality for rice.