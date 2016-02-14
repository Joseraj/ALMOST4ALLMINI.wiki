# Moisture Sensor

Based on [Mysensors example](http://www.mysensors.org/build/moisture)

Measuring Moisture (See [Light Sensor](../wiki/Light-Sensor))

Detecting Moisture/Rain/Water

This sensor has an digital output.
It will tell you if there is Moisture/Rain/Water or not.

Input pin | Connector | notes
------------ | ------------- | -------------
D3 | JP5 | Without Resistors, but solder jumper SJ2. Use this if battery powered.
A1 | JP9 | Without R11 for moisture level (optional)
D7 | JP9 | Alternative to D3 if node don’t sleep)

**Power supply:**
- [x] Battery
- [x] 3.3V
- [x] 5V

**To Do:**
- [ ] Arduino sketch
- [ ] Test

[Wiki Home](../wiki/)