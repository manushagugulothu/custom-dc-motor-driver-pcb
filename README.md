# Custom DC Motor Driver PCB

## 📌 Overview

This project involves the **design and development of a custom 2-layer brushed DC motor driver PCB** with integrated:

* H-bridge power stage
* MOSFET gate driver
* Motor current sensing
* Hardware overcurrent protection
* Quadrature encoder interface
* Logic voltage regulation
* Reverse-polarity protection
* Transient protection

The PCB is designed to provide a compact and protected motor-drive stage that can interface with an external microcontroller through **PWM and Direction signals**.

The design is intended for applications such as **robotics, motion-control systems, CNC axes, and industrial actuator systems**.

---

## 🎯 Objectives

* Design a complete motor-driver circuit from schematic to PCB.
* Implement bidirectional DC motor control using an H-bridge.
* Integrate a dedicated MOSFET gate-driver stage.
* Measure motor current using a shunt resistor and current-sense amplifier.
* Implement hardware-level overcurrent protection.
* Provide a quadrature encoder interface.
* Apply appropriate PCB grounding and routing techniques.
* Design a manufacturable 2-layer PCB.
* Generate fabrication-ready Gerber files.
* Fabricate, assemble, and electrically validate the PCB.

---

## ⚙️ Functional Architecture

```text
                    MCU
                     │
                PWM + DIR
                     │
                     ▼
              ┌─────────────┐
              │ Gate Driver │
              └──────┬──────┘
                     │
                     ▼
              ┌─────────────┐
              │  H-Bridge   │
              │  MOSFETs    │
              └──────┬──────┘
                     │
                     ▼
                   MOTOR
                     │
                     ▼
              Current Sensing
                     │
             ┌───────┴────────┐
             ▼                ▼
          MCU ADC       Overcurrent
                          Comparator
                             │
                             ▼
                     Driver Disable


       Quadrature Encoder
          │          │
          A          B
          │          │
          └────┬─────┘
               ▼
       Buffer / Level Shift
               │
               ▼
              MCU
```

---

## 🔌 System Requirements

| Parameter            | Specification                   |
| -------------------- | ------------------------------- |
| Motor Type           | Brushed DC Motor                |
| Motor Supply         | ~12 V                           |
| Target Motor Current | Up to ~3 A                      |
| Motor Control        | Bidirectional                   |
| Speed Control        | PWM                             |
| Current Sensing      | Shunt + Current-Sense Amplifier |
| Protection           | Hardware Overcurrent            |
| Encoder              | Quadrature A/B                  |
| PCB                  | 2-Layer                         |
| MCU Interface        | PWM + Direction                 |
| Logic Supply         | 3.3 V / 5 V                     |

The design requirements are based on the project's target of approximately **12 V / 3 A bidirectional motor operation** with current sensing and protection.

---

# 🔩 Circuit Design

## 1. H-Bridge Power Stage

The motor driver uses four MOSFETs arranged as an H-bridge.

The H-bridge enables:

* Forward rotation
* Reverse rotation
* PWM speed control
* Controlled motor drive

The MOSFETs are selected with adequate voltage and current margin to improve reliability and thermal performance.

---

## 2. MOSFET Gate Driver

A dedicated gate-driver IC is used between the microcontroller and the H-bridge MOSFETs.

The gate driver provides the required gate-drive current for fast and reliable MOSFET switching.

```text
MCU PWM/DIR
     │
     ▼
Gate Driver
     │
     ├──► High-side MOSFET
     ├──► High-side MOSFET
     ├──► Low-side MOSFET
     └──► Low-side MOSFET
```

---

## 3. Current Sensing

Motor current is measured using:

```text
Motor Current
     │
     ▼
Low-Value Shunt Resistor
     │
     ▼
Current-Sense Amplifier
     │
     ▼
Filtered Analog Signal
     │
     ├──► MCU ADC
     │
     └──► Overcurrent Comparator
```

