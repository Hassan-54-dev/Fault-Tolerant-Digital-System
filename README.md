# Fault-Tolerant-Digital-System
Complex Engineering Problem
# Fault-Tolerant Industrial Digital Control System (TMR FPGA Controller)

A professional-grade VHDL implementation of a **Triple Modular Redundant (TMR) Fault-Tolerant Digital Control System** designed for safety-critical industrial applications (such as a fertilizer plant cooling system) targeting an Artix-7 FPGA (Digilent Nexys A7).

---

## 🚀 Overview

This Complex Engineering Problem (CEP) project implements a complete, fault-tolerant digital control loop on an FPGA. It securely processes asynchronous sensor data, eliminates metastability risks, makes redundant processing decisions via finite state machines (FSMs), uses hardware majority voting for reliability, and isolates permanent faults within a strict 10 ms window.

### Key System Features
* **Asynchronous Input Handling:** Safely interfaces three independent 8-bit asynchronous ADC sensor signals into a high-speed 100 MHz synchronous domain using two-stage D flip-flop synchronizers equipped with `ASYNC_REG` attributes.
* **Redundant Processing Units (TMR):** Utilizes three identical Moore FSM-based processing units featuring a $5^\circ\text{C}$ temperature hysteresis band ($\text{ON} \ge 100^\circ\text{C}$, $\text{OFF} < 95^\circ\text{C}$) to prevent rapid control cycling.
* **Hardware Majority Voter:** Pure combinational TMR logic that masks single-unit failures (stuck-at-0 or stuck-at-1) to ensure high-reliability actuation (`COOL_OUT`).
* **Fault Isolation Timer:** A dedicated 20-bit counter-based watchdog timer that detects and forces permanently faulty processing units into a safe `SHUTDOWN` state within exactly $10\text{ ms}$ ($1,000,000$ cycles at $100\text{ MHz}$).

---

## 🛠️ System Architecture & Modules

1. **Sensor Input Module (`synchronizer_8bit.vhd`):** Captures asynchronous inputs through cascaded flip-flops, achieving an MTBF of $>10^{12}$ years by reducing metastability failure probabilities to near zero ($e^{-50}$).
2. **Processing Unit FSM (`processing_unit.vhd`):** 4-state Moore machine (`IDLE`, `MONITOR`, `ALERT`, `SHUTDOWN`) governing independent cooling decisions and responding to fault flags.
3. **Majority Voter (`majority_voter.vhd`):** Implements the Boolean sum-of-products expression: $\text{OUT} = (C_1 \cdot C_2) + (C_2 \cdot C_3) + (C_1 \cdot C_3)$.
4. **Fault Timer (`fault_timer.vhd`):** Monitors unit disagreement against the voter output, tracking up to $999,999$ cycles before asserting a shutdown flag.

---

## 📊 FPGA Resource Utilization (Artix-7 / Nexys A7)

| Module | FPGA Resource | Estimated Usage |
| :--- | :--- | :--- |
| **3x Synchronizers (8-bit)** | SLICE Registers (FF) | 48 FFs |
| **3x Processing Units** | SLICE LUT + FF | ~30 LUTs, 12 FFs |
| **Majority Voter** | Combinational LUT | 1 LUT6 |
| **3x Fault Timers (20-bit)** | SLICE Carry + FF | 60 FFs, 20 LUTs |
| **Clock Management** | MMCM Primitive | 1 MMCM |

---

## 📈 Reliability Analysis
* **TMR Reliability Improvement:** Modeled via $R_{\text{TMR}}(t) = 3R(t)^2 - 2R(t)^3$. For a base component reliability of $R = 0.95$, TMR elevates system reliability to **0.9927 (99.27%)**, maintaining full operational correctness even if one processing unit fails completely.

---

## 🧪 Simulation & Test Plan
The repository includes testbench scenarios verifying:
1. **Metastability Resolution:** Asynchronous transitions cleanly resolved by Stage 2.
2. **FSM Hysteresis & Transitions:** Verification of threshold triggers ($100^\circ\text{C}$ / $95^\circ\text{C}$) and fault-triggered shutdowns.
3. **Majority Voting:** Exhaustive truth table testing and single-fault injection (`stuck-at-1` / `stuck-at-0`).
4. **Fault Timer Accuracy:** Exact cycle counting verification to assert flags at cycle $1,000,000$.

---

## 👨‍💻 Author
* **Hassan Raza** (2024-EE-302)
* Department of Electrical Engineering, University of Engineering & Technology (UET), Lahore
* **Course:** Digital System Design (June 2025)
