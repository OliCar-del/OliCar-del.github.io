---
layout: post
title: ToastControl - Toaster Oven Reflow Controller
description: A USB-powered ESP32-C6 controller for a toaster reflow oven, with K-type temperature sensing, an external SSR and a physical heater-enable switch. A two-layer PCB designed for hand assembly and modification.
skills:
  - Schematic Capture & PCB Layout (KiCad)
  - Component Selection & Cost Engineering
  - Thermocouple Interfacing
  - Embedded Hardware (ESP32-C6)
  - Fault Analysis & Hardware Interlocks
tags: [PCB Design, ESP32-C6, Reflow, Temperature Control]
areas: [pcb, embedded, control]
order: 5.5
image: /projects/toastcontrol/board-angled.jpg
thumb: /projects/toastcontrol/thumb.webp
image_alt: Angled KiCad render of the ToastControl PCB, showing the ESP32-C6 module, thermocouple input and heater-control connections.
permalink: /projects/toastcontrol/
---

## Project Overview & Requirements

I designed ***ToastControl*** to turn a low-cost benchtop toaster oven into a reflow-soldering tool for small PCBs at home. The scope is one oven, one thermocouple and one solid state relay (SSR), with a local interface for selecting and running a solder profile.

| Requirement | Design basis |
| --- | --- |
| Control | PID temperature control through one external SSR; profiles defined in firmware. |
| Interface | Profile selection, target and actual temperature on an OLED; UP, DOWN and SELECT buttons, phase LEDs and a buzzer. The build I use leaves the OLED and buzzer off and reports setpoint and temperature over WiFi. |
| Power | 5V USB-C input, with no mains voltage on the controller PCB. |
| Construction | Fixed 100 × 100mm outline, two copper layers and footprints suitable for hand soldering. |
| Cost | Total system budget below A$500, including the oven and external switching hardware. |

The control brief specifies preheat, soak, reflow and cooling phases, with sensor faults inhibiting heat. It also calls for recording profile tracking through USB serial, WiFi or the module's flash, avoiding a separate storage device.

## Sensing, Power & Interface

The **MAX31855K** provides K-type thermocouple conversion, cold-junction compensation and fault reporting over SPI. Ferrite beads and a differential capacitor filter the probe input. Using a dedicated converter keeps the low-level thermocouple measurement out of the ESP32's ADC path.

{% include image-gallery.html images="thermocouple.svg" height="360" caption="Thermocouple input: filtering, MAX31855K conversion and the SPI connection to the controller." %}

USB-C supplies 5V through a resettable fuse and the POWER switch; an AP2112K regulator supplies the 3.3V logic. The ESP32-C6's native USB Serial/JTAG shares that connector, so no separate USB-to-UART bridge is needed. A UART header remains available for a serial console.

I chose a generic 1.3-inch SH1106 OLED to keep the interface inexpensive. Two solder jumpers select the display's power-pin order, accommodating the common module variants. Four LEDs identify the profile phases independently of the display.

## Heater Control & Fault Boundaries

A BSS138 switches the external SSR's low-voltage input, with a gate pull-down holding the command off during reset. The **double-pole HEAT switch** opens both SSR input wires, giving a physical disconnect independent of the microcontroller. The SSR and its mains connections belong in a separate earthed enclosure.

{% include image-gallery.html images="heater-control.svg" height="430" caption="Heater-control circuit: the double-pole HEAT switch, low-side driver, SSR indicator and filtered voltage feedback." %}

The orange HEAT LED sits across the SSR input. A divided and filtered sense connection lets the controller observe the input supply and its voltage drop under load. This is *low-voltage feedback*: it cannot confirm that the mains output has switched off. An SSR that fails short remains outside the protection provided by the HEAT switch.

The heater drive also influenced the pin allocation. GPIO2 places the drive beside ground and the sense pin on the module, reducing the chance that a bridge to a neighbouring pad would assert heat. Fault behaviour affected both the schematic and the physical layout.

## PCB Layout & Hand Assembly

> “Cost before looks” — the design brief.

The two-layer constraint made placement and GPIO assignment closely related. I arranged peripherals around the module's pin groups and concentrated routing on the top layer, retaining the bottom primarily as a ground plane. Ground stitching joins the pours, with additional vias along the board edge.

{% include image-gallery.html images="board-top.webp" height="600" caption="Top view of the 100 × 100mm board: labelled connectors, accessible power links, the optional XIAO socket and the prototyping area." %}

The board includes removable power links, rail test points and a 30-hole prototyping area. These provide access for isolating supplies and adding small circuit changes. Larger solder pads and clearance around joints take priority over density. Keeping most tracks on top also makes later cuts and wire links easier.

An optional XIAO ESP32C6 socket connects through normally unfitted links. It provides an alternative route to UART, the SSR drive and two phase LEDs. Its limited connections make it a useful modification option without treating it as a second, complete oven controller.

## Assembled Board

I hand-soldered the rev E board with an iron and inspected every joint under a digital microscope. I then brought it up link by link in the order printed on the silkscreen, checking each rail before fitting the next. The firmware runs on the finished board.

I left the OLED, buzzer and XIAO socket off the build I use. The controller publishes the setpoint and measured temperature over WiFi instead.

{% include image-gallery.html images="assembled-board.jpg" height="600" caption="The assembled rev E board running from USB-C, built without the OLED, buzzer and XIAO socket." %}

## Design Lessons

The layout tied pin assignment to component placement: moving a function to another suitable GPIO can remove a crossing without cutting the ground plane. The OLED jumpers address a different practical issue, where a common controller name does not guarantee a common module pinout.

The heater circuit required a clear distinction between commanding heat off, physically disconnecting the SSR input and isolating mains power. Keeping those boundaries explicit helped define what the switch, feedback circuit and software requirements can each cover.
