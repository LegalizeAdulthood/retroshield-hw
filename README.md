# RetroShield for Arduino Mega

![RetroShield in Action](./docs/images/RetroShield6502_in_action.jpg)

I'm excited to announce a very cool project for retromaniacs:

* RetroShield is a hardware shield for Arduino Mega. 
* It enables Arduino to emulate peripherals and run programs using a
real 8-bit microprocessor such as 6502, 6809E or Z80! 
* You can try assembly programming or run some of the old programs 
without building complicated circuits (i.e. legacy code).
* Currently there are three RetroShield's available: 6502, 6809E and Z80. 
* Arduino Mega gives you 4~6KB of RAM and >200KB ROM (in flash area).
* Microprocessor runs at about 95~100kHz.
* Existing Arduino shields can be used to extend the capabilities. 
* An *Apple I demo* is included, in honor of the pioneers of that time frame. 
* PCB's available at http://www.8bitforce.com/

### Apple I Demo

First:
* DO NOT PLUG RETROSHIELD before programming Arduino first!

Otherwise any prexisting code may drive GPIO's randomly and short-circuit
your precious microprocessor.

To run Apple I, you need:
* Arduino Mega
* LCD Display Shield for Arduino

0) Disconnect RetroShield from Arduino Mega.
1) Program Arduino Mega with Apple I code (software/k6502_apple1/).
2) Disconnect Arduino Mega from computer and plug RetroShield 6502.
3) Connect Arduino Mega to computer.
4) Open `Serial Monitor` from Arduino IDE `Tools` menu.
5) Select `115200` for Baud and `Carriage Return` for line endings.
6) Press DOWN buttons to assert CPU RESET.
7) Press UP button to release CPU RESET.
8) You should see prompt `\` in serial monitor now.
9) type `e000.e100` + enter to see memory dump from 0xE000 to 0xE100.
10) Optional: type `E000R` to run the Apple I Basic ROM :)

### Next Steps

My wish list.  Let me know if you like to see others:

* RCA 1802 CDP
* Motorola 68008
* Memory expansion board that plugs into probe headers.


### License Information

* Copyright 2019 Erturk Kocalar, 8Bitforce.com
* Hardware is released under [Creative Commons ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/).
* Software is released under the [MIT License](http://opensource.org/licenses/MIT).
* Distributed as-is; no warranty is given.
* See LICENSE.md for details.
* All text above must be included in any redistribution.
