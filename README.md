# 🔧 ESP8266 (ESP-12F) Development Board

A custom **ESP8266 (ESP-12F) Development Board** designed from scratch using **KiCad**, integrating USB Type-C, USB-to-UART programming, 3.3 V power regulation, automatic reset and boot control, ESD protection, and GPIO breakout.

This project demonstrates the complete PCB development workflow from **schematic design to PCB layout, validation, Gerber generation, and manufacturing preparation**.

---

# 📌 Project Overview

Development boards are commonly used for rapid prototyping, but designing one from scratch provides practical experience in hardware architecture, power management, communication interfaces, PCB layout, and manufacturing.

This project was designed around the **ESP8266 ESP-12F Wi-Fi module** and integrates the essential circuits required to create a standalone development platform.

The board provides:

* USB Type-C connectivity
* USB-to-UART programming
* 3.3 V regulated power
* Automatic reset and boot functionality
* USB ESD protection
* GPIO breakout
* Reset and Boot buttons
* 5 V and 3.3 V power access

The complete design was developed in **KiCad** and prepared for PCB manufacturing.

---

# 🚀 Features

* ESP8266 **ESP-12F** Wi-Fi module
* USB Type-C connector
* CH340C USB-to-UART interface
* AP2112K-3.3 voltage regulator
* Automatic Reset / EN circuit
* Automatic Boot / GPIO0 circuit
* USB ESD protection
* Reset push button
* Boot push button
* GPIO breakout headers
* ADC access
* UART access
* 5 V and 3.3 V power headers
* Dedicated ESP8266 antenna keep-out area
* 2-layer PCB
* Manufacturing-ready Gerber files

---

# 🎯 Project Objectives

The main objectives of this project were:

* Design an ESP8266 development board from scratch
* Understand the ESP8266 hardware requirements
* Implement USB-to-UART communication
* Design a 3.3 V power supply
* Implement automatic programming functionality
* Add USB ESD protection
* Design a practical GPIO breakout
* Learn professional PCB placement and routing
* Perform ERC and DRC validation
* Prepare the design for PCB manufacturing

---

# 🏗 System Architecture

```text
                         USB Type-C
                             │
                    ┌────────┴────────┐
                    │                 │
                  USB D+            USB D-
                    │                 │
                    └────────┬────────┘
                             │
                     ESD Protection
                             │
                             ▼
                       CH340C USB-UART
                        │           │
                       TX           RX
                        │           │
                        └─────┬─────┘
                              │
                              ▼
                        ESP8266 ESP-12F
                         │     │     │
              ┌──────────┘     │     └──────────┐
              │                │                │
             GPIO             ADC          Wi-Fi Antenna
              │
              ▼
        GPIO Breakout
          Headers

USB 5V
   │
   ▼
AP2112K-3.3
   │
   ▼
 3.3V Rail
   │
   ├── ESP8266
   ├── CH340C
   └── Peripheral Circuits
```

---

# 🔌 Hardware Architecture

## 1️⃣ ESP8266 ESP-12F

The ESP-12F module is the main controller and wireless interface of the board.

The available GPIOs are routed to external headers for development and experimentation.

The board also provides access to:

* GPIO
* ADC
* UART
* SPI-related signals
* 3.3 V
* 5 V
* GND

A dedicated antenna keep-out region is maintained around the ESP-12F antenna area.

---

# 🔌 USB Type-C Interface

A USB Type-C connector is used as the primary USB and power interface.

### Functions

* 5 V power input
* USB data communication
* ESP8266 programming
* Serial debugging

USB CC resistors are included to configure the board as a USB device.

USB D+ and D− are routed between the Type-C connector and the USB-to-UART interface.

---

# 💻 USB-to-UART Interface

The **CH340C** is used as the USB-to-UART bridge.

It provides communication between the host computer and ESP8266.

### Main Functions

* Firmware programming
* Serial monitor communication
* UART debugging
* Automatic programming control

