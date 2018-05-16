The data is in a csv format with each column separated by a comma ","

### Column 1: time

the time variable is a is used as a timestamp to know when the data is from,

time is created by formatting the arduinos internal timer how how long it has been sins it turned on `millis()` into an "Hour:Minute:Second.Millisecond" format with all being 2 digit numbers except millisecond which is 3

## MPL3115A2 adafruit library

Collums 2, 3 and 4 are values pulled from the "baro" by using the api in the adafruit library
baro is defined as `Adafruit_MPL3115A2 baro = Adafruit_MPL3115A2();`

### Column 2: Barometer Pressure

this is a reading of the barometer pulled with `float pascals = baro.getPressure();`

### Column 3: Altitude Meters

this is a reading from the internal altitude calculation on the sensor, it is not the most accurate as it does not account for pressure change due to weather. pulled with `float altm = baro.getAltitude();`

### Column 4: Temp C

this is the temp of the sensor, fairly accurate to air temp because the sensor board doesn't appear to get hot. pulled with `float tempc = baro.getTemperature();`