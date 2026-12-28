# Alpenmeister TE v1 Controller
also known as Alpenmeister Tournament Edition

> [!IMPORTANT]
> **This is definitely not a beginner project.** Please read this guide completely from start to finish before you order parts or start building. The build has many individual steps, and some of them are challenging.

![Front view of a leverless controller with a black case, a clear acrylic cover and transparent hall effect buttons.](pictures/alpenmeisterTEv1_front.jpg)
![Tilted view of the same leverless controller.](pictures/alpenmeisterTEv1_tilt.jpg)
![The controller in the dark with illuminated buttons, logo and case.](pictures/alpenmeisterTEv1_lighting.jpg)

Alpenmeister TE v1 Controller © 2025-2026 by Alpenmeister is licensed under [Creative Commons Attribution-NonCommercial 4.0 International](https://creativecommons.org/licenses/by-nc/4.0/)  
Free to build, modify and share for non-commercial use. Commercial use needs my written permission, see [Licensing](#licensing).

The goal here was to build the perfect companion for any tournament setting: a controller sized for lap play, with adjustable hall effect arcade buttons and clever little details for carrying it around between sets. The USB cable wraps around the hooks on the case, so there is no need to unplug it, and a shoulder strap can be attached to the corners.

It comes with acrylic panels on the top and bottom, so you can put in your favorite artwork. The buttons are standard arcade sizes (24mm and 30mm) with custom PCBs and Gateron Moonlight HE switches, and you can adjust their sensitivity from hair trigger to full press. The layout is a reduced [Butterfly Layout](https://github.com/ALPNMSTR/ButterflyLayout) with 14 buttons. It runs the open source controller firmware [GP2040-CE](https://gp2040-ce.info/).

## Features

* 14 illuminated hall effect buttons (3x 30mm, 11x 24mm)
* Aux panel with start, select, home and touchpad buttons, a full dpad and additional L3/R3 buttons
* Mechanical lockout switch for the aux panel
* Angled OLED display
* Illuminated logo and player 1/2 LEDs
* Internal USB host connector for an authentication dongle, which some consoles need to accept the controller
* Terminals for regular arcade buttons
* Mini-XLR connector for the USB cable
* 350 x 230 x 30 mm (37 mm with buttons), about 1.2 kg

The pictures show the pre-production model. It has a plug in place of the 14th button.

## Case Files

You can find the files you need to print in `stls_to_print/`:

* 1x `AlpenmeisterTEv1_frame.stl`: the case
* 1x `AlpenmeisterTEv1_logo.stl`: the logo inlay, print this in a translucent material if you want it to light up

The case is a single piece of 350mm x 230mm x 20mm, so you'll need a large printer that can use the full 350mm. I recommend PLA for stiffness. If the case has to take more mechanical stress, PETG is the better choice.

Print the case with the largest flat side, the front, facing down. I use organic (tree) supports that only start from the build plate. You should get supports at the mounts for the shoulder strap, at the hole for the Mini-XLR socket and at the overhang of the display.

The files for the acrylic panels are in `acrylic/`. You can send them to a laser cutting service. The buttons are mounted in the top panel, which has two layers:

* 1x `AlpenmeisterTEv1_top_outer_3mm.dxf`: outer layer, 3mm, with 24mm and 30mm button holes
* 1x `AlpenmeisterTEv1_top_inner_2mm.dxf`: inner layer, 2mm, with larger holes that leave space for the button clips

The bottom panel has two identical layers:

* 2x `AlpenmeisterTEv1_bottom_2mm.dxf`: 2mm

## PCB Files

You can find the files necessary to order the PCBs in `pcb/`. Every folder contains a gerber (the board itself), a BOM (the list of parts) and a CPL file (the positions of the parts). For one controller you'll need:

| Quantity | Folder | Revision | Description |
| --- | --- | --- | --- |
| 1x | `board_A` | 1.2 | Aux panel with the small buttons and the lockout switch |
| 1x | `board_B` | 1.21 | Main board with RP2040, case LEDs, screw terminals and USB host port |
| 1x | `board_C` | 1.2 | Hall effect board with the button connectors |
| 11x | `button_24mm` | 1 | PCB for the 24mm buttons |
| 3x | `button_30mm` | 1 | PCB for the 30mm buttons |

![The three controller boards A, B and C.](pictures/alpenmeisterTEv1_boards.png)

If you want to use the hall effect buttons in your own case, have a look at the [kit board](#kit-board) instead.

Ordering the PCBs will need some caution. If you want to order the boards please closely follow the instructions. Each of the five boards is configured separately, then you can check out all of them together.

### How to Order the PCBs
1. Go to JLCPCB.com
2. Click on "Order now"
3. Click on "Add gerber file" and choose the gerber file of the board
4. Use the default options (see reference at the end of these instructions), except those mentioned here:
    - PCB Color: choose your color, we would recommend black
    - Surface Finish: HASL (LeadFree) or OSP. OSP worked very well on another board of mine, but I have not tested it with the TE v1 boards. I ordered it with PCBA Type "Standard", it might not be available with "Economic". Do not store OSP boards for months before soldering, because the copper oxidizes and gets harder to solder
    - PCB Qty: 15 for `button_24mm`, 5 for all other boards. This is enough for one controller
    - Confirm Production file: Yes
5. Use the switch next to "PCB Assembly"
6. Use the default options for PCB Assembly, except those mentioned here:

    - **Confirm Parts Placement: Yes  
       THIS IS IMPORTANT, JLCPCB will make a production file to match the files we provide, please check if all components are where they should be**
    - Assembly Side: Top Side for all boards except board A
    - Board A has parts on both sides, the small buttons and the lockout switch on the bottom and the three connectors on the top. You have two options:
        - Without any soldering: choose Both Sides. This needs PCBA Type "Standard", which costs more
        - With a little soldering: choose Bottom Side, so the buttons and the switch are assembled for you, and solder the three connectors yourself. This is what I recommend, because I find the connectors easier to solder than the buttons
    - PCBA Qty: 2 for `board_A`, `board_B` and `board_C`. You only need one of each, but 2 is the minimum. Choose 15 for `button_24mm` and 5 for `button_30mm`, because you need 11 and 3 of them
    - Advanced Options: don't touch and leave as defaults

7. Click "Next"
8. Click "Next"
9. Click "Add BOM File" and choose the BOM file of the board, then click "Add CPL File" and choose the matching CPL file. Then click "Process BOM & CPL"
10. You will then be presented with the components that are used on the board, they should be in stock and selected. Only then click "Next". Do not proceed if some are missing and you don't know what they do. Two cases are normal: `H1` to `H7` are only screw holes and have no part, and on board A the connectors `CN44` to `CN46` are not placed if you chose Bottom Side
11. You might then see a prompt saying "The system detects components that may be offset from the PCB, does it try to automatically align it?" (sic). Click "Cancel".
12. Click "Save to Cart". Then repeat steps 2 to 12 until `board_A`, `board_B`, `board_C`, `button_24mm` and `button_30mm` are all in your cart. Every board has its own gerber, BOM and CPL file
13. Select all five boards in your cart and go through the "Secure Checkout" once, so you only pay shipping once

Please bear in mind: Do this at your own risk. It is your own responsibility to do the ordering process. We are not responsible for any mistakes in this instruction, as the actual ordering process might change at any time.
<details><summary>Click to see default options for reference</summary>

    PCB: 
    - Base Material: FR-4
    - Layers: 2
    - Dimensions: do not touch
    - PCB Qty: 5 is minimum
    - Product Type: Industrial/Consumer electronics
    - Different Design: 1
    - Delivery Format: Single PCB
    - PCB Thickness: 1.6mm
    - Silkscreen: White
    - Outer Copper Weight: 1oz
    - Via Covering: Tented
    - Min via hole size/diameter 0.3mm
    - Board Outline Tolerance: +/-0.2mm
    - Mark on PCB: Remove Mark
    - Electrical Test: Flying Probe Fully Test
    - Gold Fingers: No
    - Castellated Holes: No
    - Edge Plating: No
    PCB Assembly:
    - PCBA Type: Economic
    - Assembly Side: Top Side (except board A, see above)
    - Tooling holes: Added by JLCPCB
    - Parts Selection: By Customer
</details>

## Additional Hardware

You'll need some other hardware to assemble the whole controller:
* 14x Gateron Moonlight HE switches
* 3x 30mm and 11x 24mm SiTong button housings: round, snap-in, for full size MX switches (not low profile)
* Pointed flat head screws to fix the button PCBs in the housings: 6x M2.3x5 for the 30mm buttons and 22x M1.8x5 for the 24mm buttons. They are included if you buy complete SiTong buttons with switches
* 3x 4-pin JST PH 2.0mm pin headers, straight, through-hole (B4B-PH-K-S, LCSC part C131334), only if you solder the connectors of board A yourself
* 14x 5-pin JST PH 2.0mm cables for the buttons (see [Cable routing](#cable-routing) for the lengths)
* 2x 5-pin JST PH 2.0mm cables, 30cm, to connect board B and board C
* 3x 4-pin JST PH 2.0mm cables, 20cm, to connect board A and board B
* 1x 0.96" I2C OLED display, 128x64 ([example](https://de.aliexpress.com/item/1005006365881525.html)), with a 4-pin JST PH 2.0mm cable. Get the larger version, about 27mm wide with 23.5mm between the mounting holes. There is also a smaller one that does not fit. **The pin order differs between sellers, so compare the labels on your display with CN37 (SDA, SCK, +5V, GND) and connect the wires by their names.** SCL is the same as SCK, VCC is the same as +5V
* 1x 4-pin male Mini-XLR panel socket ([example](https://de.aliexpress.com/item/1005004536975732.html)) with a 4-pin JST PH 2.0mm plug (see [Mini-XLR](#mini-xlr) for the pin order)
* 1x 4-pin Mini-XLR to USB-A cable. You can't buy this one off the shelf, it is custom made. Solder it yourself or have it made for you (see [Mini-XLR](#mini-xlr) for the pins)
* Screws and heat inserts for the case ([example for the inserts](https://de.aliexpress.com/item/1005005999396008.html)):

| Where | Screws | Heat inserts | Hole in the case |
| --- | --- | --- | --- |
| Top panel (3mm + 2mm) | 6x M4x10 | 6x M4, 5mm outer diameter, up to 5mm long | 4.6mm wide, 6mm deep |
| Bottom panel (2mm + 2mm) | 6x M3x8 | 6x M3, 4mm outer diameter, 3mm long | 3.8mm wide, 7mm deep |
| Boards A, B and C (1.6mm) | 6x M3x5 | 6x M3, 4mm outer diameter, 3mm long | 3.8mm wide, 4mm deep |

Use screws with a flat underside of the head for the acrylic panels and the boards, no countersunk screws. The hex socket screws in the pictures are only a matter of taste.

You'll also need 2x M2.3x4 self-tapping screws for plastic, pointed and with a flat underside of the head, to fix the display. They go directly into the case without heat inserts. The holes are 2mm wide and 2.9mm deep. Check that the screws fit through the holes of your display.

Do not use longer screws. The inserts push melted plastic to the bottom of the holes, so there is less space than the hole depth suggests.

You will also need:

* 2x jumpers, 2.0mm pitch, for the empty button connectors
* Zip ties
* Braided sleeve or fabric tape for the cable bundle
* Soldering iron and solder, also for the heat inserts
* Multimeter
* Small screwdriver and hex keys
* JST PH contacts and a crimping tool, or cables that already have a plug on one end, for the display and the Mini-XLR socket
* optional: shoulder strap
* optional: authentication dongle

## Wiring

**Please check the polarity of every cable with a multimeter before you connect it. JST PH cables are sold with both pin orders and a wrong cable will put 5V on the wrong pin and can destroy the boards.** Pin 1 is marked on the boards with a small circle, a dot or a triangle.

Set the multimeter to continuity (the setting that beeps) and test the loose cable: pin 1 of one plug must only beep with pin 1 of the other plug, pin 2 only with pin 2 and so on.

All JST PH cables between the boards and buttons connect pin 1 to pin 1, pin 2 to pin 2 and so on. Shops usually call this "reverse" or "opposite" direction. This applies to the controller and the kit board.

### Between the boards

| Board B | connects to | Signals, starting with pin 1 |
| --- | --- | --- |
| CN40 (AUX1) | board A, CN44 (AUX1) | Start, Home, Select, Touch |
| CN42 (AUX2) | board A, CN46 (AUX2) | Up, Left, Down, Right |
| CN41 (AUX3) | board A, CN45 (AUX3) | GND, not connected, R3, L3 |
| CN27 (MUXCN1) | board C, CN25 (MUXCN1) | ADC0, ADC1, ADC2, LED data out, LED data return |
| CN28 (MUXCN2) | board C, CN26 (MUXCN2) | GND, +5V, S2, S1, S0 |
| CN37 (OLED) | OLED display | SDA, SCK, +5V, GND |
| CN39 (USB_MAIN) | Mini-XLR socket | D-, D+, +5V, GND |

### Mini-XLR

| Mini-XLR pin | Signal | USB cable color | JST pin on CN39 |
| --- | --- | --- | --- |
| 1 | D- | white | 1 |
| 2 | GND | black | 4 |
| 3 | D+ | green | 2 |
| 4 | +5V | red | 3 |

![Drawing of the female Mini-XLR plug with the notch at the top: D+ green on the left, D- white on the right, +5V red in the center, GND black at the bottom.](pictures/alpenmeisterTEv1_mini_xlr.png)

*The female Mini-XLR plug of the cable, seen from the front with the notch at the top. When you solder the plug you look at its back, where left and right are swapped. The back of the male panel socket in the case has the same order as this drawing.*

**The pin order of the Mini-XLR socket and the JST plug is not the same, so do not connect them 1 to 1.** This is the order on board B:

![Drawing of the USB_MAIN connector CN39 on board B with the wires from left to right: GND black, +5V red, D+ green, D- white.](pictures/alpenmeisterTEv1_usb_connector.png)

*Connector CN39 (USB_MAIN) on board B, seen from the top with the text upright. The small circle marks pin 1.*

1. Hold the empty JST plug over CN39 the way it fits into the connector and mark the side of pin 1.
2. Insert the wires into the plug from left to right as shown in the drawing: GND, +5V, D+, D-. A pre-made JST cable can have different colors, so go by the position and not by the color.
3. Solder the other ends to the Mini-XLR socket. Use the pin numbers printed on the socket.
4. Check all four connections with a multimeter before you plug it into board B. Swapping +5V and GND can destroy the board.

The USB cable is custom made. You need a USB-A cable with an open end and a 4-pin female Mini-XLR plug. Leave the shield of the cable unconnected at the Mini-XLR plug. Check every pin with a multimeter before you connect it to a PC or console.

**Alternative (not tested, at your own risk):** 4-pin GX12 connectors should fit into the same hole. The hole in the case is 12mm wide and the wall is 5mm thick. You need a GX12-4 panel socket and a matching plug for the cable. Use the same signals on both ends, the pin numbers of the table above only apply to Mini-XLR. Do not get GX16, it is too large.

### Button cables

The pin order is the same on the button PCBs, board C and the kit board.

| Pin | Signal |
| --- | --- |
| 1 | GND |
| 2 | Hall sensor |
| 3 | LED data in |
| 4 | LED data out |
| 5 | +5V |

### Button connections

The firmware expects the buttons on these channels. Channel 7 and 15 stay empty.

| Channel | Connector | Label on board C | Button | PS | Xbox |
| --- | --- | --- | --- | --- | --- |
| 0 | CN1 | MUX0 CH0 | Up | Up | Up |
| 1 | CN2 | MUX0 CH1 | B3 | Square | X |
| 2 | CN3 | MUX0 CH2 | B2 | Circle | B |
| 3 | CN4 | MUX0 CH3 | B1 | Cross | A |
| 4 | CN5 | MUX0 CH4 | R3 | R3 | RS |
| 5 | CN6 | MUX0 CH5 | Left | Left | Left |
| 6 | CN7 | MUX0 CH6 | R1 | R1 | RB |
| 7 | CN8 | MUX0 CH7 | - | - | - |
| 8 | CN9 | MUX1 CH0 | L2 | L2 | LT |
| 9 | CN10 | MUX1 CH1 | Down | Down | Down |
| 10 | CN11 | MUX1 CH2 | R2 | R2 | RT |
| 11 | CN12 | MUX1 CH3 | B4 | Triangle | Y |
| 12 | CN13 | MUX1 CH4 | L3 | L3 | LS |
| 13 | CN14 | MUX1 CH5 | Right | Right | Right |
| 14 | CN15 | MUX1 CH6 | L1 | L1 | LB |
| 15 | CN16 | MUX1 CH7 | - | - | - |

The LED data line runs from button to button, so an empty connector interrupts it. Put a jumper on pins 3 and 4 ("LED data in" and "LED data out") of CN8 and CN16 to pass the signal on. **Count from the triangle, which marks pin 1, and never touch pin 5 with the jumper, because it carries +5V.**

Set the switch SW22 so that it bypasses the unused connectors CN17 to CN24. With the text on board C upright, this is the left position, towards U6 and U7. If the case LEDs stay dark, try the other position.

### Cable routing

![Drawing of the cable routing seen from the back. All button cables meet in the center and run as one bundle between L2 and Up to board C.](pictures/alpenmeisterTEv1_cable_routing.png)

*This drawing and the cable lengths below are calculated from the design files and have not been tested in a real build. No guarantee that they fit.*

All button cables meet in the center below L1 and run as one bundle between L2 and Up to board C.

| Buttons | Best length | With 20cm and 30cm cables only |
| --- | --- | --- |
| Up, L2 | 15cm | 20cm |
| B1, L1 | 20cm | 20cm |
| B2, B3, B4, R2, Right, Down | 25cm | 30cm |
| L3, Left, R1, R3 | 30cm | 30cm |

* R1 is the tightest one and may need a longer cable, so check it before you bundle the cables.
* Every cable has 5 wires. Use thin cables with a wire diameter of 1.3mm or less, because there are only about 5mm between the plugs on board C and the bottom panel.
* Turn the button PCBs so that their connectors face the center.
* Connect the upper row on board C first (CN9 to CN15), then the lower row (CN1 to CN7). Bend the cables flat towards the large opening of the case and do not bundle them on top of the board.
* Fold spare cable inside the bundle between L2 and board C, then cover the bundle with a braided sleeve or fabric tape.

## Assembly

![Exploded view of the controller with all parts labeled, from the button housings at the top to the bottom panel screws.](pictures/alpenmeisterTEv1_exploded.png)

![Back view of the controller, showing the boards at the top, the hall effect board at the bottom and the button cables.](pictures/alpenmeisterTEv1_back.jpg)

*This photo shows an alternative wiring with different cable lengths. The buttons are mapped completely differently here, so do not copy the connections from the photo. Use the table in [Button connections](#button-connections) instead.*

1. Flash firmware onto board B. Follow [these instructions](https://gp2040-ce.info/installation/). Use the `AlpenmeisterTEv1` firmware, version 0.8.0 or newer, from the [GP2040-CE downloads page](https://gp2040-ce.info/downloads). Connect the USB-C port of board B to your PC, hold the BOOTSEL button and press RESET. A new drive appears, copy the firmware file onto it. **Only use the USB-C port while the Mini-XLR cable is not connected, never use both at the same time.**
2. Melt the heat inserts into the case: 6x M4 on the top, 6x M3 on the bottom and 6x M3 for the boards (2 per board). The case has 8 holes for the boards, but 2 of them are not needed: boards A and B have two holes right next to each other at the outer end, use only one of them.
3. Press the logo into the case, it is held by clamping. Fix the OLED display with the two small screws and tighten them only slightly, they cut into the plastic. Then put the Mini-XLR socket into its hole and tighten the nut.
4. Solder the three connectors to the top side of board A if they were not assembled for you. The pins are not in the middle of the connector, so turn it until it fills the white outline on the board. Then screw boards A, B and C into the case. Board A goes behind the aux panel, board B behind the logo and board C into the bottom part.
5. Connect the boards, the OLED display and the Mini-XLR socket (see [Wiring](#wiring)).
6. Put the switches and button PCBs into the button housings and fix the PCBs with the small screws.
7. Put the top acrylic panel, with the optional artwork underneath, onto the case, screw it on with the 6x M4x10 screws and insert the buttons. The three 30mm buttons are L1, L2 and Up.
8. Connect each button to its channel on board C, put the jumpers on CN8 and CN16 and set SW22.
9. Route the cables and tie them together with zip ties (see [Cable routing](#cable-routing)).
10. optional: Connect the authentication dongle to the USB host port on board B.
11. Connect the controller to a PC and test all buttons and LEDs. To change settings, for example the sensitivity of the buttons, hold Start while you plug in the controller and open http://192.168.7.1 in your browser. You can find more in the documentation of the [web configurator](https://gp2040-ce.info/web-configurator/) and the [hall effect add-on](https://gp2040-ce.info/add-ons/hall-effect-trigger).
12. Put on both layers of the bottom acrylic panel and screw them on with the 6x M3x8 screws.
13. Enjoy.

## Kit Board

![Drawing of the kit board with labels for all connectors, buttons and screw terminals.](pictures/alpenmeisterTEv1_kit.png)

The kit board (`pcb/kit`, revision 1.0) is a universal board for your own builds. It has the same footprint as an Advanced Breakout Board or a Brook Fighting Board and combines the functions of boards B and C:

* 16 connectors for hall effect buttons
* Screw terminals for regular arcade buttons
* USB-B and USB-C ports, connect only one of them to your console or PC
* USB-A host port for authentication dongles
* OLED connector (SDA, SCK, +5V, GND)
* Web config, reset and bootsel buttons

It uses the same pins as the controller, so you can start with the `AlpenmeisterTEv1` firmware. Assign your buttons to the hall effect channels and adjust the LEDs in the web configurator. The table on the board shows the multiplexer and channel of every connector. It uses the same [button cables](#button-cables) as the controller. If you leave a connector empty between two buttons, put a jumper on its pins 3 and 4.

## Details

![Shoulder strap, corner loops and angled OLED display.](pictures/alpenmeisterTEv1_details_strap_oled.jpg)
![Cable hooks, aux panel and Mini-XLR connector.](pictures/alpenmeisterTEv1_details_cable_aux.jpg)

## Licensing

Alpenmeister TE v1 Controller © 2025-2026 by Alpenmeister is licensed under [Creative Commons Attribution-NonCommercial 4.0 International](https://creativecommons.org/licenses/by-nc/4.0/). You can find the full text in [LICENSE](LICENSE).

This is a short summary, only the license text itself is binding:

* You may build, modify and share this design for non-commercial purposes.
* Please give credit: name Alpenmeister, link to this repository and to the license, and mention your changes.

**Commercial use is not covered by this license and needs my written permission in advance.** This includes selling the files, PCBs, parts, kits or complete controllers based on this design, modified or not, as well as building them for others for payment. If you are interested, please [contact me](#contact).

The Alpenmeister name and logo are not part of the license. Please do not present your own builds as official Alpenmeister products.

All files are provided as they are, without any warranty. You build and use this controller at your own risk.

## Credits

The button PCBs (`pcb/button_24mm` and `pcb/button_30mm`) are based on [OSBMX-HE](https://github.com/InfraredAces/GP2040-CE-projects/tree/main/OSBMX-HE) by [InfraredAces](https://github.com/InfraredAces) and used with permission. The rights to the original design remain with InfraredAces.

## Contact

You can find me (@ALPNMSTR) on the [Open Stick Community Discord](https://discord.gg/k2pxhke7q8).
Or on [Alpenmeister.com](https://alpenmeister.com/en/)