The current-sense output is conditioned to remain within the host MCU's ADC input range.

---

## 4. Hardware Overcurrent Protection

A dedicated comparator continuously monitors the current-sense signal.

When the current exceeds the defined threshold:

```text
Excess Current
      ↓
Current-Sense Amplifier
      ↓
Comparator
      ↓
Gate Driver Disable
      ↓
Motor Drive Disabled
```

The protection operates independently of firmware, providing an additional hardware safety layer.

---

# 🔄 Encoder Interface

The PCB provides an interface for a quadrature encoder.

### Encoder Signals

```text
Encoder
 ├── Channel A
 ├── Channel B
 ├── VCC
 └── GND
```

The encoder signals can be buffered or level-shifted before being connected to the host microcontroller.

The encoder routing is kept away from high-current switching paths to reduce electrical noise.

---

# 🔋 Power Supply

The main motor supply provides approximately 12 V.

An onboard regulator generates the required logic supply.

```text
12 V Motor Supply
       │
       ├──────────────► H-Bridge / Motor
       │
       ▼
 Voltage Regulator
       │
       ▼
 3.3 V / 5 V Logic
       │
       ├──► Gate Driver
       ├──► Current Sense
       └──► Logic Interface
```

Local decoupling capacitors are placed close to IC power pins.

A larger bulk capacitor is placed near the main power input.

---

# 🛡️ Protection Features

The PCB includes:

* Hardware overcurrent protection
* Reverse-polarity protection
* Transient suppression
* PWM control limits
* Adequate MOSFET voltage/current margin
* Thermal copper areas
* Proper power routing

---

# 🖥️ PCB Design

## PCB Layer Configuration

The design uses a **2-layer PCB**.

### Top Layer

* Component placement
* Signal routing
* Critical power routing

### Bottom Layer

* Ground plane
* Additional power routing

A 2-layer design was selected because the project's signal speeds and current requirements do not require a more complex multilayer stack-up.

---

## 📐 Grounding Strategy

Special attention is given to separating:

* High-current motor/power ground
* Sensitive analog/current-sense ground

These are joined at a controlled star-ground point.

This helps reduce switching noise in the current-sense measurement.

---

## 🔥 Thermal Design

The PCB uses copper areas around the MOSFETs to help dissipate heat.

MOSFETs are selected with adequate current margin to reduce conduction losses and thermal stress.

---

## 📏 Power Routing

High-current motor paths use wider traces or copper pours.

Signal traces are kept away from high-current switching paths.

Encoder and current-sense traces are routed carefully to minimize noise coupling.

---

# 🧰 Software & Design Tools

| Tool               | Purpose                                |
| ------------------ | -------------------------------------- |
| **KiCad**          | Schematic and PCB design               |
| **LTspice**        | Circuit simulation                     |
| **Oscilloscope**   | PWM and switching waveform analysis    |
| **Multimeter**     | Continuity, voltage and current checks |
| **Logic Analyzer** | Encoder signal debugging               |
| **STM32CubeIDE**   | Host MCU development                   |

The project uses KiCad for schematic/PCB development and LTspice for simulation of important circuit sections.

---

# 🔄 PCB Design Workflow

```text
Requirements
     ↓
System Architecture
     ↓
Circuit Design
     ↓
Schematic Capture
     ↓
Electrical Rule Check (ERC)
     ↓
PCB Layout
     ↓
Power & Ground Routing
     ↓
Design Rule Check (DRC)
     ↓
Gerber Generation
     ↓
PCB Fabrication
     ↓
Assembly
     ↓
Electrical Testing
     ↓
Motor Testing
```

---

# 🧪 Testing & Validation

Testing is performed progressively to avoid damaging the power stage.

## Stage 1 — Visual Inspection

Check:

* Component orientation
* Solder quality
* PCB damage
* Connector polarity

## Stage 2 — Continuity Test

Check for unintended shorts between:

