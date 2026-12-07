# Arduino Truth-Table Controller (Single & Dual-Board UART)

An embedded systems project implemented on **Arduino Uno** that maps four active-low pushbutton inputs (`M`, `L`, `R`, `S`) to four indicator LED outputs (`A`, `B`, `C`, `D`) according to a combinational truth table. The repository covers both a **Single-Arduino** implementation and a **Dual-Arduino UART** implementation communicating at `9600` baud.

## Table of Contents

1. [System Overview](#system-overview)
2. [Truth Table](#truth-table)
3. [Hardware Components](#hardware-components)
4. [Pinout & Wiring Guide](#pinout--wiring-guide)
5. [Repository Structure](#repository-structure)
6. [Setup & Simulation Instructions](#setup--simulation-instructions)
7. [Verification & Test Results](#verification--test-results)
8. [Design Notes & Simulator Considerations](#design-notes--simulator-considerations)

---

## System Overview

* **Part 1 — Single-Arduino Controller:** Reads pushbuttons `M`, `L`, `R`, and `S` directly on digital pins `6`–`9` (`INPUT_PULLUP`) and immediately drives LEDs `A`, `B`, `C`, and `D` on digital pins `13`–`10`.
* **Part 2 — Dual-Arduino UART Controller:** Splits input acquisition and output actuation across two Arduino Uno boards linked via cross-wired hardware UART (`TX`/`RX` at `9600` baud) and a shared `GND`:
  * **Board 1 (Sender):** Scans buttons `M`, `L`, `R`, and `S` and transmits single ASCII state characters (`'M'`, `'L'`, `'R'`, `'S'`, or `'0'` when idle) whenever the input state changes.
  * **Board 2 (Receiver):** Listens over `Serial` and updates LEDs `A`, `B`, `C`, and `D` to match the received state command.

---

## Truth Table

All four buttons use active-low logic (`INPUT_PULLUP`), so pressing a button pulls its input pin to `LOW`.

| Trigger / Input State | Button Pin | `A` (Pin 13) | `B` (Pin 12) | `C` (Pin 11) | `D` (Pin 10) | Active LEDs |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Idle (No Button Pressed)** | All `HIGH` | `0` (`LOW`) | `0` (`LOW`) | `0` (`LOW`) | `0` (`LOW`) | None |
| **Button `M` Pressed** | Pin `6` (`LOW`) | `1` (`HIGH`) | `1` (`HIGH`) | `1` (`HIGH`) | `1` (`HIGH`) | `A`, `B`, `C`, `D` |
| **Button `L` Pressed** | Pin `7` (`LOW`) | `0` (`LOW`) | `1` (`HIGH`) | `0` (`LOW`) | `1` (`HIGH`) | `B`, `D` |
| **Button `R` Pressed** | Pin `8` (`LOW`) | `1` (`HIGH`) | `0` (`LOW`) | `1` (`HIGH`) | `0` (`LOW`) | `A`, `C` |
| **Button `S` Pressed** | Pin `9` (`LOW`) | `0` (`LOW`) | `0` (`LOW`) | `0` (`LOW`) | `0` (`LOW`) | None |

---

## Hardware Components

| Quantity | Component | Purpose |
| :---: | :--- | :--- |
| 1 or 2 | Arduino Uno R3 | Single-board MCU or Sender + Receiver MCUs |
| 4 | Momentary Pushbuttons | State inputs `M`, `L`, `R`, and `S` |
| 4 | LEDs (Red, Green, Blue, Yellow) | State outputs `A`, `B`, `C`, and `D` |
| 4 | Resistors ($220\,\Omega$ – $330\,\Omega$) | Current-limiting series resistors for LEDs |
| — | Jumper Wires | I/O, power/ground, and cross-wired UART (`TX`/`RX`) |

---

## Pinout & Wiring Guide

### 1. Pushbutton Inputs (Single Board & Board 1 Sender)

Each pushbutton connects between its assigned digital pin and `GND`:

| Button Label | Arduino Pin | Pin Mode | Active Logic |
| :---: | :---: | :---: | :---: |
| Button `M` | Digital Pin `6` | `INPUT_PULLUP` | `LOW` when pressed |
| Button `L` | Digital Pin `7` | `INPUT_PULLUP` | `LOW` when pressed |
| Button `R` | Digital Pin `8` | `INPUT_PULLUP` | `LOW` when pressed |
| Button `S` | Digital Pin `9` | `INPUT_PULLUP` | `LOW` when pressed |

### 2. LED Outputs (Single Board & Board 2 Receiver)

Each digital output pin connects through a $220\,\Omega$–$330\,\Omega$ resistor to the LED's **anode** (bent leg), and all four LED **cathodes** (straight legs) connect to `GND`:

| Output Label | Arduino Pin | Series Resistor | Cathode Connection |
| :---: | :---: | :---: | :---: |
| LED `A` | Digital Pin `13` | $220\,\Omega$ – $330\,\Omega$ | `GND` |
| LED `B` | Digital Pin `12` | $220\,\Omega$ – $330\,\Omega$ | `GND` |
| LED `C` | Digital Pin `11` | $220\,\Omega$ – $330\,\Omega$ | `GND` |
| LED `D` | Digital Pin `10` | $220\,\Omega$ – $330\,\Omega$ | `GND` |

### 3. Inter-Board UART & Ground Link (Dual-Board Mode Only)

> **Important:** Leave digital pins `0` and `1` free for UART communication, cross-wire `TX` to `RX`, and connect `GND` between both boards.

| Board 1 (Sender) | Board 2 (Receiver) | Signal Function |
| :---: | :---: | :--- |
| `TX` (Digital Pin `1`) | `RX` (Digital Pin `0`) | Serial command stream (`9600` bps) |
| `RX` (Digital Pin `0`) | `TX` (Digital Pin `1`) | Return serial line (reserved) |
| `GND` | `GND` | Shared ground reference |

---

## Repository Structure

```text
arduino-truth-table-controller/
├── README.md                        # Project documentation, pinout, and truth table
├── single_board/
│   └── single_board.ino             # Part 1: Single-Arduino sketch (buttons + LEDs)
├── dual_board/
│   ├── sender/
│   │   └── sender.ino               # Part 2 (Board 1): Button scanner & UART TX
│   └── receiver/
│       └── receiver.ino             # Part 2 (Board 2): UART RX & LED state driver
└── media/
    ├── single-board-circuit.png     # Single-Arduino wiring capture
    └── dual-board-uart.png          # Two-Arduino Tinkercad circuit capture
```

---

## Setup & Simulation Instructions

### Running in Tinkercad Circuits

#### Part 1: Single-Arduino Simulation
1. Place one **Arduino Uno R3**, four pushbuttons (`M`, `L`, `R`, `S`), four LEDs (`A`, `B`, `C`, `D`), and four $220\,\Omega$ resistors in **Tinkercad Circuits**.
2. Wire the buttons to pins `6`–`9` (`GND` on the opposite terminal) and the LEDs to pins `13`–`10` through their resistors to `GND`.
3. Open **Code** in **Text** mode, paste `single_board/single_board.ino`, and click **Start Simulation**.

#### Part 2: Dual-Arduino UART Simulation
1. Place two **Arduino Uno R3** boards and cross-wire **Board 1 `TX` (`1`) $\rightarrow$ Board 2 `RX` (`0`)**, **Board 1 `RX` (`0`) $\rightarrow$ Board 2 `TX` (`1`)**, and **`GND` $\leftrightarrow$ `GND`**.
2. Wire pushbuttons `M`, `L`, `R`, `S` to pins `6`–`9` on **Board 1**, and LEDs `A`, `B`, `C`, `D` to pins `13`–`10` on **Board 2**.
3. Open **Code** in **Text** mode on **Board 1** and paste `dual_board/sender/sender.ino`.
4. Switch the code editor selector to **Board 2**, switch to **Text** mode, and paste `dual_board/receiver/receiver.ino`.
5. Click **Start Simulation** and test each button (`M`, `L`, `R`, `S`) on Board 1 while observing LEDs `A`, `B`, `C`, `D` on Board 2.

### Running on Physical Hardware
1. When using the dual-board setup on physical Arduino Unos, disconnect the jumpers on pins `0` (`RX`) and `1` (`TX`) before uploading sketches via USB so the USB-to-Serial converter does not contend with the inter-board UART lines.
2. Upload `sender.ino` to Board 1 and `receiver.ino` to Board 2, then reconnect `TX` $\leftrightarrow$ `RX` and `GND`.

---

## Verification & Test Results

| Test Case | Input Action | Expected (`A, B, C, D`) | Observed (`A, B, C, D`) | Status |
| :--- | :--- | :---: | :---: | :---: |
| Power-On / Idle | No button pressed | `0, 0, 0, 0` | `0, 0, 0, 0` | Pass |
| Input `M` | Hold Button `M` (Pin 6) | `1, 1, 1, 1` | `1, 1, 1, 1` | Pass |
| Input `L` | Hold Button `L` (Pin 7) | `0, 1, 0, 1` | `0, 1, 0, 1` | Pass |
| Input `R` | Hold Button `R` (Pin 8) | `1, 0, 1, 0` | `1, 0, 1, 0` | Pass |
| Input `S` | Hold Button `S` (Pin 9) | `0, 0, 0, 0` | `0, 0, 0, 0` | Pass |

---

## Design Notes & Simulator Considerations

* **Avoiding Pin `1` (`TX`) Conflicts:** Moving the button inputs from pins `1, 3, 5, 7` to pins `6, 7, 8, 9` keeps hardware UART pins `0` (`RX`) and `1` (`TX`) completely free for inter-board serial communication.
* **State-Change UART Transmission:** Board 1 tracks `lastSent` and transmits only when the active button state changes (including `'0'` on button release), preventing UART buffer flooding while maintaining responsive LED feedback.
* **Simulator Selection:** Wokwi restricts multi-MCU simulations to ESP32-family boards and ignores secondary Arduino Uno instances. **Tinkercad Circuits** (or **Proteus**) executes both Arduino Uno sketches simultaneously in real time.