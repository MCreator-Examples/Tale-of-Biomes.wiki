# 💬 TOB Command
The ``/tob`` command is designed as a public command for players to use to get data about the mod. 
Things like player temperature for example can be obtained through this command.

- ![Literal](https://github.com/MCreator-Examples/.github/blob/main/mcreator/images/wiki/commands/literal.png?raw=true)
  - ``Literal Value`` (text)
- ![Math](https://github.com/MCreator-Examples/.github/blob/main/mcreator/images/wiki/commands/math.png?raw=true)
  - ``Math Value`` (numbers)
- ![Boolean](https://github.com/MCreator-Examples/.github/blob/main/mcreator/images/wiki/commands/boolean.png?raw=true)
  - ``Boolean Value`` (true/false)
- ![Entity](https://github.com/MCreator-Examples/.github/blob/main/mcreator/images/wiki/commands/entity.png?raw=true)
  - ``Entity Value`` (entity)
- ![String](https://github.com/MCreator-Examples/.github/blob/main/mcreator/images/wiki/commands/string.png?raw=true)
  - ``String Value`` (text)
- ![Position](https://github.com/MCreator-Examples/.github/blob/main/mcreator/images/wiki/commands/position.png?raw=true)
  - ``Position`` (location)
- ![Block](https://github.com/MCreator-Examples/.github/blob/main/mcreator/images/wiki/commands/block_state.png?raw=true)
  - ``Block Value`` (block)
- ![Itemstack](https://github.com/MCreator-Examples/.github/blob/main/mcreator/images/wiki/commands/item.png?raw=true)
  - ``Item Value`` (item)

# Command Path
- ``/tob`` - The root command
  - ``Li`` ``get`` - Gets things about the mod.
    - ``Li`` ``players`` - Gets data about players.
      - ``En`` ``player`` - Selects a single player.
        - ``Li`` ``biome`` - Gets biome data.
          - ``Li`` ``group`` - Gets the biome group the player is in.
          - ``Li`` ``temperature`` - Gets the biome temperature the player is in.
        - ``Li`` ``height`` - Gets the altitude info about the player.
          - ``Li`` ``level`` - Gets the Y level of the player.
          - ``Li`` ``temperature`` - Gets players altitude temperature.
        - ``Li`` ``temperature`` - Gets the full player temperature with all temperature factors.
    - ``Li`` ``world`` - Gets data about the world.
      - ``Li`` ``season`` - Gets data about the world season.
        - ``Li`` ``name`` - Gets the season name.
        - ``Li`` ``temperature`` - Gets the world season temperature.
        - ``Li`` ``time`` - Gets the world season time.
      - ``Li`` ``temperature`` - Gets the final world temperature.
      - ``Li`` ``time`` - Gets data about the world time.
        - ``Li`` ``current`` - Gets the current world time.
        - ``Li`` ``temperature`` - Gets the world time temperature.
      - ``Li`` ``weather`` - Gets data about the world weather.
        - ``Li`` ``current`` - Gets the current world weather.
        - ``Li`` ``temperature`` - Gets the worlds weather temperature.
      - ``Li`` ``wind`` - Gets data about the worlds wind.
        - ``Li`` ``direction`` - Gets the wind direction of the world.
        - ``Li`` ``speed`` - Gets the wind speed of the world.
        - ``Li`` ``temperature`` - Gets the wind temperature of the world.