# Power

This board can be powered in the following ways:

**- Single battery (AA or AAA) with step up converter.**

If some sensor requires exactly 3.3V, or you want to fully drain a battery, you need to stepup the battery voltage.

Connect the battery on JP2.

You need [this Step UP booster](http://s.click.aliexpress.com/e/mubqbiAMF) on JP3 and C2 to filter its output.

In this configuration you can monitor the battery voltage on analog input A2 if you solder R1 and R9.

I use this setup for my Weather station, it has a single AA ikea rechargable and a small 1"x1" 2V solar pannel with a skotty diode. Battery will never get discharge, it will be changed due to battery fail, not because of discharge.

Follow [this guide](http://www.mysensors.org/build/battery) to increase battery life.


**- Double battery (AA or AAA) without step up converter.**
Many sensors (resistors, DHT, DS18B20...) and even the radio work with voltages as low as 2Volts.

In that case we dont need the step up, but you will need to change the fuses of the ATMEGA for Brown-out detection to 1.8V.

Brown-out can be disabled to decrease the power consumpiton, but you should set a software warning to notify a low battery level. This to change batterys or to protect rechargable batterys.

Connect the battery on JP2 and put a jumper or bridge betwen 3 and 4 on JP3.

In this configuration you can monitor the battery voltage using ["secret voltmeter"](http://forum.mysensors.org/topic/186/new-library-to-read-arduino-vcc-supply-level-without-resistors-for-battery-powered-sensor-nodes-that-do-not-use-a-voltage-regulator-but-connect-directly-to-the-batteries) without R1 and R9.

Follow [this guide](http://www.mysensors.org/build/battery) to increase battery life.

The 16mHz Arduino Pro Mini (5V) donesnt work in this setup, voltage is allways under 3.2V.


**- Regulated 3.3V**

If regulated 3.3V is available just connect on JP1, pins 1 (GND) and 2 (3.3V).


**- Regulated 5V**

Some sensors (gas, PIR...) and many actuators (relay, servo, LCD...) need 5V.

If regulated 5V is available connect on JP1, pins 1 (GND) and 3 (5V).

You will need C1, C2 and a voltage regulator (IC1) with 3.3V output for the Arduino.


**- Non Regulated (3.4-6.5V)**

If your supply is not regulated you can connect it the same way as regulated 5V, you will need C1, C2 and IC1, but 5V devices shoudnt work.

**To Do:**
- [ ] Arduino voltage monitor sketch
- [ ] Arduino secret voltage monitor sketch
- [ ] Test

[Wiki Home](../wiki/)