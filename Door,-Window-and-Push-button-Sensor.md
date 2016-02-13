# Door, Window and Push-button Sensor

Based on [Mysensors example](http://www.mysensors.org/build/binary)

This should be used with interrupts, in particular if the node is [battery powered](http://www.mysensors.org/build/battery) and you use sleep mode.

For every contact you need to wire the digital input and GND.

Input pin | Connector | notes | Pull-up
------------ | ------------- | ------------- | -------------
D2 | JP4 | if not used by a RFM69 Radio | R2
D3 | JP5 | Example sketch | R3
D4 | JP6 | no interrupt, dont sleep | R4
A7 | JP10 | no interrupt, dont sleep | R10
There are even more options, but I think 4 are more than I will ever need in 1 node.

You can use internal pull-ups on software or you can solder external pull-ups with high value to reduce power.

It works with any potential free contact.

**Power supply:**
- [x] Battery
- [x] 3.3V
- [x] 5V

**To Do:**
- [ ] Arduino sketch
- [ ] Test

[Wiki Home](../wiki/)