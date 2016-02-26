# Real Time Clock Module, LCD Display and Controller Time

Based on [Mysensors example](http://www.mysensors.org/build/display)

For this set-up we must take care of using the right modules, as the I2C has to be 3.3V compatible.

The DS3231 can be powered from 2.3V to 5.5V so there is no problem.

For the LCD is a bit different:

Most common LCD are 5V powered, in that case they need the SDA and SCL with pull-ups at 5Vx0.7=3.5V minimun, but arduino powered at 3.3V can only handle 3.8V on the I2C bus.
This kind of LCD provably wont communicate if the pull-up resistors are connected to 3.3V
In this case is necessary add a logic level shifter.

There are some 5V LCD powered that have the possibility of using 3.3V for the I2C bus through a solder jumper on them.

There are 3.3V LCDs, this wont give you any problem on our I2C bus.

Input pin | Connector | notes
------------ | ------------- | -------------
SCL | JP14 | RTC module and 3.3V LCDs.
SDA | JP14 | RTC module and 3.3V LCDs.
SCL | JP15 | 5V LCDs with 3.3V logic or level shifter
SDA | JP15 | 5V LCDs with 3.3V logic or level shifter

There is no place for pull-up resistors for the I2C. Most modules have their own pull-ups.

**Power supply:**
- [x] Battery (without the LCD, only RTC)
- [x] 3.3V (3.3V LCDs)
- [x] 5V (5V LCDs with 3.3V logic or level shifter)

**To Do:**
- [ ] Arduino sketch
- [ ] Test

[Wiki Home](../wiki/)