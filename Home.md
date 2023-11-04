This wiki describes only build steps required for the HillSideView that are different from the original [Hillside wiki](https://github.com/mmccoyd/hillside/wiki).

3x6                       |  3x5
:-------------------------:|:-------------------------:
![](https://github.com/wannabecoffeenerd/HillSideView/blob/main/hillsideview46/doc/image/hsv_3x6.jpg)  |  ![](https://github.com/wannabecoffeenerd/HillSideView/blob/main/hillsideview46/doc/image/hsv_3x5.jpg)

## Soldering the MCU with mill-max sockets

First set up the nice!nano by soldering pins to it. Use two 12 pin long mill-max sockets and one 3 pin long set and place them on a breadboard in the nice!nano pin layout. Add some polyamide tape on the sockets to prevent solder from getting into the sockets. Make holes in the tape and add pins to the sockets.
![](https://github.com/wannabecoffeenerd/HillSideView/blob/main/hillsideview46/doc/image/nice_nano_millmax_prep.jpg)

Then press the pins down, place the nice!nano on and solder the pins to the nice!nano.
![](https://github.com/wannabecoffeenerd/HillSideView/blob/main/hillsideview46/doc/image/nice_nano_soldering.jpg)

If you are planning to use a battery that is **larger than 500 mAh**, then you can setup the nice!nano for fast charging the battery by soldering these pads together.
![](https://github.com/wannabecoffeenerd/HillSideView/blob/main/hillsideview46/doc/image/nice_nano_fast_charging.jpg)

Take the MCU+sockets assembly off the breadboard and solder them to the **underside** of the PCB. The best way to tell you're doing the right thing is to solder the MCU on the side that **does not** have the soldered SMT components. And on that side, the sockets to use are the ones that have a box drawn around them and have solder pads on the top side.
![](https://github.com/wannabecoffeenerd/HillSideView/blob/main/hillsideview46/doc/image/millmax_soldering.jpg)

## Soldering switches and hotswap sockets

Start by first placing hotswap sockets on a few switches.
![](https://github.com/wannabecoffeenerd/HillSideView/blob/main/hillsideview46/doc/image/hotswap_on_switch.jpg)

With the hotswap sockets on, place the switches on the PCB and ensure they're fully seated.
![](https://github.com/wannabecoffeenerd/HillSideView/blob/main/hillsideview46/doc/image/hotswap_switch_on_pcb.jpg)

Then solder all the hotswap sockets on the underside of the PCB.
![](https://github.com/wannabecoffeenerd/HillSideView/blob/main/hillsideview46/doc/image/hotswap_soldering.jpg)

It is a good idea now to take out each switch and ensure that no solder is inside a hotswap socket causing the switch to be stuck.

## Batery soldering

Before soldering a battery first solder the power switch to the PCB and put it in the power off state.

Then, using a multimeter, ensure that the battery polarity is right, i.e, the red wire is actually positive and the black wire is actually negative. There are instances where batteries have these swapped and that can cause big issues if not caught at this stage.

Then solder the battery to the PCB with ensuring the postive and negative sides are soldered to the pins labeled `Bat Pos` and `Bat Neg` respectively.
![](https://github.com/wannabecoffeenerd/HillSideView/blob/main/hillsideview46/doc/image/battery_soldering.jpg)

## Display

The last step is to solder the display. You must solder it to the pins labeled `DS1` on the **top side** of the PCB. You can either directly solder it using the dupont pins that came with the nice!view or using mill-max sockets like with the MCU. You might also add some double sided tape between the MCU pins to support the top side of the display.
![](https://github.com/wannabecoffeenerd/HillSideView/blob/main/hillsideview46/doc/image/nice_view_support_tape.jpg)

After soldering the display, this is what the assembled PCB should look like with the MCU under the PCB and the display above it.
![](https://github.com/wannabecoffeenerd/HillSideView/blob/main/hillsideview46/doc/image/hsv_display_pcb_mcu_side_view.jpg)