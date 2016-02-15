# Rain Gauge

Based on [Mysensors example](http://www.mysensors.org/build/rain)

This uses interrupts for the Rain Sensor
DHT and BH1750 are optional.

For the rain sensor you need to wire the digital input and GND.

Input pin | Connector | notes | Pull-up
------------ | ------------- | ------------- | -------------
D3 | JP5 | For rain gauge | R3
D4 | JP6 | For DHT | R4
SCL | JP14 | For BH1750
SDA | JP14 | For BH1750

You can use internal pull-ups for the rain sensor or you can solder external pull-up with high value to reduce power.

**Power supply:**
- [x] Battery
- [x] 3.3V
- [x] 5V

**To Do:**
- [ ] Arduino sketch
- [ ] Test

[Wiki Home](../wiki/)