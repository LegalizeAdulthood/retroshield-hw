# RetroShield for Arduino Mega

![RetroShield in Action](./docs/images/RetroShield6502_in_action.jpg)

I'm excited to announce a very cool project for retromaniacs:

* RetroShield is an 8-bit microprocessor daughtercard for Arduino Mega.
* A real 8-bit microprocessor executes programs while Arduino Mega emulates RAM, ROM, and basic peripherals.
* No need to build complex circuits, or burn EEPROMs :)
* Currently supported microprocessors: **[6502](https://en.wikipedia.org/wiki/MOS_Technology_6502)**, **[6809](https://en.wikipedia.org/wiki/Motorola_6809)**, and **[Z80](https://en.wikipedia.org/wiki/Zilog_Z80)**.
* Hardware Specs:
    * Microprocessor runs at about 95~100kHz.
    * RAM : 4~6 KB (available in Arduino Mega)
    * ROM : >200 KB (available in Arduino Mega)
    * Peripherals: UART (thru Arduino)
* Existing Arduino shields can be used to extend the capabilities, i.e. SDCard.
* You can learn how microprocessors work, or try assembly programming or run some of the old operating systems/programs without building complicated circuits.
* An **Apple I demo** for 6502, in honor of the pioneers of that time frame. 
* PCB's for sale at http://www.8bitforce.com/

### Software

Sample Arduino Code for each microprocessor is available:

* 6502/65C02/W65C02S
    * [Apple I](https://gitlab.com/8bitforce/retroshield6502), Monitor + BASIC roms
* 6809/6309
    * [Simon6809](https://gitlab.com/8bitforce/retroshield6809), educational monitor w/ assembler/disassembler
* Z80
    * [UART test](https://gitlab.com/8bitforce/retroshieldz80), work in progress, simple echo test with 8251.

### Next Steps

My wish list.

* RCA 1802 CDP
* Motorola 68008
* Memory expansion board that plugs into probe headers.

Let me know if you like to see others.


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




### License Information

* Copyright 2019 Erturk Kocalar, 8Bitforce.com
* Hardware is released under [Creative Commons ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/).
* Software is released under the [MIT License](http://opensource.org/licenses/MIT).
* Distributed as-is; no warranty is given.
* See LICENSE.md for details.
* All text above must be included in any redistribution.


![65C02](./docs/images/the_force_65c02.jpg)

![6809E](./docs/images/the_force_6809e.jpg)

![Z80](./docs/images/the_force_z80.jpg)
