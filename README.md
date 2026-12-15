# USB-C Lab Bench Power Supply with Magnetic Lamp

![Photo of the USB-C lab bench power supply: the white case with the colour display of the power module and the red work lamp on top](images/cover.jpg)

A variable bench power supply small enough for a backpack. It runs from a USB-C PD charger or power bank: a trigger board asks the charger for 20 V, and a digital buck-boost module with a colour display lets you set the output voltage and current limit with buttons and a knob, while it shows the current your circuit draws. The output leads end in alligator clips on an XT60 plug, so you can swap in other connectors, and they store in a pocket in the front. On top, a work lamp with three 1 W LEDs snaps on with magnetic pogo connectors, and it has a small tray for screws.

Remix of [Portable USB-C Lab Bench Power Supply With Magnetic Lamp](https://www.instructables.com/Portable-USB-C-Lab-Bench-Power-Supply-With-Magneti/) by Giovanni Aggiustatutto, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The six print files this build uses are in `print-files/`; the files attached to the original Instructable (print files and the author's step photos) are in `source/upstream/`.

A pocket-size variable bench power supply. A USB-C PD trigger board asks your charger (or power bank) for 20 V, and an
XY-SK120 buck-boost module with a colour display turns that into 0-36 V with an adjustable current limit. The output
leads end in alligator clips on an XT60 plug and store in a pocket in the front. A work lamp with three 1 W LEDs snaps
onto the top with magnetic pogo connectors and has a small tray for screws.

There is no firmware: the power module and the PD trigger board are ready-made boards.

Design: Portable USB-C Lab Bench Power Supply With Magnetic Lamp by Giovanni Aggiustatutto, CC BY-NC-SA 4.0 —
https://www.instructables.com/Portable-USB-C-Lab-Bench-Power-Supply-With-Magneti/ . This guide and parts list were
written by Hawkridge; the print files are unchanged. This remix has not been built and tested by Hawkridge yet.

### What you need

The Bill of Material lists every part with a link. In short:

- XY-SK120 buck-boost power module (6-36 V in, 0-36 V and up to 6 A out, 120 W, colour display).
- A USB-C "PD TRIGGER" board with one push button, five LEDs marked 5 V / 9 V / 12 V / 15 V / 20 V and a 2-pin screw
  terminal.
- A USB-C PD charger that offers 20 V (65 W recommended) and a USB-C to USB-C cable rated 3 A / 60 W or more. A USB-C
  PD power bank with 20 V output also works.
- 16 AWG silicone wire (red and black), two insulated alligator clips (45-55 mm), XT60 plug pairs.
- Two pairs of 2-pin magnetic pogo connectors (stadium-shaped body; cut any mounting ears off flush).
- For the lamp: three 1 W white LEDs on 20 mm star boards, an LD24AJTA constant-current LED driver, a 16 mm round
  2-pin rocker switch, a 92 mm piece of 3 x 25 mm aluminium flat bar, thermal paste, a 36 x 94 mm piece of 2 mm acrylic
  (frosted, or clear that you sand) and black electrical tape.
- Screws and nuts: 6 x M3 heat-set inserts (M3 x 5 x 4 mm, 5 mm outside diameter), 6 x M3 x 8 black countersunk
  screws, 6 x M3 x 8 socket-head screws and 6 x M3 nylon lock nuts.
- Heat-shrink tubing, small cable ties, a hook-and-loop cable tie, solder, hot glue, and white, red and black PLA.
- Tools: soldering iron with temperature control, a multimeter with a DC mA range, drill with a 3.2 mm bit, hacksaw,
  file, fine sandpaper, small screwdrivers.

### 1. Print the parts

| Part | Qty | Colour (original) |
|---|---|---|
| Enclosure (main case) | 1 | white |
| Rear panel | 1 | white |
| Lamp | 1 | red |
| Lamp rear panel | 1 | red |
| Inner wall (slides inside the lamp) | 1 | black |
| Plastic washer | 6 | black |

The largest parts are about 102 x 101 x 56 mm (enclosure) and 102 x 77 x 38 mm (lamp), so any 180 mm bed is enough.
Use PLA, 3 walls and 15-20 % infill. The black inner wall stops the LED light from glowing through the red lamp body,
so print it opaque. The washers are tiny (5.6 mm, 0.6 mm thick): print several spares.

### 2. Set the heat-set inserts

With the soldering iron at about 230 C, press four M3 inserts into the four corner holes of the enclosure (they hold
the rear panel) and two into the holes on the two sides of the lamp rear panel. The holes are 4.6 mm across, made for
inserts with a 5 mm outside diameter. The original used 6 mm long inserts; 4 mm long ones hold the screws as well.

### 3. Fit the power module and the USB-C input

1. Snap the XY-SK120 into the front opening of the enclosure, display facing out. Its input and output screw terminals
   sit on a plug-in block, so you can pull the block off to reach the screws later.
2. Glue the PD trigger board with hot glue so its USB-C socket lines up with the 4 x 10 mm hole in the side of the
   enclosure. Keep the button reachable until you have set the voltage.
3. Connect your charger to the trigger board and press the button until the **20 V** LED lights. The board remembers
   the choice. A charger that cannot give 20 V makes the board fall back to 15, 12 or 9 V; see Troubleshooting.
4. Unplug the charger. Run two short 16 AWG wires from the trigger board's + and - screw terminals to the module's
   input + and -. Check the polarity marks on both boards twice.

### 4. Output leads

1. Solder a red and a black 16 AWG lead (about 30 cm each) to the alligator clips, then slide the insulating boots back
   over them.
2. Cut both leads near the middle and solder an XT60 pair into them, with heat-shrink on every joint. The female
   (socket) half goes on the side that comes from the power supply, so its live contacts are shrouded.
3. Pass the supply-side leads through the hole in the top-right corner of the front pocket and screw them to the
   module's output + and -.
4. To use other output connectors (a barrel plug, test hooks), solder them to more XT60 halves that mate with the
   supply-side one.

### 5. Magnetic connectors on the case

The case carries two connectors in the two slots on top. They are wired in parallel but fitted in opposite directions,
so the lamp works whichever way round you put it on.

1. Decide which end of a connector is +. The original used the round end for + and the square end for -; if both ends
   of your connectors look the same, mark the + end with a paint dot.
2. Link the two connectors with short wires, + to + and - to -, so that when they sit in their slots their + ends point
   in opposite directions.
3. Solder two leads to one connector and take them to the trigger board's + and - output terminals, together with the
   module input wires. The connectors therefore carry the 20 V from the charger, not the adjustable output.
4. Cover the joints with heat-shrink, push the connectors into the slots and fix them with hot glue.
5. Close the rear panel with four black M3 x 8 countersunk screws.

### 6. LED bar for the lamp

1. Cut a 92 mm piece of the aluminium flat bar and file it so it rests on the two supports inside the lamp, behind the
   black inner wall. Any flat aluminium 20-30 mm wide works.
2. Lay out the three LED stars along the bar, mark two holes per star and drill them 3.2 mm.
3. Put a thin layer of thermal paste under each star and fix it with two M3 x 8 screws and nylon lock nuts. Put a
   printed washer under every screw head so the head cannot short the + and - pads of the star.
4. Wire the three LEDs in series: + of one LED to - of the next. Two leads remain: + of the first LED and - of the last.

### 7. LED driver and current setting

The three LEDs need about 3 x 3.4 V = 10.2 V. The LD24AJTA driver takes the 20 V and holds the LED current constant.
Set it to **180-200 mA**: that is bright and keeps 1 W LEDs (350 mA maximum) cool.

Use the finished power supply as a safe bench source for this step:

1. Solder the LED string to the driver's output pads (+ to LED +).
2. Connect your multimeter in series with the LED string, in the DC mA range.
3. Connect the driver input to the power supply's output leads. On the module set **20 V** and a current limit of
   **0.15 A**. That limit keeps the LED current below about 300 mA even if the trimmer starts at full current.
4. Switch the output on and turn the small trimmer on the driver slowly until the meter reads 180-200 mA.
5. Switch off and remove the meter.

If the trimmer is so touchy that you cannot hit the range, do as the original build: remove the trimmer and solder
fixed resistors in its place. The original reached the right current with 10 kOhm + 3.3 kOhm in series; your board may
need a different pair, so try values from the resistor kit and measure each time.

### 8. Lamp wiring

| From | To |
|---|---|
| Lamp magnetic connector + | switch pin 1 |
| switch pin 2 | LED driver input + |
| Lamp magnetic connector - | LED driver input - |
| LED driver output + / - | LED string + / - |

1. Link the two lamp connectors exactly like the case pair: + to +, - to -, fitted in opposite directions.
2. Wire one of them as in the table, with the round switch in the + line. Insulate every joint.
3. Test before you close anything: put the lamp connectors onto the case connectors with the switch off, plug in the
   charger, and measure about 20 V with the correct polarity at the driver input. Then switch the lamp on.

### 9. Assemble the lamp

1. Cover the long edges of the acrylic diffuser (36 x 94 mm, frosted or sanded on both sides with 180 then 320 grit)
   with black electrical tape so no light leaks around it.
2. Slide the diffuser into the lamp and push the black inner wall in behind it; the wall holds it in place.
3. Glue the LED bar onto the two supports with hot glue, with the LEDs centred in the window.
4. Push the switch into the 15 mm hole in the top of the lamp. If it is tight, widen the hole a little with a round
   file. You may have to unsolder its wires to pass it through, then solder them back and cover the joints with
   heat-shrink.
5. Put the two lamp connectors loosely in the slots in the bottom of the lamp. Set the lamp on the power supply and let
   the magnets pull the connectors into line, then lift it off carefully and fix them with hot glue.
6. Tie the driver board to the wiring with a small cable tie and close the lamp rear panel with two black M3 x 8
   countersunk screws, one from each side.

### 10. First use

1. Plug the charger into the side USB-C socket. The module display lights up.
2. Set the output voltage and current limit with the module's buttons and knob (see the module's manual), then switch
   the output on. Start every new circuit with a low current limit.
