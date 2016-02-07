# Dust Level Sensor

Based on [Mysensors example](http://www.mysensors.org/build/dust)

This works only with 5V supply.

Our Arduino works with 3.3V, so the signal from the sensor needs to be scaled.

We will create a voltage divider.
Using a Resistor connected to GND (Rg), and a series resistor (Rs) between the sensor analog output and the input pin of the Arduino.
You can choose any value, but the value of the series resistor should be twice the value of the resistor connected to GND.
A.E. : Rg = 2K, Rs = 1K.

There is no place in the board for this resistors.

Input pin | Connector | notes 
------------ | ------------- | -------------
A6 | JP11 | Example sketch 
A2 | JP13 | Alternative

**Power supply:**
- [x] 5V

**To Do:**
- [ ] Arduino sketch
- [ ] Test


[Wiki Home](../wiki/)