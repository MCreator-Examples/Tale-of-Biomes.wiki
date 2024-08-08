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
The temperature takes the base temperature and then changes the range randomly by adding a value between the dynamic min and max ranges.
Also, the dynamic min and max ranges are integers.
The dynamic range will update every hour (1000 ticks) in-game.

| Season | Base Temperature | Dynamic Min | Dynamic Max | Min Temperature | Max Temperature |
| --- | --- | --- | --- | --- | --- |
| Winter | 4 | -4 | 4 | 0 | 8 |
| Spring | 10 | -4 | 5 | 6 | 15 |
| Summer | 20 | -5 | 5 | 15 | 25 |
| Autumn | 10 | -4 | 5 | 6 | 15 |

### TIME
Time is the second modifier for the temperature, this is added to the temperature for seasons with the other two modifiers. 
The time-temperature changes the temperature based on 8 time periods in the game time. 
Time updates every tick and has specific conditions to keep it on track so it does not get out of sync with the game time. 
Note that the times below are based on game tick time.
When temperature increases or decreases it does so based on the time between the start and end ticks.

| Start Tick | IRL Time | End Tick | IRL Time | Target Temperature | Direction | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 18000 | 12 AM | 20999 | 3 AM | -10 | Static | Temperature does not change. |
| 21000 | 3 AM | 22999 | 5 AM | -5 | Add | Will increase each tick by 0.0125 |
| 23000 & 0 | 5 AM & 6 AM | 23999 & 1999 | 6 AM & 8 AM | 0 | Add | Will increase each tick by 0.00834 |
| 2000 | 8 AM | 5999 | 12 PM | 5 | Add | Will increase each tick by 0.00625 |
| 6000 | 12 PM | 11999 | 6 PM | 5 | Static | Temperature does not change. |
| 12000 | 6 PM | 13999 | 8 PM | 0 | Subract | Will decrease each tick by 0.0125 |
| 14000 | 8 PM | 15999 | 10 PM | -5 | Subract | Will decrease each tick by 0.0125 |
| 16000 | 10 PM | 17999 | 12 AM | -10 | Subract | Will decrease each tick by 0.0125 |

### WIND
The wind modifier is the third part that makes up the world temperature. 
The wind can change every hour in-game. 
The temperature is based on wind speed which has a cooling effect on the temperature. 
Wind speed can change a total of -2 to +2 from the current speed from the last hour. 
By default, the starting speed is located at 25 km/h. 
The maximum wind speed can reach 50 km/h.
The lowest wind speed can be as low as 0 km/h. 
If the temperature exceeds the min or max values it will set the temperature to the nearest correct value. 
Lastly, the speed then is converted by the following math.

```
worldWindTemperature = (0 - ((worldWindSpeed / worldMaxWindSpeed) * 5))
```

### WEATHER
The final global modifier is based on weather. 
This has three conditions which is a static temperature drop which has a cooling effect on the environment. 
Now in some cases, the weather can be thundering but not producing rain this is normally found in warm climates like deserts. 
Snow can also happen at higher altitudes or in cold biomes. 
Sadly there is no direct way to test for snow but I have added a workaround which can be found under the LOCAL section. 
For the base temperature though for the world, it only takes into account thunder, rain or clear weather. 

| Thundering | Raining | Temperature |
| --- | --- | --- |
| true | true | -6 |
| true | false | -6 |
| false | true | -3 |
| false | false | 0 |

### FINAL WORLD TEMPERATURE
So once this is all calculated the final math is run to calculate the world temperature. 
It also saves the temperature to both Celcius and Fahrenheit formats. 
```
Local:temperature = (((worldSeasonTemperature + worldWindTemperature) + worldTimeTemperature) + worldWeatherTemperature)
worldTemperatureC = local:temperature
worldTemperatureF = ((local:temperature * 1.8) + 32)
```