3. Snap the lamp on top in either direction and switch it on.
4. Store the leads in the front pocket and hold them with a hook-and-loop tie on the hook at the back.

**Power limit:** a 65 W charger supplies about 60 W, about half of what the XY-SK120 can deliver. Keep the output below
about 50 W: 5 V at 6 A (30 W) or 12 V at 4 A (48 W) is fine, 24 V at 3 A (72 W) is not. If the load asks for more, the
charger switches off and the display goes dark. Unplug the charger and set a lower current limit.

### Troubleshooting

- **Display stays dark:** check that the trigger board's 20 V LED lights. If no LED lights, try another cable; some
  cables only carry 5 V.
- **The trigger board shows 15, 12 or 9 V instead of 20 V:** the charger cannot supply 20 V. The power supply still
  works but its output and power are lower, and the lamp may not light at 9 V. Use a charger or power bank that lists
  20 V on its label.
- **Power cuts out under load:** the charger hit its power limit (see the power limit note above).
- **Lamp flickers or is dim:** check the magnetic connectors seat flat, and re-check the LED current (step 7).
- **Lamp works only one way round:** one of the connector pairs is wired + to -. Measure each connector and fix the
  pair that is reversed.
- **LEDs get hot:** the current is set too high, or the thermal paste is missing. Reduce to 180 mA.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-usb-c-pd-lab-bench-power-supply/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=usb-c-pd-lab-bench-power-supply)
- [Bill of Material (PDF)](docs/USB-C%20Lab%20Bench%20Power%20Supply%20with%20Magnetic%20Lamp%20-%20remix%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/USB-C%20Lab%20Bench%20Power%20Supply%20with%20Magnetic%20Lamp%20-%20remix%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 6 print files (STL) this build uses: enclosure, rear panel, lamp, lamp rear panel, lamp inner wall and plastic washer, unchanged from the original.
- `source/upstream/` - the files attached to the original Instructable (`Instructable, published 2025-10-12`): the 6 STL files in `files/` and the author's step photos in `images/`. Unchanged.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and its licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Giovanni Aggiustatutto, Portable USB-C Lab Bench Power Supply With Magnetic Lamp - https://www.instructables.com/Portable-USB-C-Lab-Bench-Power-Supply-With-Magneti/ (Instructable `Instructable, published 2025-10-12`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, its print files and photos were published by Giovanni Aggiustatutto under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt`). This remix is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms.

Changes in this repository: a new build guide (printing, inserts, the USB-C power path set to 20 V, output leads on XT60, magnetic connectors, the LED bar, setting the LED current safely, lamp wiring, first use with the charger power limit, troubleshooting) and a Bill of Material with current US-available parts, including the USB-C PD charger it needs. Print files unchanged.
