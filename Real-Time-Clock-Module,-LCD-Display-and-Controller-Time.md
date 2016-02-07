# Real Time Clock Module, LCD Display and Controller Time

Based on [Mysensors example](http://www.mysensors.org/build/display)

For this set-up we must take care of using the right modules, as the I2C has to be 3.3V compatible.

The DS3231 can be powered from 2.3V to 5.5V so there is no problem.

For the LCD is a bit different:

Most common LCD are 5V powered, in that case it provably have pull-up resistors connected to 5V. 
This kind of LCD can damage other 3.3V devices on the bus, and provably wont communicate.
In this case is necessary add a logic level shifter.

There are some LCD 5V powered that have the possibility of using 3.3V for the I2C bus through a solder jumper on them.

There are 3.3V LCDs, this wont give you any problem on our I2C bus.

Input pin | Connector | notes
------------ | ------------- | -------------
SCL | JP14 | RTC module and 3.3V LCDs.
SDA | JP14 | RTC module and 3.3V LCDs.
SCL | JP15 | 5V LCDs with 3.3V logic or logic level shifter
SDA | JP15 | 5V LCDs with 3.3V logic or logic level shifter

There is no place for pull-up resistors for the I2C. all the modules I know have their own pull-ups. Adding pull-ups in that case can only increase the power consumption.

**Power supply:**
- [x] Battery (without the LCD, only RTC)
- [x] 3.3V (3.3V LCDs)
- [x] 5V (5V LCDs with 3.3V logic or logic level shifter)

**To Do:**
- [ ] Arduino sketch
- [ ] Test

[Wiki Home](../wiki/)