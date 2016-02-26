# Secret Knock Sensor

Based on [Mysensors example](http://www.mysensors.org/build/knock)

This example works with 3.3V, but if you use the relay or solenoid you’ll need 5V.
If you don’t have the relay in this node, the 3.3V should be enough.

Input pin | Connector | Notes
------------ | ------------- | -------------
D3 | JP5 | Pushbutton
D6 | JP7 | LED, at 3.3V needs a series resistor R7 about 150ohm
D7 | JP9 | Sound sensor
A2 | JP13 | Speaker or piezo
A6 | JP11 | Relay on Example sketch 
A2 | JP13 | Alternative for relay

**Power supply:**
- [ ] Battery
- [x] 3.3V
- [x] 5V

**To Do:**
- [ ] Arduino sketch
- [ ] Test

[Wiki Home](../wiki/)