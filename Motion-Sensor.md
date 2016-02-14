# Motion Sensor

Based on [Mysensors example](http://www.mysensors.org/build/motion)

This works only with 5V supply.

Our Arduino works with 3.3V and the output of the module is 3.3V so we don’t need to adapt the signal.

Input pin | Connector | notes 
------------ | ------------- | -------------
A2 | JP13 | Only if node doesn’t sleep
D3 | JP11 | If you need interrupts or node sleeps, remember to power the module with 5V

**Power supply:**
- [x] 5V

**To Do:**
- [ ] Arduino sketch
- [ ] Test


[Wiki Home](../wiki/)