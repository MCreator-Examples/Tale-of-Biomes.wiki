# Overview
As of v0.5.0-Indev temperature values have been reconfigured.

## Temperature ranges
| Temperature Type | Min Temperature C | Max Temperature C |
| --- | --- | --- |
| Season Shift | -15 | 15 |
| Time | -6 | 6 |
| Weather | -4 | 4 |
| Wind | -5 | 0 |

## World base temperature
| Season | Min Temperature C | Max Temperature C |
| --- | --- | --- |
| Spring/Fall | -15 | 10 |
| Summer | 0 | 25 |
| Winter | -30 | -5 |

## Temperature with biome temperature
| Season | Min Temperature C | Max Temperature C |
| --- | --- | --- |
| Spring/Fall | -35 | 30 |
| Summer | -20 | 45 |
| Winter | -50 | 15 |

## Notes
1. These all support world temperature using server-side variables.
2. Biome support will be added on an entity end block level based on these values.
3. Biome temperature will range between -20 and 20 C
4. Biome temperature will help shift the values to a warmer client with the average temperature being +10 C
5. For example Plains would be about -5 to 20 during the spring/fall 10 to 35 during the summer and -20 to 5 during the winter.