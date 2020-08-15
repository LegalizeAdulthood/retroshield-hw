
<img src="./docs/images/RetroShield6502_in_action.jpg" alt="Retroshield in action" width="800"/>

## RetroShield for Arduino Mega

* You can use RetroShield to design your 8-bit microprocessor project as simple as writing Arduino Code.
* RetroShield daughtercard contains the real microprocessor so you code runs on the real thing.
* You can make system hardware changes as quickly as recompiling and downloading a new Arduino code.
* You can use Arduino Mega (cheap, easy) or Teensy 3.5/3.6 (faster, more memory) as host system.
* Open source hardware and software.
* My goal is to build a daughtercard for every microprocessor out there.
* Microprocessor donations are welcome!
* PCB/Kits are available for [sale](http://www.8bitforce.com/store/) (your purchase helps support more microprocessors)

---

### Supported Microprocessors:

| Microprocessor | Emulated Hardware | Software |
|----------------|-------------------|----------|
| MOS 6502 / W65C02S    | Apple-1 (6502+6521)<br>KIM-1 (6502 + 6530) | MON,BASIC,Cassette (Steve W)<br>KIM-1 (MOS Technology, Inc) |
| Motorola 6809         | 6809E + FTDI        | Simon6809 (Lennart Benschop)|
| Zilog Z80             | Z80 + 8251          | Microsoft Basic (MSFT, Grant Searle)<br>EFEX (Mustafa Peker) |
| Intel 8031            | 8031 + UART         | PAULMON2 (Paul Stoffregen) |
| Intel 8085            | 8085A + 8251        | MON85 (David Dunfield) |
| RCA 1802              | 1802 + UART         | MCSMP (Charles J, Yakym)<br>Tiny BASIC (Tom Pittman)<br>RCA BASIC3 (Ron Cenker) |
| Signetics 2650        | 2650 + UART         | Signetics PipBug M20 Monitor Code |
| Motorola 6801 / 6803  | 6803 + 6850         | Bill Beech's 6800 Monitor Code |
| Intel 4004            | in progress         | |

---

## Arduino Mega Features:
  *  <img src="./docs/images/RetroShield6502_in_action.jpg" alt="Retroshield in action" width="300"/>
  * ROM : >200 KB
  * RAM : ~6 KB (2KB left over for Arduino system sw)
  * Microprocessor runs at about 100~200kHz.
  * Peripherals: UART, PIA, Timers, etc. (emulated by Arduino)
  * Arduino Shields can be used to add new features.
## Teensy Features:
  * <img src="./docs/images/teensy2retroshield.png" alt="Retroshield in action" width="300"/>
  * Microprocessor runs at 1.00+ Mhz.
  * RAM : **256 KB**
  * ROM : >512 KB
  * Provides 3.3V<->5V level shifting
  * microSD slot (can be used to emulate disk drives)
  * Peripherals: UART, PIA, Timers, etc. (emulated by Teensy)

---

### Design Files

All hardware and software is open source.

* [RetroShield Hardware](https://gitlab.com/8bitforce/retroshield-hw)
* [RetroShield Arduino Code](https://gitlab.com/8bitforce/retroshield-arduino)
* [RetroShield Teensy Code](https://gitlab.com/8bitforce/retroshield-teensy)
* [Wiki Page](https://gitlab.com/8bitforce/retroshield-hw/-/wikis/home)

---

### Upcoming microprocessors:

  * Fairchild: F8
  * Intel: 4040, 8008, 8080, 8088, MCS-48 (the whole line-up :))
  * Motorola: 6800, 6801/6803, 68008
  * National: SC/MP, SC/MP II
  * Signetics: 2650, 8X300
  * Texas Instruments TMS9900
  * Commodore SID
  * EEPROM Read/Write

Let me know if you want anything else to be added to the list. 

---

### License Information

* Copyright 2019 Erturk Kocalar, 8Bitforce.com
* Hardware is released under [Creative Commons ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/).
* Software is released under the [MIT License](http://opensource.org/licenses/MIT).
* Distributed as-is; no warranty is given.
* See LICENSE.md for details.

---

### Pictures

<img src="./docs/images/RetroShield6502_in_action.jpg" alt="Retroshield in action" width="800"/>

<img src="./docs/images/the_force_65c02.jpg" alt="RetroShield6502" width="800"/>
<img src="./docs/images/the_force_6809e.jpg" alt="RetroShield6809e" width="800"/>
<img src="./docs/images/the_force_z80.jpg" alt="RetroShieldZ80" width="800"/>
