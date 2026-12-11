---
layout: post
title: MPPT Solar Charger - Revision 2
description: A four-switch buck-boost solar charger for the LiFePO4 auxiliary battery in my Defender, with BQ25756 charge regulation, ESP32-C6 supervision and revised protection circuitry.
skills:
  - Power Electronics & Battery Charging
  - Schematic Capture & PCB Layout (KiCad)
  - Component Selection & Tolerance Analysis
  - Embedded Supervision (ESP32-C6)
  - Protection & Thermal Design
tags: [MPPT, Buck-boost, PCB (KiCad), ESP32]
areas: [power, pcb, embedded]
image: /projects/mppt/hero.jpg
image_alt: KiCad render of the revision 2 MPPT charger board, showing the solar and battery terminals, blade fuses, bulk capacitors and buck-boost inductor.
thumb: /projects/mppt/thumb.webp
permalink: /projects/mppt/
---

## Project Overview

I designed this charger for the [314Ah LiFePO4 auxiliary battery in my Defender](/projects/lifepo4-battery/). The battery supplies the fridge and other equipment on camping trips; the charger replenishes it from a 200W solar panel. Revision 2 extends the original design with ESP32 monitoring and control, revised charge settings and changes to the protection and thermal design.

{% include image-gallery.html images="board-angled.webp" height="560" caption="KiCad render of the revision 2 board. The layout is routed; the board has not been built yet." %}

## Design Requirements

The electrical requirements come from the panel and battery combination, with the charger housed beneath the seat in the battery box.

| Requirement | Design basis |
| --- | --- |
| Solar source | One 200W panel, with 20.51V at maximum power and 22.98V open circuit, connected by a 5m lead. |
| Battery | 4S, 314Ah LiFePO4 pack with a separate JK 200A BMS. |
| Converter | Four-switch synchronous buck-boost, approximately 9–30V input window and 250kHz nominal switching frequency. |
| Charge voltage | 14.08V nominal after reset; 14.35V maximum nominal programmable setting, calculated to remain below 14.49V with tolerances. |
| Charge current | Approximately 15A resistor-set limit in the default configuration. |
| Thermal design | Metal enclosure and heatsinks, with provision for a small cooling fan. |

## Power Stage and Supervisory Control

The BQ25756 controls the four-switch bridge and charge regulation. I chose a buck-boost topology to accommodate an input above or below battery voltage without requiring the panel to maintain the headroom needed by a buck-only stage. The bridge uses AONS66614 MOSFETs and a 10µH inductor, with separate 5mΩ shunts for input and battery-current measurement.

Power passes through the panel fuse and LM5050 ideal-diode stage into the input capacitor bank, then through the bridge and output-current shunt to the battery-side fuse. The input blocking stage prevents the battery feeding back towards the panel. The external BMS remains responsible for cell-level protection and balancing.

{% include image-gallery.html images="power-stage-schematic.webp" height="550" caption="Revision 2 power-stage schematic: the four-switch bridge, inductor and capacitor banks." %}

{% include image-gallery.html images="power-stage-render.webp" height="520" caption="The same circuit on the board: U2 and U3 form the buck leg to the left of the inductor, U4 and U5 the boost leg to the right. The two current shunts sit above the inductor and beside the output capacitors." %}

The ESP32-C6 is connected to the charger over I²C for configuration and telemetry, with additional connections for the user interface. The charger IC executes the MPPT algorithm after the ESP32 enables it; MPPT is disabled at reset. Charge regulation itself does not require the ESP32 to generate PWM or execute a control loop.

A separate AP63203 supply powers the 3.3V logic. USB-C is provided for programming and 5V logic power only; it cannot charge the battery. This gives the supervisor an independent power source without introducing a second battery-charging path.

## Revising the Charge Settings and Inhibit Circuit

An early charge-voltage target was 14.4V. Reviewing the feedback divider across resistor tolerance and the charger's programmable reference range led to a revised 255kΩ/31.2kΩ divider. This sets a nominal 14.08V after reset and a nominal upper setting of 14.35V. The calculated worst-case upper value is 14.49V, below the pack's 14.60V limit. I checked the highest reachable setting across tolerance as well as the nominal voltage requested by software.

