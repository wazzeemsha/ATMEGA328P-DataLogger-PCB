MCU Data Logger PCB

Project Overview

This project presents the design of a Microcontroller Data Logger using KiCad. The system is built around the ATmega328P-AU microcontroller and is designed to record and store data with the support of two EEPROM memory devices and a Real-Time Clock (RTC).

The PCB is implemented as a 4-layer board using primarily surface-mount (SMD) components. The project includes the complete schematic, PCB layout, Gerber files for manufacturing, and 3D renders of the finished board.

---

Objectives

- Design a complete 4-layer PCB in KiCad.
- Implement a microcontroller-based data logger.
- Create a hierarchical schematic across multiple sheets.
- Generate manufacturing-ready Gerber files.
- Manage the project using Git and GitHub.

---

Hardware Specifications

- Microcontroller: ATmega328P-AU
- Memory: Two EEPROM ICs
- Real-Time Clock (RTC)
- 16 MHz Crystal Oscillator for the microcontroller
- 32.768 kHz Crystal Oscillator for the RTC
- Status LEDs with current-limiting resistors
- Decoupling capacitors
- Programming and communication headers
- Four PCB mounting holes

---

PCB Features

- 4-layer PCB design
- Surface-mount (SMD) components
- Hierarchical schematic design
- ERC and DRC verified
- Manufacturing-ready Gerber files
- 3D PCB visualization

PCB Stack-up

Layer| Description
Layer 1| Top Signal
Layer 2| Ground Plane
Layer 3| Power Plane
Layer 4| Bottom Signal

---

Repository Structure

MCU-Data-Logger-PCB/
│
├── Images/
│   ├── PCB_Schematic.png
│   ├── PCB_Layout.png
│   ├── 3D_Top.png
│   └── 3D_Bottom.png
│
├── Gerber/
│   ├── Gerber Files
│   ├── PTH.drl
│   ├── NPTH.drl
│   └── job.gbrjob
│
├── KiCad_Project/
│   ├── *.kicad_pro
│   ├── *.kicad_sch
│   ├── *.kicad_pcb
│   └── ...
│
└── README.md

---

PCB Images

Schematic

"PCB Schematic" (Images/PCB_Schematic.png)

PCB Layout

"PCB Layout" (Images/PCB_Layout.png)

3D Top View

"3D Top View" (Images/3D_Top.png)

3D Bottom View

"3D Bottom View" (Images/3D_Bottom.png)

---

Software Used

- KiCad
- Git
- GitHub

---

Manufacturing Files

The Gerber folder contains all files required for PCB fabrication, including:

- Gerber files
- PTH drill file
- NPTH drill file
- Gerber job file (".gbrjob")

These files are ready to be uploaded to PCB manufacturers such as JLCPCB, PCBWay, or OSH Park.

---

Author

Wazeem Shamil

Electronics Engineering Student