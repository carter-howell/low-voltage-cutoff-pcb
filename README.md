# Low-Voltage Cutoff PCB

Status: Completed and working PCB

I designed, assembled, and tested this low-voltage cutoff board to protect a 3S lithium battery system by disconnecting the load near a target cutoff threshold. It uses an LM393 comparator, TL431 voltage reference, MOSFET load switching, and a reinforced high-current path for robotics power applications.

![3D render of the low-voltage cutoff PCB](media/WALLEBMSPCB3DView.png)

## Overview

I developed the board for battery-powered robotics work where the battery should not rely only on firmware for low-voltage protection. The circuit compares a divided battery voltage against a stable reference and switches the load off when the pack voltage falls below the design threshold.

## Design Goals

- Protect a 3S battery pack from over-discharge.
- Use analog cutoff behavior that does not depend on microcontroller code.
- Prototype the circuit before committing to a manufactured PCB.
- Keep the design understandable enough to document, revise, and integrate into future robot power systems.
- Reinforce the current path after identifying that the PCB trace width alone was below the desired current target.

## Electrical Design

I used an LM393 comparator to compare the battery-divider voltage to a TL431 reference. A 27 kOhm / 10 kOhm divider sets the trip point near 9.7 V for a 3S pack. The comparator output drives a P-channel MOSFET switching stage to disconnect the load.

I added pull-up and pull-down resistors during revision work to improve switching behavior. The assembled PCB also uses 12 AWG wire reinforcement on the high-current path because the original trace width was closer to a 6 A current path than the roughly 12 A target.

![Low-voltage cutoff schematic](media/WALLEBMSSchematic.png)

![Low-voltage cutoff PCB layout](media/WALLEBMSPCB.png)

## Prototyping

I tested the circuit on a breadboard first, then rebuilt it on perfboard before ordering the PCB. That process helped verify the threshold concept, resistor choices, comparator behavior, and load-switching approach before I assembled the manufactured board.

![Breadboard prototype](media/LVDBreadBoard.jpeg)

![Perfboard prototype front](media/LVDPerfBoardFront.jpeg)

![Perfboard prototype back](media/LVDPerfBoardBack.jpeg)

## PCB Assembly

I designed the PCB in EasyEDA and ordered it through JLCPCB. It includes terminal blocks for battery/load wiring, an IC socket for the comparator, and accessible reference points for possible future microcontroller voltage monitoring.

![Unpopulated PCB](media/LVDPCBEmpty.jpeg)

![Assembled PCB front](media/LVDPCBFront.jpeg)

![Assembled PCB back with current-path reinforcement](media/LVDPCBBack.jpeg)

## Parts

My design centers on:

- LM393 comparator
- TL431 voltage reference
- P-channel MOSFET switching stage
- 27 kOhm / 10 kOhm divider
- pull-up and pull-down resistors
- terminal blocks
- 12 AWG current-path reinforcement

![Parts list screenshot](media/LVDPartsList.png)

## Validation Status

I used the breadboard and perfboard stages to validate the comparator threshold and switching behavior before assembling the manufactured PCB. The completed board worked as intended, and the project page documents a cutoff target near 9.7 V and the later current-path reinforcement.

More complete documentation should eventually add a measured test table with supply voltage sweeps, cutoff/reconnect behavior, load current, thermal observations, and test-equipment details.

## What This Demonstrates

- Analog threshold design for battery protection
- Comparator and voltage-reference use
- MOSFET load switching
- Schematic capture and PCB layout in EasyEDA
- JLCPCB manufacturing workflow
- Breadboard, perfboard, and PCB revision path
- Practical current-path debugging and reinforcement

## Documentation Improvements

- Add a formal measured cutoff-voltage table.
- Document reconnect behavior and hysteresis, if present.
- Add board dimensions and copper/current-path notes.
- Export schematic and PCB PDFs from EasyEDA.
- Add a revision history for future board versions.

## Portfolio

Portfolio page: [Low-Voltage Cutoff PCB](https://wchowellarchive.web.app/Projects/LowVoltageCuttoff/LVD.html)
