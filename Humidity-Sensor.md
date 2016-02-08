# Humidity Sensor

Based on [Mysensors example](http://www.mysensors.org/build/humidity)

Provably the most common sensor.

There is the possibility of solder a pull-up resistor R4 to use the single sensor (without the small PCB)
If you have the module with PCB you don’t need this resistor. 

Input pin | Connector
------------ | -------------
D4 | JP4

The library included with Mysensors has a sampling period coded on it.
This is important for battery powered nodes because during that time the CPU consume precious mA.
I've used a different library on my battery powered nodes that doesn’t have this time, but if the sketch reads the sensor on every loop the sensor heats itself.
I've to check compatible sensors and how to use that library, reducing uptime from 2100ms to less than 100ms

**Power supply:**
- [x] Battery
- [x] 3.3V
- [x] 5V

**To Do:**
- [ ] Arduino sketch
- [ ] Different library
- [ ] Test

[Wiki Home](../wiki/)