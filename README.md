# Active-Battery-Balancing-Proteus
Proteus-based active battery balancing simulation using IRLZ44N MOSFETs, inductors and PWM control for series-connected battery cells.
# Active Battery Balancing System Using Proteus

## Project Overview

This project focuses on the design and simulation of an Active Battery Balancing System for series-connected battery cells using Proteus Design Suite.

The aim is to investigate energy transfer between battery cells with different voltage levels and explore active balancing techniques relevant to electric and hybrid vehicles.

## Battery Configuration

The circuit consists of three battery cells with different voltage levels:

- B1: 4.2 V
- B2: 3.8 V
- B3: 3.4 V

## Components Used

- IRLZ44N Logic-Level MOSFETs
- 220 µH Inductors with Series Resistance
- 470 µF Capacitors
- Switching Diodes
- PWM Pulse Signal Sources

## Working Principle

The system is based on an inductor-based active battery balancing approach.

PWM signals are used to control the switching of the IRLZ44N MOSFETs.

When a MOSFET turns on, energy is drawn from a higher-voltage cell and stored in the magnetic field of the corresponding inductor.

When the MOSFET turns off, the stored magnetic energy is released through the diode path towards a lower-voltage cell.

The capacitors help reduce voltage fluctuations and improve voltage stability across the battery cells.

## Project Objectives

- Investigating active battery balancing methods.
- Understanding inductive energy transfer.
- Examining MOSFET switching behaviour using PWM control.
- Studying voltage differences between battery cells.
- Exploring battery management concepts for electric and hybrid vehicles.

## Software and Technologies

- Proteus Design Suite
- IRLZ44N MOSFET
- PWM Control
- Inductor-Based Energy Transfer
- Active Battery Balancing

## Project Status

The circuit schematic and PWM-based switching configuration have been created in Proteus.

The project is currently under development, with further simulation and testing in progress.

## Project Images

Circuit screenshots and simulation images will be added as the project progresses.
## Project Images

### 1. Circuit Overview

![Circuit Overview](Images/circuit-overview.png)

### 2. Proteus Simulation Workspace

![Proteus Simulation Workspace](Images/proteus-workspace.png)

### 3. Circuit Design Details

![Circuit Design Details](Images/circuit-details.png)
