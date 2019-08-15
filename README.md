# RetroShield for Arduino Mega

![RetroShield in Action](./docs/images/RetroShield6502_in_action.jpg)

I'm excited to announce a very cool project for retromaniacs:

* RetroShield is an 8-bit microprocessor daughtercard for Arduino Mega.
* A real 8-bit microprocessor executes programs while Arduino Mega emulates RAM, ROM, and basic peripherals.
* No need to build complex circuits, or burn EEPROMs :)
* Currently 6 microprocessors supported: **[6502](https://en.wikipedia.org/wiki/MOS_Technology_6502)**, **[6809](https://en.wikipedia.org/wiki/Motorola_6809)**, and **[Z80](https://en.wikipedia.org/wiki/Zilog_Z80)**, **[RCA 1802](https://en.wikipedia.org/wiki/RCA_1802)**, **[8031](https://en.wikipedia.org/wiki/Intel_MCS-51)**, **[8085](https://en.wikipedia.org/wiki/Intel_8085)**
* Hardware Specs:
    * Microprocessor runs at about 100~170kHz.
    * RAM : ~6 KB (available in Arduino Mega)
    * ROM : >200 KB (available in Arduino Mega)
    * Peripherals: UART (thru Arduino)
* Existing Arduino shields can be used to extend the capabilities, i.e. SDCard, LCD.
* You can learn how microprocessors work, or try assembly programming or run some of the old operating systems/programs without building complicated circuits.
* An **Apple I demo** for 6502, in honor of the pioneers of that time frame. 
* PCB's for sale at http://www.8bitforce.com/

### Arduino Code

Arduino Code for each microprocessor is available:

* 6502/65C02/W65C02S
    * [Apple I](https://gitlab.com/8bitforce/retroshield6502), Monitor + BASIC + Cassette Interface
    * KIM-1 thru TTY
* 6809/6309
    * [Simon6809](https://gitlab.com/8bitforce/retroshield6809), educational monitor w/ assembler/disassembler
* Z80
    * [Z80 Basic Ver 4.7b](https://gitlab.com/8bitforce/retroshieldz80), Microsoft BASIC, heavily modified by [Grant Searle](http://searle.hostei.com/grant/z80/SimpleZ80_32K.html).
    * Efex Monitor (work in progress, some functions do not work)
* 1802
    * [Membership Card Serial Monitor Program Ver. 1.5](https://gitlab.com/8bitforce/retroshield1802) by Charles J, Yakym.
    * IDIOT monitor by [Lee Hart](http://www.sunrise-ev.com/membershipcard.htm)
* 8031
    * [PAULMON2 v2.1](https://gitlab.com/8bitforce/retroshield8031) by [Paul Stoffregen](https://www.pjrc.com/tech/8051/paulmon2.html)
* 8085
    * [MON85 Version 1.2](https://gitlab.com/8bitforce/retroshield8085) by Dave Dunfield and modified by Roman Borik.

### Next Steps

In no particular order (and without feasibility investigation):

* CPU Support
  * Signetics 2650
  * Intel 8080
  * Motorola 6801/6803
  * Intel 8088
  * Intel 8008
  * Intel 4004
  * Motorola 68008 (16-bit)
  * TI TMS9900 (16-bit)
* Hardware:
  * Memory expansion
  * 3.3V<->5.0V Level Shifter for Arduino Due (more memory, faster cpu) 

Let me know if you like to see others.


### Apple I Demo

First:
* DO NOT PLUG RETROSHIELD before programming Arduino first!

Otherwise any prexisting code may drive GPIO's randomly and short-circuit
your precious microprocessor.

To run Apple I, you need:
* Arduino Mega
* LCD Display Shield for Arduino

1) Disconnect RetroShield from Arduino Mega.
2) Program Arduino Mega with Apple I code (software/k6502_apple1/).
3) Disconnect Arduino Mega from computer and plug RetroShield 6502.
4) Connect Arduino Mega to computer.
5) Open `Serial Monitor` from Arduino IDE `Tools` menu.
6) Select `115200` for Baud and `Carriage Return` for line endings.
7) Press DOWN buttons to assert CPU RESET.
8) Press UP button to release CPU RESET.
9) You should see prompt `\` in serial monitor now.
10) type `e000.e100` + enter to see memory dump from 0xE000 to 0xE100.
11) Optional: type `E000R` to run the Apple I Basic ROM :)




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
