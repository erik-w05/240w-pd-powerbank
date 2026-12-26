> [!WARNING]
> **Work in progress.** This is a prototype design that has not yet been validated in hardware.

A hardware and software project for a 2-14S USB-C powerbank that can charge and discharge at 48 V @ 5 A, the maximum power supported by the USB-C PD 3.2 EPR standard.

The design is based on the BQ25756 bidirectional 4-switch buck-boost charger IC and the TPS26750 USB-C PD controller. An RP2354 MCU controls the PD negotiation and charger operation.
It also drives the display, handles the user interface, and monitors voltage and current.

With the 10 A charge limit, charging at the full 240 W requires a battery voltage above roughly 24 V.
Smaller packs charge at lower power. For good efficiency, I recommend at least 10S.

![Angled 3D renders of the power bank board](graphics/240WPD-Powerbank-banner.png)

## Specifications

- **USB-C:** USB PD 3.2 EPR with PPS and AVS, bidirectional, up to 48 V @ 5 A (240 W)
- **Battery:** 2-14S lithium-ion, XT-30 connector
- **Charger:** 5.5 A input current and 10 A battery current (hardware-limited)
- **PCBs:** 100 x 80 mm 6-layer main PCB and a small, cheap 22 x 18 mm power switch PCB
- **Mounting:** 4x M3, grounded for an optional metal housing
- **Human-machine interface:** scroll wheel encoder, 2 buttons and a display
- **Status indication:** 2x passive indicators for VBUS and charging, 1x programmable RGB LED

### Protection Features

- **USB-C:** short-circuit, overvoltage and transient voltage protection for VBUS, CC and data
- **Battery:** Overvoltage protection (63.75 V max), Inrush current limiting
- Transient voltage suppression
- Short-circuit protection provided by the BQ25756 (no "real" disconnect)

## Features

### Main PCB

- 100 x 80 mm 6-layer PCB with 2 oz outer and 1 oz inner copper
- LMR38010 buck converter for the 3.3 V logic rail, capable of operating from 5 V VBUS
- TLV61046A boost converter, which steps up 3.3 V to 7 V to improve the efficiency of the switching MOSFETs
- RP2354B MCU with 2 MB integrated flash and a high GPIO count; the core is supplied by an LDO instead of the internal buck converter
- 100 V BSC070N10LS5 N-MOSFETs for the BQ25756, with a good price/performance ratio
- AP74502QTA for battery overvoltage protection and inrush current limiting

### Human-Machine Interface (HMI)

- SIQ-02FVS3 scroll wheel encoder with integrated slide switch
- 2x SMD buttons for user interface navigation
- JST-SH header for an external CH32V003 HMI daughterboard (truly optional)
- Small SMD buzzer for feedback and warnings
- SK6812MINI programmable RGB LED

### Power Switch PCB

- Plugged in via a 2.54 mm pin connector or soldered on directly
- Two 5 x 6 mm N-MOSFETs with low R<sub>DS(on)</sub>
- MOSFETs in a back-to-back configuration for true bidirectional cutoff
- AP74502HQ power switch IC

## Motivation & Credits

My old powerbank recently broke down, and I had always wanted a USB-C powerbank for all sorts of things,
like powering a mobile soldering iron. The existing boards on the market, such as the IP2366 boards from AliExpress, 
didn't satisfy me because they often have low efficiency and get hot during continuous operation. 
That's why I decided to make my own, with the goal of creating an efficient, configurable and reasonably priced board.

Additionally I got inspired by the PD240W project from Théo Heng, which converts USB-C power into a 240w Lab bench power supply. Please take a look!
https://github.com/theohg/PD240W

