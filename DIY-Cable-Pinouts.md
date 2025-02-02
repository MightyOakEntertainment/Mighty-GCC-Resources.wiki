These are supplemental pinout diagrams to those provided in [Fire's DIY Custom Cables Guide](https://firescc.com/mod-guides#/diy-custom-cables). Fire's guide is one of the best resources for getting started making custom Gamecube cables. After that you can find additional information on Gamecube to USB-C cables from [Hand Held Legends Gamecube Retro-C Cable Information](https://docs.handheldlegend.com/s/portal/doc/gamecube-retro-c-cable-information-PdlHLu5LBR) page.

# Direct GCC Cables

A straight forward diagram of the 3 methods for wiring a Gamecube controller directly including USB-A and USB-C (4 pin / USB 2.0) variants for Phobs running [HOJA](https://github.com/HandHeldLegend/HOJA-PHOB-2.1) or [NaxGCC](https://git.naxdy.org/NaxdyOrg/NaxGCC-FW)

<img src="https://github.com/MightyOakEntertainment/Mighty-GCC-Resources/blob/main/Pinouts/GCC-Direct-Cable-Pinouts_Pinout.png" width="400">

# Mighty GCC Aviation Cable

Mighty GCC Aviation Cables are made using XS6 Mini Aviation Connectors

<img src="https://github.com/MightyOakEntertainment/Mighty-GCC-Resources/blob/main/Pinouts/Mighty_GCC_Aviation_Cable-Controller_Side_Pinout.png" width="400">
<img src="https://github.com/MightyOakEntertainment/Mighty-GCC-Resources/blob/main/Pinouts/Mighty_GCC_Aviation_Cable-Cable_Side_Pinout.png" width="400">

# GCC to USB-C Cable

The GCC to USB-C pinout requires a 9+ pin USB-C Connector

<img src="https://github.com/MightyOakEntertainment/Mighty-GCC-Resources/blob/main/Pinouts/GCC-USB-C-Cable-Pinout.png" width="800">

### GCC to USB-C - USB-C Pinout Example
<img src="https://github.com/MightyOakEntertainment/Mighty-GCC-Resources/blob/main/Pinouts/GCC-USB-C-Cable-Pinout-Example.png" width="800">

# USB-A 3.0 Pinout

To make a custom USB 3.0 cable with a USB-A on one end you will require a 9 pin USB-A Connector and a cable salvaged from a USB 3.0 Extension cord or otherwise some donor USB 3.0 cable. Despite my best attempts I have yet to find a way to buy USB 3.0 spec cable by the meter/foot.

<img src="https://github.com/MightyOakEntertainment/Mighty-GCC-Resources/blob/main/Pinouts/USB-A-3.0-Pinout.png" width="800">

# USB-C 3.0 Pinout

To make a custom USB 3.0 Cable with a USB-C on one or both ends you will need 9+ pin USB-C Connectors. Don't trust listing names that say 3.0 or 3.1 they often still only have 4 pads. 

If you are completing a USB-A to USB-C cable be sure to follow the Second End wiring as RX and TX are reversed to allow one end of the cables transmission lines to be connected to the other ends receiving lines. 

### Notes on USB-C to USB-C Cables
If you are attempting to create a C to C cable be sure to find a donor cable with one extra wire for the CC line (Configuration Channel). A USB-C to USB-C cable uses this wire to negotiate it's devices power requirements. The USB-C standard sees one CC pin with a Resistor to Ground to signify a sub device (ie keyboard, controller etc) or if it senses a Resistor to VBUS to signify it is attached to a host device (ie a computer or switch). Unlike most other pins the two CC pins should not be bridged as the "empty" CC pin is used as VCONN as seen in the diagrams. It does not need to be connected from end to end it just can't be bridged to CC.

The resistors are generally installed inside the connector on each device rather then on the cable to avoid Single direction cables. This is why you need an additional wire or be willing to make one way cables. Most easily found USB-C boards are made for a USB-A to USB-C configuration which lacks a CC line and are inherently single direction cables. So instead they include a resistor on the connector to tell the device on the USB-C side it is connected to a host. This can not be on both ends so to achieve full power with c to c cable it must be replaced with a wire connecting both ends. This means you'd preferably want a USB-C board designed for c to c cables but as far as I have found they only exist for USB 2.0 listed as OTG 5Pin USB Type-C Connectors. These have 5 pads for 2.0 plus CC with no resistors but just like I did with my 3.0 boards you can remove the surface mount resistor from R1  / R2 and connect a wire to the pad the resistor was soldered to. Just be sure to verify which pad is CC and which is VBUS/Ground by using a multi meter. 


<img src="https://github.com/MightyOakEntertainment/Mighty-GCC-Resources/blob/main/Pinouts/USB-C-Cable-Pinout.png" width="800">

Additional Information on making 2.0 cables specifically for custom keyboards in this case can be found on this blog post by mini titled [DIY USB cables and how USB Type C is wired](https://anothersupersite.com/diy-usb-cables-and-how-usb-type-c-is-wired/). This was a great resource for plain text explanations of the CC lines without rooting through the spec sheets.
