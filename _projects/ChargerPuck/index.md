---
layout: post
title: Charger Puck - 135W USB Charging & Lighting Panel
description: A compact ten-port USB charging panel for my Defender, powered by its auxiliary LiFePO4 battery. Five USB-C and five USB-A outputs each have their own buck converter, with local and ESP32 WiFi switching for charging devices and controlling USB lighting.
skills:
  - Schematic Capture & PCB Layout (KiCad)
  - Six-Layer PCB Routing
  - Switchmode Power Supplies
  - ESP32 & I/O Expansion
  - Port Protection & Thermal Management
  - Reflow Assembly & Hardware Debugging
tags: [PCB Design, ESP32, USB Power, Reflow Assembly]
areas: [pcb, embedded, power]
order: 5
image: /projects/ChargerPuck/charger_puck_fabircated+top.png
thumb: /projects/ChargerPuck/charger_puck_fabircated+top.png
image_alt: Top-side KiCad render of Charger Puck, showing ten USB ports, local controls, buck-converter stages and the battery input terminal.
permalink: /projects/ChargerPuck/
---

## Project Overview & Scope

I designed ***Charger Puck*** as a compact, cost-conscious charging panel for up to ten USB devices, running from the auxiliary LiFePO4 battery in my Defender 110. Each port has its own buck converter and can be switched independently at the panel or remotely through the ESP32 over WiFi.

The panel is intended for the cabin of [my Defender rebuild]({{ '/projects/defender-rebuild/' | relative_url }}), so phones, power banks and other small devices can charge while camping or on the road. Space is limited, and keeping the PCB around 100mm square also helped keep fabrication costs down. USB-powered cabin and exterior lights give the same panel a second job: switching the lights without getting out of bed.

{% include image-gallery.html images="bed-finished.jpg" height="360" caption="The Defender cabin and bed platform: the space the charging and lighting panel is intended to serve." %}

| Requirement | Design basis |
| --- | --- |
| Supply | Auxiliary LiFePO4 vehicle battery, nominally 12.8V. |
| USB-C outputs | Five ports at 5V / 3A each. |
| USB-A outputs | Five ports at 5V / 2.4A each. |
| Power conversion | Ten buck converters, one for each output. |
| Control | Independent local switching and remote port control through the ESP32. |
| Construction | 102 × 102mm PCB, six copper layers and components on both sides. |

The specified port ratings add up to **135W**. I allowed for a **150W design maximum** when considering power distribution and heat management; that is separate from the combined output rating above.

I wanted one fabricated board to serve as both the prototype and the final unit. That shaped the design as much as the port count: test points, isolation links and access for staged bring-up were worth the space they occupied. A more polished revision is possible, but for a one-off installation I put the effort into making this board practical to assemble, debug and repair.

## Port Power & Protection

Giving every port its own converter makes the board repetitive, but it keeps each output's power stage and control local to that port. It also means fitting ten switching supplies, their protection circuitry and their control connections into the same small outline.

The port circuitry provides protection and status monitoring for:

- Over-temperature, with a 71°C threshold.
- VBUS over-voltage and over-current.
- D+/D− over-voltage and, on USB-C ports, CC over-voltage.
- VCONN over-current on USB-C ports.
- USB-C attachment and sink detection.
- Port enable/disable control from the local interface or ESP32.

The individual output ratings remain 3A for USB-C and 2.4A for USB-A. Independent switching matters for the lighting use as well as charging: a lamp can be turned off while the other ports remain available.

## Designing for the Defender

The vehicle installation influenced both the connections and the thermal design. I chose a large two-pin WAGO spring terminal for the battery input, with vibration in mind. The connector also needed to suit the wiring required by the combined load, rather than just the current of one USB port.

My black Defender can become a greenhouse in the sun. Fan control, temperature sensing, thermal lockout and output throttling are therefore part of the design. The challenge is not just moving power through the board, but doing it in a small cabin panel with ten nearby heat sources and potentially high ambient temperatures.

## Six-Layer PCB Layout

This was my first six-layer KiCad board. The 102 × 102mm outline was the largest I could use within the fabrication price bracket I was targeting. Fitting ten ports and 54 I/O signals into it made placement and routing closely related: each repeated circuit still had to work around connectors, mounting space and neighbouring channels.

{% include image-gallery.html images="c5_a1_routing.png" height="600" caption="Routing around USB-C channel C5 and USB-A channel A1: power pours, Kelvin sense traces and control signals compete for space in the corner." %}

The corners were particularly awkward. With 32 connections per port, I had to fit USB D+/D− pairs, switching copper, Kelvin sense traces and enable/fault signals into a small area. Repeating a circuit did not make its routing automatic; the available space changed around the board edge.

Components on both sides and internal ground, power and signal layers gave me room to distribute the circuitry. The layout had to balance current paths and heat spreading with return paths and separation around the switching nodes.

{% include image-gallery.html images="charger_puck_fabircated+top.png" height="560" caption="Top-side KiCad render: five USB-C and five USB-A ports, local controls and repeated buck-converter stages arranged around the board edge." %}

## Assembly & Bring-Up

With roughly 600 components and VQFN packages, this board pushed my home assembly setup much further than a sparse, hand-soldered PCB. I used the toaster oven with my [ToastControl PID controller]({{ '/projects/toastcontrol/' | relative_url }}) for reflow assembly.

{% include image-gallery.html images="charger_puck_fabircated+bottom.png" height="560" caption="Underside KiCad render: the ESP32, supporting control circuitry and labelled test points and links for individual port rails." %}

The isolation links and rail test points were included so bring-up could be staged, checking supplies and individual channels before enabling more of the board. With this many parts and connections, access for fault finding was a practical requirement. I expected to make fixes on the first board and wanted somewhere to probe, disconnect or add a wire without fighting the layout.

## Design Lessons

The small outline saved fabrication cost but moved complexity into routing and assembly. Ten similar channels still created a lot of opportunities for a placement, connection or soldering mistake, especially with components on both sides.

For this project, a useful final board also had to be a useful prototype. Keeping the test points, isolation links and repair access was a deliberate trade-off. The result is a dense personal build shaped around a particular vehicle and the tools I had available to assemble it.