```text
PC
 │
 │ USB
 ▼
USB Type-C
 │
 ▼
CH340C
 │
 ├── TX
 └── RX
      │
      ▼
 ESP8266 ESP-12F
```

---

# ⚡ Power Supply

The board accepts **5 V from USB Type-C** and generates a regulated **3.3 V rail** using the AP2112K-3.3 LDO.

```text
USB VBUS (5V)
      │
      ▼
  Protection
      │
      ▼
AP2112K-3.3
      │
      ▼
    3.3V
      │
      ▼
 ESP8266
```

The 3.3 V rail supplies the ESP8266 and other required circuitry.

Decoupling capacitors are placed around the power circuits to provide local energy storage and reduce supply noise.

---

# 🔄 Automatic Reset & Boot Circuit

The board includes an automatic programming circuit using the control signals from the CH340C.

The circuit controls:

* **EN / RESET**
* **GPIO0 / BOOT**

This allows the ESP8266 to automatically enter programming mode during firmware upload.

Manual buttons are also provided for:

* **RST**
* **BOOT**

This gives the user both automatic and manual control.

---

# 🛡 USB ESD Protection

ESD protection is included on the USB data interface.

The **USBLC6-2SC6** device protects the USB D+ and D− lines against electrostatic discharge events.

```text
USB Type-C
    │
    ▼
USB ESD Protection
    │
    ▼
  CH340C
```

---

# 📡 RF / Antenna Considerations

The ESP-12F contains an integrated PCB antenna.

A dedicated **antenna keep-out zone** is provided at the edge of the PCB.

The antenna region is kept clear of:

* Copper
* Copper pours
* Routing
* Vias
* Other conductive structures

This helps reduce unwanted interaction between the PCB and the antenna.

---

# 🔘 User Controls

The board provides two physical buttons:

### RESET

Resets the ESP8266 through the EN/RESET input.

### BOOT

Controls GPIO0 to place the ESP8266 into programming mode when required.

---

# 🔗 GPIO Breakout

The available ESP8266 signals are exposed through external headers.

The breakout provides convenient access for connecting external sensors, displays, actuators, and other peripherals.

Available interfaces include:

* GPIO
* ADC
* UART
* SPI
* Power
* Ground

---

# 🖥 PCB Design

The PCB was designed as a **2-layer board** with dedicated attention to component placement, routing, power distribution, and RF layout.

## PCB Specifications

| Parameter       | Specification   |
| --------------- | --------------- |
| Controller      | ESP8266 ESP-12F |
| PCB Layers      | 2               |
| PCB Thickness   | 1.6 mm          |
| Material        | FR4             |
| Copper Weight   | 1 oz            |
| Solder Mask     | Green           |
| Silkscreen      | White           |
| Surface Finish  | Lead-Free HASL  |
| Design Software | KiCad           |

---

# 🛠 PCB Design Workflow

The project followed a complete PCB development workflow:

```text
Requirements
     │
     ▼
Component Selection
     │
     ▼
Schematic Design
     │
     ▼
Footprint Assignment
     │
     ▼
PCB Placement
     │
     ▼
Routing
     │
     ▼
Ground / Power Design
     │
     ▼
ERC Validation
     │
     ▼
DRC Validation
     │
     ▼
Gerber Generation
     │
     ▼
Gerber Review
     │
     ▼
Manufacturing
```

---

# 🔍 Design Validation

KiCad electrical and physical design-rule checks were used during development.

### Validation Activities

* Schematic ERC
* PCB DRC
* Connectivity verification
* Clearance verification
* Component placement verification
* Track routing verification
* Board outline verification
* Antenna keep-out verification
* Gerber inspection
* Manufacturing preparation

---

# 📦 Main Components

