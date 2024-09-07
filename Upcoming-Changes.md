# UPCOMING (October 6th, 2024)
### ADDED
- Added wind direction mechanics back to the mod.
- Added rice crop dead block states.
- Added weed and stone block state variations to rice crops.
- Added damage mechanics support for the new block states.
- Added rice crop critical temperature range.
- Added rice crop growth temperature range.
- Added Piruff Door item texture.
- Added spawn point for the player when they enter Eldenmoor.
- Added support for stripping Tale of Biomes logs.
- Added item and block tags for logs, logs/bark, and logs/stipped.
### CHANGES
- Fertile Soil now uses tags for block replacement and biome restrictions.
### FIXED
- Fixed wind direction not being added to the world. Existing worlds were also fixed.
- Fixed generation issue in some biomes for tall grass.
- Fixed issue with rice crop light damage script.
- Fixed issue where volcanic deltas and pillars could generate on top of foliage features such as Piruff trees.
- (*) Fixed issue with seasons changing every night. (Testing still needed!)
### NOTES
- Fertile Soil uses tale_of_biomes:eldenmoor/plains for restricted biome generation tags.
- Fertile Soil uses tale_of_biomes:generation/dirt for block replacement tags.
- The wind direction will change every 12000 ticks to a new random direction.
- Rice crops have 49 block states.
- Crops outside the critical temperature range will take damage after the critical temperature time has run out.
- Crops between the growth range and critical range will not grow.
- Crops between the temperature growth range will grow.
- Logs that are being stripped will spawn break particles of the stripped block to make it look like shavings.