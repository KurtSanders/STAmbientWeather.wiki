<img src="https://raw.githubusercontent.com/KurtSanders/STAmbientWeather/master/images/blue-ball.jpg" width="50">

### Change-log: Features by Version
***
**V3.03 - Jan 10-12, 2019** _(Beta)_

**Required Files in your SmartThings IDE Repository**

| IDE Repository    | Filename |
|-------------------|----------|
| My SmartApps      | kurtsanders : Ambient Weather Station Service Manager V3 **(Updated)**  |
| My Device Handler | kurtsanders : Ambient Weather Station V3 **(Updated)** <br>kurtsanders : Ambient Weather Station V3 No Color Tiles **(Updated)** <br>kurtsanders : Ambient Weather Station Remote Sensor V3 **(No Changes)**|


1.  Converted all weather/location API calls to SmartThings supported TWC Weather/locational API's.  The depreciated API calls to Weather Underground will begin to fail. 
    * _Note:  Version 2 of STAmbientWeather **will not be migrated** to TWC API's. It is strongly recommended that one upgrade V2 to V3 of STAmbientWeather to avoid severe runtime errors._
2. Changed current Weather Icons to SmartThings TWC API icons.
3. Eliminated the need for a duplicate separate 'Refresh' tile.  A manual Refresh of your data can be activated by tapping on the tile labeled 'Refresh N mins' where N is an integer which reflects the interval of auto refreshing that was selected in the application preferences.
4.  Added Moon Lunar Day & Phase to Weather Tiles
5. Improved Weather Alerts to handle multiple alerts.
6. Added longitude & latitude in display for alerts
7. Added logic to avoid severe errors caused by reduced features/functionality Ambient Weather displays, like the Ambient Model WS-8482.  This model weather station has inside temperature and outside temp/humidity capabilities, and supports up to six (6) additional temperature and humidity sensors (TX-3110B) for a total of seven.
8. Several performance optimizations 
 
**V3.02 - Jan 7, 2019**

1. Added informative input titles for App setup and configuration
1. Added a NEW separate SmartThings remote sensor device to report the internal temperature and humidity values originating from the Ambient's Weather Station console.  This new SmartThings device will appear as a remote sensor DTH tile. 
1. Additional error handling from local weather forecast API (converted from WU to TWC)
1. Added Footcandle as a choice for another unit of measure for Solar Radiation
    - _1 Footcandle is equal to 10.7639104167097 Lux (SI unit). Footcandle measures the number of lumens per area of one square foot. 1 fc = 10.7639104167097 lx._

**V3.01 - Jan 6, 2019**

1. Reduced complex nested menu trees during install to fix Android o/s install issues
1. Added a 'NO COLOR' option preference **during install** to accomodate Android background color display issues.
1. Added dynamic secondary control banner to the main temperature tile based on Feel Like, Rain, Wind or Humidity conditions.

**V3.0 - Jan 1, 2019**

1. Eliminated the need for end users to obtain a developers APP key from Ambient.  End users ONLY need their weather stations' API key.
1. Recognizes up to 8  Ambient (WH31B or similar) remote temperature/hydro sensor(s) as new child devices (separate SmartThing devices) for viewing and handling temperature and humidity events.  It is recommended to create a 'Room' called weather to group the weather station and remote sensors for ease of display.
1. Added lux preference display option for an additional Units of Measure for displaying Solar Radiation (Illuminance).
   - _Lux is the basic unit of illuminance in the International System of Units (SI). Lux measures the amount of luminous flux per unit area. Lux (lx) is defined as one lumen per square meter (lm/m2). 1 lx = 1 lm/mm2._
1. Added additional error handling logic for inconsistencies in the weather API returned data.

