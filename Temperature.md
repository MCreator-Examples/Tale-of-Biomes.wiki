# OVERVIEW
As of 0.10.0-Indev, the temperature system has been redesigned completely. 
There are two layers that makeup temperature, mainly because some things need to be in a local layer of the game. 
I will do my best to explain the system below.
## GLOBAL
The global layer controls four modifier of the temperature system:

- Season
- Time
- Weather
- Wind

### SEASON
The season modifier is based on the four seasons (Winter, Spring, Summer and Autumn).
Each season has a set temperature value which controls the base temperature value for the rest of the modifiers.
The temperature takes the base temperature and then changes the range randomly by adding a value between the min and max ranges.
Also, the min and max ranges are integers.

| Season | Base Temperature | Dynamic Min | Dynamic Max | Min Temperature | Max Temperature |
| --- | --- | --- | --- | --- | --- |
| Winter | 4 | -4 | 4 | 0 | 8 |
| Spring | 10 | -4 | 5 | 6 | 15 |
| Summer | 20 | -5 | 5 | 15 | 25 |
| Autumn | 10 | -4 | 5 | 6 | 15 |