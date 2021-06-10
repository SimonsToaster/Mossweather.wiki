Welcome to the Mossweather wiki!

Aim of this project is to create a cheap and easy to adapt weather station to track micro climate at moss sites in nature to learn more about their behavior and reactions to weather.

# Specifications
The following is a preliminary list of specifications the finished prototype should meet:
* Precise, calibrated measurements so that the data recorded is of scientific use. Guideline is the 2018 Edition of the World Meteorological Organisations Guide to Instruments and Methods of Observation Volume 1 - Measurement of Meteorological Variables.
* Cheap, weather stations and data-loggers costing several hundred to several thousands of dollars already exist. 
* Versatile: Mosses grow on fields, rocks, bark of trees, the mountains, river banks etc. 
* Endurance: Station should be able to endure for as long as possible, at least a month, without maintenance. 
* Reliability: Station should work reliably in weather conditions typical to the temperate region. This implies a temperature range of -50 to 70°C, Humidity up to 100%, resistance to condensing water.

* Monitored Parameters: Temperature of soil, surface and air, Humidity of soil, at surface and air, atmospheric pressure, downwards and upwards radiation, precipitation and wind velocity. The site is photographed daily by the station to allow correlation of data and responses. It is thought that these are of interest for moss physiology. 

## Trade-offs
Not all specifications can be met at the same time. Biggest trade off is between precise measurements and affordability. Not every parameter can be measured at the precision laid out by the WMOs Guidelines at an affordable price point and while meeting the demand for extended operation without maintenance. The conflict between precision and affordability was resolved by lowering some precision requirements. It is thought that the hardware will be able to produce good enough data for the task at hand. One has to keep in mind that the WMOs guidelines are aimed at data usable for weather models used for weather forecasting. Another problem is posed by endurance. With the used hardware it is not possible to measure precipitation duration down to the minute, since power conservation requires the platform to stay in a powered down mode for extended periods of time. 

Reliability also poses problems. At exposed sites temperature can drop down to -50°C, but most electronics are only rated to -40°C. Also battery capacity and precision of measurements suffers at low temperatures. Snow poses another problem, its contribution to precipitation cannot be measured. 

## Wontfix
The project does not include any remote control technology. While this would be very interesting as data could be collected immediately and malfunctions detected and fixed quickly, RC hardware like cellular modules are expensive, power hungry and it is not sure that phone reception even exists at the site.

# Hardware considerations
Core component of the project is an Arduino Mega 2560. Pros are ease of use due to many available software libraries and optimized hardware, keeping electrical engineering and coding a surmountable challenge. Con is a high energy consumption of around 15 mA even in a powered down state. 

Sensors used:
* **Temperature and Humidity:** Adafruit Sensirion SHT31-D. Meets precision requirements on Humidity and loosend requirements on temperature over the whole temperature range. Comes pre-assembled on a breakout board and with a software library. 
* **Pressure:** Adafruit BMP280. Same as above
* **Radiation:** Adafruit TSL2591. Measures light intensity in counts instead of lux, conversion to W/m2 should be able with a calibration function. Comes pre-assembled and with software library.

As logging hardware "Adafruit Assembled Data Logging shield for Arduino" is used. It interfaces well with arduino and holds an SD card and a real time clock, both needed for logging.

## Precipitation measurement
Precipitation measurement will use a tipping bucket method. Tipping of the bucket will accentuate a Hall-transistor acting on a counter IC. Every hour the counter is read and the precipitation calculated.

## Wind measurement
Since a continuous measurement of wind velocity is not possible while meeting endurance specification an anemometer will be used in a similar arrangement to the precipitation measurement. This allows only a very grainy measurement, but the parameter is not that important to mosses. 