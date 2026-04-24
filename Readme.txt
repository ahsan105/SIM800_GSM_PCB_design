# SIM800 GSM Communication Board (UART + RS232 Interface)

## Overview

This project is a custom-designed **GSM** communication board based on the **SIM800** module. It enables **UART**-based communication with a microcontroller and includes **RS232** level shifting, power regulation, and protection circuitry.

The design was developed from scratch using KiCad, including schematic capture, **PCB** layout, custom libraries, and 3D integration.

---

## Key Features

- **SIM800** **GSM** module integration
- **UART** communication interface (AT command based)
- **RS232** interface using level shifting (**MAX232**)
- Power supply using **LM2596** buck converter
- **SIM** card interface design
- **ESD** protection and filtering components
- Custom **PCB** layout and routing

---

## Hardware Design

### Functional Blocks

- ****GSM** Module (**SIM800**)**
  Handles wireless communication via **GSM** network.

- ****RS232** Interface**
  Converts **TTL** **UART** signals to **RS232** levels for compatibility.

- **Power Supply Circuit**
  Step-down regulator (**LM2596**) with filtering for stable operation.

- ****SIM** Card Interface**
  Integrated **SIM** holder with supporting circuitry.

- **Protection & Filtering**
  Includes ferrite beads, capacitors, and diode protection.

---

## PCB Design Highlights

- Multi-layer **PCB** layout
- Component grouping based on functional blocks
- Short routing for critical signals
- Power and ground considerations
- Integration of 3D component models (**STEP**/**IGS**)

---

## Custom Design Work

This project includes fully custom design elements:

- Custom schematic symbols
- Custom **PCB** footprints
- Integration of manufacturer 3D models
- Component-level design based on datasheets

---

## Project Structure

``` sim800-gsm-board/ │ ├── hardware/        # KiCad project files (schematic + **PCB**) ├── libraries/       # Custom symbols and footprints ├── 3d_models/       # **STEP**/**IGS** models ├── images/          # Screenshots and renders └── **README**.md ```

---

## Images

### PCB Layout

![**PCB**](images/pcb.png)

### Schematic

![Schematic](images/schematic.png)

### 3D View

![3D](images/3d.png)

---

## Notes

- This design was not fabricated due to resource limitations.
- However, it follows standard design practices and datasheet guidelines.

---

## Tools Used

- KiCad (Schematic + **PCB** Design)
- 3D Model Integration (**STEP**/**IGS**)

---

## Future Improvements

- **PCB** fabrication and testing
- Firmware development for **SIM800** control
- Signal integrity optimization for high-speed lines

---

## Author

Designed and developed independently as part of embedded systems and hardware design practice.