| Reference | Component      | Function             |
| --------- | -------------- | -------------------- |
| U1        | CH340C         | USB-to-UART          |
| U2        | ESP-12F        | ESP8266 Wi-Fi module |
| U3        | AP2112K-3.3    | 3.3 V LDO            |
| U4        | USBLC6-2SC6    | USB ESD protection   |
| D1        | SS14           | Power protection     |
| Q1        | NPN transistor | Auto reset control   |
| Q2        | NPN transistor | Auto boot control    |
| J1        | USB Type-C     | USB / Power          |
| J2        | 1×8 Header     | GPIO / Power         |
| J3        | 1×8 Header     | GPIO / Power         |
| SW1       | Push Button    | Reset                |
| SW2       | Push Button    | Boot                 |

---

# 📂 Project Structure

```text
ESP8266-Development-Board/
│
├── README.md
│
├── Hardware/
│   │
│   ├── Schematic/
│   │   └── ESP8266_Development_Board.kicad_sch
│   │
│   ├── PCB/
│   │   └── ESP8266_Development_Board.kicad_pcb
│   │
│   ├── Gerbers/
│   │   └── ...
│   │
│   └── BOM/
│       └── BOM.csv
│
├── Documentation/
│   ├── Schematic.pdf
│   ├── PCB_Layout.pdf
│   └── Manufacturing.md
│
├── Images/
│   ├── Schematic.png
│   ├── PCB_Layout.png
│   ├── PCB_Top.png
│   ├── PCB_Bottom.png
│   └── 3D_View.png
│
└── LICENSE
```

---

# 🧰 Tools & Technologies

## Hardware Design

* ESP8266 ESP-12F
* CH340C
* AP2112K-3.3
* USBLC6-2SC6
* USB Type-C

## PCB Design

* KiCad
* Schematic Capture
* PCB Layout
* PCB Routing
* ERC
* DRC
* Gerber Generation

## Manufacturing

* Gerber Files
* BOM
* PCB Manufacturing
* PCB Assembly Preparation

---

# 📚 Key Learnings

Through this project, I gained hands-on experience in:

* Designing a complete embedded development board
* ESP8266 hardware integration
* USB Type-C interface design
* USB-to-UART communication
* 3.3 V power supply design
* LDO selection and decoupling
* ESD protection
* Automatic reset and boot circuits
* Transistor-based control circuits
* GPIO breakout design
* PCB component placement
* Power and signal routing
* Grounding techniques
* RF antenna keep-out considerations
* ERC and DRC validation
* Gerber generation
* PCB manufacturing preparation

---

# 🔮 Future Improvements

Potential improvements for future revisions:

* Add dedicated mounting holes
* Add additional test points
* Improve board labeling
* Further optimize PCB routing
* Add additional peripheral interfaces
* Improve power monitoring
* Add status indicators
* Develop a more compact board revision
* Validate the manufactured prototype and incorporate improvements into Revision 2

---

# 📈 Project Status

**Status: PCB Prototype / Manufacturing**

The schematic, PCB layout, design-rule validation, Gerber generation, and manufacturing preparation have been completed.

The next stage is **prototype manufacturing, hardware bring-up, and functional validation**.

---

# 👨‍💻 Author

**Pavan Kalyan Karedla**

📧 Email: karedlapavankalyan@gmail.com  
💼 LinkedIn: https://www.linkedin.com/in/pavankalyan226/  
💻 GitHub: https://github.com/pavankalyan226

**Focus Areas:**

* PCB Design
* Embedded Hardware
* Electronics
* ESP8266 / ESP32
* Hardware Prototyping
* KiCad

---

# ⭐ Project Highlights

This project demonstrates the complete hardware development cycle:

> **Concept → Schematic → PCB Layout → Routing → Validation → Gerbers → Manufacturing → Prototype Testing**

It was developed as a hands-on project to strengthen practical skills in **embedded hardware and professional PCB design**.

---

**Built with KiCad, ESP8266, USB Type-C, CH340C, AP2112K, and practical PCB design principles.** 🚀🔧
