# Distance Sensor

Based on [Mysensors example](http://www.mysensors.org/build/distance)

This works only with 5V supply.
The module HC-SR04 needs 5V, it works at 3.3V but the results will not be reliable [Example](https://www.raspberrypi.org/forums/viewtopic.php?p=183386#p183386).

Our Arduino works with 3.3V, this is OK for sending the TRIGGER signal to the HC-SR04, but the ECHO from the HC-SR04 is 5V. We need to solve this.

We can create a voltage divider.
Using a Resistor connected to GND (Rg), and a series resistor (Rs) between the ECHO from the HC-SR40 and the input pin of the Arduino.
You can choose any value, but the value of the series resistor should be twice the value of the resistor connected to GND.
A.E. : Rg = 2K, Rs = 1K.

There is no place in the board for this resistors.

Compatibility:
This set-up is **NOT** compatible with any I2C device on the same node.

Input pin | Connector | notes 
------------ | ------------- | -------------
A4 | JP15 | TRIGGER 
A5 | JP15 | ECHO,   Rg and Rs needed.  

**Power supply:**
- [ ] Battery
- [ ] 3.3V
- [x] 5V

**To Do:**
- [ ] Arduino sketch
- [ ] Test


[Wiki Home](../wiki/)