* Power and ground
* Logic supply and ground
* H-bridge nodes

## Stage 3 — Power-On Test

Power the PCB without connecting the motor.

Verify:

* Logic supply voltage
* Current consumption
* Gate-driver operation

## Stage 4 — PWM Testing

Use an oscilloscope to inspect:

* PWM waveform
* Gate-driver output
* Switching behavior

## Stage 5 — Motor Testing

Verify:

* Forward rotation
* Reverse rotation
* PWM speed control
* Current measurement

## Stage 6 — Protection Testing

Verify that the hardware overcurrent protection disables the motor-driver output when the current exceeds the designed threshold.

The project specification recommends progressing from continuity checks to low-current testing and finally full motor validation.

---

# 📊 Results

> **Replace TBD values with actual measured results after testing. Do not use estimated values.**

| Test                    | Result |
| ----------------------- | ------ |
| Logic Supply Voltage    | TBD    |
| PWM Operation           | TBD    |
| Forward Motor Operation | TBD    |
| Reverse Motor Operation | TBD    |
| Current-Sense Accuracy  | TBD    |
| Overcurrent Protection  | TBD    |
| Maximum Tested Current  | TBD    |
| MOSFET Temperature      | TBD    |

---

# 📦 Bill of Materials

The main components include:

* MOSFETs ×4
* Gate-driver IC
* Current-sense amplifier
* Comparator
* Voltage regulator
* Current-sense shunt
* Resistors
* Capacitors
* Protection components
* Motor connectors
* Encoder connector
* PCB

A complete BOM should be included in:

```text
bom/BOM.csv
```

---

# 📁 Repository Structure

```text
custom-dc-motor-driver-pcb/
│
├── README.md
│
├── schematic/
│   ├── motor_driver.kicad_sch
│   └── schematic.pdf
│
├── pcb/
│   ├── motor_driver.kicad_pcb
│   ├── gerbers/
│   └── drill/
│
├── simulation/
│   └── ltspice/
│
├── bom/
│   └── BOM.csv
│
├── documentation/
│   ├── block_diagram.png
│   ├── schematic.png
│   ├── pcb_layout.png
│   └── pcb_3d_view.png
│
├── hardware/
│   ├── pcb_front.jpg
│   ├── pcb_back.jpg
│   └── assembled_board.jpg
│
└── results/
    ├── pwm_waveform.png
    ├── current_sense.png
    └── protection_test.png
```

---

# 🔗 Related Project

This motor-driver PCB is designed as the actuator stage for the:

**Cascaded DC Servo Motor Position Control**

The interface between the two projects is:

```text
STM32
 │
 ├── PWM + Direction ──► Motor Driver PCB
 │
 └── Encoder ◄────────── Motor
```

The two projects can therefore be demonstrated independently and later integrated into a complete closed-loop motion-control system.

---

# 🚀 Future Improvements

Possible improvements for a future PCB revision include:

* Onboard temperature sensing
* Active thermal protection
* Standalone ADC
* Integrated microcontroller
* Improved switching-loss optimization
* Additional transient protection
* Improved current-sense filtering

---

# 💡 Skills Demonstrated

### PCB Design

* KiCad
* Schematic Capture
* PCB Layout
* ERC/DRC
* Gerber Generation
* BOM Preparation

### Power Electronics

* H-Bridge
* MOSFETs
* Gate Drivers
* PWM Motor Control
* Power Routing
* Thermal Design

### Instrumentation

* Current Sensing
* Signal Conditioning
* Encoder Interface
* Analog Measurement

### Hardware Debugging

* Oscilloscope
* Multimeter
* Logic Analyzer
* Circuit Debugging

---

# 👩‍💻 Author

**Gugulothu Manusha**

B.Tech — Electronics & Instrumentation Engineering
National Institute of Technology, Nagaland

**Interests:** Control Systems | Embedded Systems | Industrial Automation | Instrumentation | Motion Control | PCB Design
