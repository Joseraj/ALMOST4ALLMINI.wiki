# Power Meter Pulse Sensor

Based on [Mysensors example](http://www.mysensors.org/build/pulse_power)

This sketch uses interrupts, so only works on D2 and D3.

You can use the LM393 module or photo-diodes like TSL250 or TLS257.
With the LM393 you don’t need pull-ups, with the photo-diodes you can use internal pull-ups on software or you can solder external pull-ups with high value to reduce power.

Input pin | Connector | notes | Pull-up
------------ | ------------- | ------------- | -------------
D2 | JP4 | if not used by a RFM69 Radio | R2 
D3 | JP5 | Example sketch | R3

**Power supply:**
- [x] Battery
- [x] 3.3V
- [x] 5V

**To Do:**
- [ ] Arduino sketch
- [ ] Test

[Wiki Home](../wiki/)