{% include image-gallery.html images="feedback-divider-schematic.webp, current-limits-schematic.webp" height="370" caption="Hardware configuration: the revised feedback divider and resistor-set current limits. These establish the reset behaviour; firmware must preserve the relevant enable settings." %}

The charger starts with its resistor-set current limits and thermistor monitoring enabled, giving it defined charging defaults with the microcontroller absent. Because those functions can be disabled through registers, retaining the current-limit pin enables and temperature monitoring is also a firmware requirement.

The inhibit jumper exposed a related dependency. Its earlier connection used REGN to assert HIZ, but entering HIZ removes REGN and therefore removes the signal intended to hold the charger off. I changed the circuit so the jumper pulls TS low, requesting temperature inhibition while REGN remains available. The inhibit function depends on TS monitoring remaining enabled. Reviewing the transition into shutdown revealed the problem with using a supply that disappears in that state.

## Connection Transients and Fusing

The large battery can charge an empty output capacitor bank with a substantial initial surge. That transient also appears across the output-current shunt, so the current-sense inputs have to be considered alongside the connector and fuse. Increasing the sense-filter resistance or adding clamps would affect measurement accuracy; the chosen provision controls the connection surge instead.

I rejected a permanent precharge bypass across the fuse because removing the fuse should isolate the circuit. For a pack that normally remains connected, the installation provision uses a temporary plug-in resistor before the battery-side fuse is fitted.

The protection scheme specifies a 30A battery-terminal fuse for the battery lead, a 20A battery-side fuse and a 15A panel-side fuse for the charger branches. Current rating and interrupt rating are separate selection criteria.

## Capacitors, Cooling and the Enclosure

I added two ceramics on VAC to share switching current with the existing capacitor bank. The bulk capacitance remained distributed across both sides of the input shunt. The additions were chosen from the calculated impedance and ripple-current sharing.

The output ceramics C17 and C19 were subsequently changed to flexible-termination parts. Their connection to a battery-fed rail made the consequences of a cracked ceramic more significant than for a part fed only by the panel. Effective capacitance under bias, ripple-current distribution and mechanical failure therefore became separate component-selection checks.

Estimated dissipation of around 10W at full input led me to specify a metal case and heatsinks in place of the original plastic enclosure. The enclosure choice also introduced the need for an antenna exit and deliberate isolation from board ground.

I also revised the fan circuit. Its capacitor originally sat across the switched fan terminals, so the low-side MOSFET charged it at switch-on. Moving the capacitor return to ground made it supply decoupling. With that change, the BSS138 was retained for the intended small blower.

## Board Layout

The charger fits on a 102 × 102mm six-layer board with 2oz copper on the outer layers. Power enters at the top left and leaves at the top right, passing through the panel fuse, ideal diode, input capacitors, bridge and battery fuse on the way. The BQ25756 sits directly below the inductor, close to the gates it drives and the shunts it measures. Buttons, logic connectors and the 3.3V supply are kept to the lower and right-hand edges.

{% include image-gallery.html images="board-top.webp" height="700" caption="Top side: solar input at the upper left, battery output at the upper right, and the charger IC below the inductor. The box at the lower left gives the ratings, fuse sizes and precharge step." %}

The ESP32-C6 module is on the underside with the USB-C port and the ESD protection for the external connectors. It uses a coaxial antenna connector, so the antenna can sit outside the metal case. The marked heatsink area covers copper connected to the switching nodes, so the silkscreen warns that the heatsink must be insulated from it.

{% include image-gallery.html images="board-bottom.webp" height="700" caption="Underside: the ESP32-C6, USB-C port and heatsink area, with block diagrams of the power path and 3.3V supply." %}

I also laid the board out for bring-up and fault-finding. Each of the 58 test points has its net name printed beside it, and a table on the underside lists which pairs to probe for gate drive and current. Links allow sections of the 3.3V supply to be isolated. The precharge step for the battery-side fuse is printed on the board alongside the fuse ratings.

## Design References

- [BQ25756 datasheet](https://www.ti.com/lit/gpn/BQ25756), including the MPPT and protection-enable registers.
- [BQ25756 evaluation board](https://www.ti.com/tool/BQ25756EVM), used as a reference for the charger circuitry.
