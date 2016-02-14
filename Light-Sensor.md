# Light Sensor

Based on [Mysensors example](http://www.mysensors.org/build/light)

Detecting light (See [Moisture Sensor](../wiki/Moisture-Sensor))

Measuring light level (with LM393)

This sensor has an analog output.
It will give you a light level, not a precise measure, but it is useful to detect light changes.

Input pin | Connector | notes
------------ | ------------- | -------------
A1 | JP9 | Without R11 (Not needed)
D7 | JP9 | Trigger, settable on sensor by potentiometer (Optional, not sleep)


Measuring [lux](https://en.wikipedia.org/wiki/Lux)

The BH1750 gives a Lux value between 1 and 65535 lx.

If I2C bus is shared with other sensors we must take care of using the right modules , as the I2C has to be 3.3V compatible.

The BH1750FVI can be powered from 2.4V to 3.6V so there is no problem.

Input pin | Connector
------------ | -------------
SCL | JP14
SDA | JP14

The module has on board pull-up resistors for the I2C.
Adding external pull-ups in that case can only increase the power consumption.

**Power supply:**
- [x] Battery
- [x] 3.3V
- [x] 5V

**To Do:**
- [ ] Arduino sketch
- [ ] Test

[Wiki Home](../wiki/)