# ZERO.IO Custom PCB
The compact, minimalist, 2 layer PCB designed for ITG/DDR rhythm games with 4 FSR/Arcade sensor inputs! (Requires soldering)
![ZERO.IO PCB 3D Model](images/3D-Model.png)

# LICENSING
HARDWARE DESIGN - Licensed under the **ZERO.IO Hardware License** (based on [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)). Free for personal/educational use, commercial DIY kits, and small-scale commission builders (up to 50 pre-built pads per 6 months). Large-scale commercial pre-built pads are not permitted at this time. See [LICENSE.md](LICENSE.md) for full details.

**Firmware:** Firmware is **not** included in this repository. This board is designed to run [teejusb's FSR firmware](https://github.com/teejusb/fsr), which is owned by teejusb and licensed separately under the **GNU General Public License v3.0 (GPLv3)**.

# Why I made this board?
Yea so I'm just really lazy and rather would do this than utilise a perfboard so...
<br/> This is also meant to be a budget alternative to the FSRio while still bridging the gap with breadboards as the only option available on guides utilise breadboards or the FSRio.

# Key Features
 - 4 Analogue/Digital inputs
 - Small size
 - Plug and play firmware when utilising Teejusb's Firmware (https://github.com/teejusb/fsr)
 - Flexible Mounting if you solder the pins directly and if you remove the top header pins!
 - uh...that's...that's it.

# Components needed
 - 330 to 1k ohmn resistor (100 pack) - £1.03
 - FSR406/similar - £10.76 to £18
 - 9 pin header pin rows (10 pack) - £0.85
 - PCB (5 pack) - £7.68
 - Total cost - £20.32 to £27.56

# Assembling circuit
Solder your 4 preferred resistors (I used 330 ohm resistors) to the through hole components marked R1, R6, R7 and R8.
![ZERO.IO PCB 3D Model](images/Guide-image-1.png)

Then solder your wires or connectors to the PCB pins R2, R3, R4 and R5 (may require jumper wires)
![ZERO.IO PCB 3D Model](images/Guide-image-1.png)

# Firmware
Please check out teejusb's firmware guide.

https://github.com/teejusb/fsr

Credits - teejusb for firmware. Stamina Nation discord server for help with schematics. SMX Ireland for help with schematics.
Stamina Nation - https://discord.gg/eEAuf9BWt4
SMX Ireland - https://discord.gg/mPxJybVJSd
