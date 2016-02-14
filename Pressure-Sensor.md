# Pressure Sensor

Based on [Mysensors example](http://www.mysensors.org/build/pressure)

The BMP180 gives pressure value.

If I2C bus is shared with other sensors we must take care of using the right modules , as the I2C has to be 3.3V compatible.

The BH1750FVI can be powered from 1.8V to 3.6V so there is no problem.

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