# Infrared Sender and Receiver

Based on [Mysensors example](http://www.mysensors.org/build/ir)

In this setup i don’t use the modules from the "Buying Guide", provably don’t work at 3.3V.

I will use simple IR (and economic) diodes like [This](http://www.aliexpress.com/item/Smart-Electronics-5mm-940nm-LEDs-infrared-emitter-and-IR-receiver-diode-10pairs-diodes-301A/32574032076.html) or receivers like [This](http://www.aliexpress.com/item/20pcs-LOT-eneral-integration-universal-infrared-receiving-head-TL1838-VS1838-VS1838B/32346669862.html)

The receiver shouldn’t have problems at 3.3V, The sender needs a lot of current, but with the 100ohm resistor should work fine.

Pin | Connector | notes | Resistor
------------ | ------------- | ------------- | -------------
D3 | JP5 | Sender, Only works on D3 (uses Timer2)| R15
D5 | JP8 | Receiver | R8

Receiver can be used on different pin with a pull-down resistor.

**Power supply:**
- [ ] Battery
- [x] 3.3V
- [x] 5V

**To Do:**
- [ ] Arduino sketch
- [ ] Test

[Wiki Home](../wiki/)