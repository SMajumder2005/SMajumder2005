# Souhardya Majumder | Digital VLSI, Analog VLSI, RTL Design & Hardware Engineering

**B.Tech, Electronics & Communication Engineering | NIT Durgapur (2022–2026) | CGPA 8.41/10**

Hi, I'm Souhardya. I'm an ECE graduate from NIT Durgapur with strong foundations in digital logic, computer architecture, RTL design, and analog VLSI. My interests and work span Verilog/SystemVerilog RTL design, FSM design, functional verification, FPGA prototyping, the RTL-to-GDSII flow, and analog circuit/layout concepts—built through internships at **C-DOT**, **Maven Silicon**, **SURE ProEd**, training at **NIELIT**, and self-paced projects.

I'm looking for entry-level opportunities in **Digital VLSI, Analog VLSI, RTL Design, Design Verification and FPGA / semiconductor hardware engineering**.

📧 souhardya2005aps@gmail.com · 📞 +91 91631 50238 · 💼 [LinkedIn](https://www.linkedin.com/in/souhardya-majumder-431231251/) · 📍 New Delhi, India

---

## 🎯 Technical Focus

- **Digital RTL Design:** combinational and sequential logic, FSMs, FIFOs, arbitration, datapaths and control logic, low-power VLSI concepts
- **Design Verification:** RTL simulation, Verilog testbenches, directed stimulus, assertion-based verification (SVA concepts), functional verification, regression debug, waveform analysis
- **FPGA Development:** FPGA-based digital systems, timestamp acquisition, host interfacing (AXI DMA), Xilinx ZCU102 prototyping
- **Computer Architecture:** processor datapaths, instruction fetch/decode, execute/write-back, ALU, register files, SoC/IP microarchitecture
- **SoC Interconnects & Protocols:** AMBA APB/AHB, AXI4-Stream, AXI DMA, UART, SPI, I2C, CAN, Ethernet basics
- **Digital & Analog VLSI:** CMOS fundamentals, RTL-to-GDSII flow, synthesis, STA, floorplanning, CTS, routing, DRC/LVS/antenna/density checks
- **Analog Design & Layout:** CMOS devices, current mirrors, OPAMPs, comparators, LDOs, bandgap references, analog layout matching (common-centroid), symmetry, guard rings, shielding, floorplanning, placement & routing
- **Device & Process Fundamentals:** MOS device modeling, TCAD process simulation, IC fabrication basics, layout-dependent effects, reliability effects (EM, IR drop, latchup, ESD, antenna)

## 🛠️ Skills

| Area | Skills & Tools |
|---|---|
| HDL | Verilog HDL, SystemVerilog |
| Programming & Scripting | Python, Bash/Shell, C, C++, Embedded C, TCL, MATLAB, Simulink |
| Digital Design & RTL | Digital logic, computer architecture, FSMs, FIFO/arbitration, RTL design, combinational & sequential circuit design, synthesis concepts, Static Timing Analysis (STA) concepts, CDC (Clock Domain Crossing), linting, DFT concepts |
| Protocols & Interfaces | AMBA APB/AHB, AXI4-Stream, AXI DMA, UART, SPI, I2C, CAN, Ethernet basics |
| Verification | SystemVerilog, Verilog testbenches, directed stimulus, assertion-based verification (SVA concepts), functional verification, test case development, regression debug, waveform viewers |
| FPGA & Embedded | Xilinx Vivado, Xilinx Vitis, Xilinx ZCU102, FPGA basics, Embedded C, microcontrollers, hardware debugging and validation |
| VLSI Flow & EDA Tools | Yosys, Qflow, OpenROAD, OpenSTA, Icarus Verilog, Magic, Cadence Virtuoso, Calibre/Assura/PVS concepts, Linux/UNIX, Git/GitHub |
| Physical Design Flow | RTL-to-GDSII flow, floorplanning, clock tree synthesis (CTS), global & detailed routing, LEF file basics, signal integrity concepts (crosstalk, antenna effect), open-source EDA flow (Qflow) |
| Physical Verification | DRC, LVS, antenna checks, density checks (concept-level exposure via Cadence/Calibre flows) |
| Analog Fundamentals | CMOS devices, current mirrors, OPAMPs, comparators, LDOs, bandgap references |
| Analog Layout | Matching (common-centroid), symmetry, guard rings, shielding, floorplanning, placement, routing |
| Device & Fabrication | MOS device modeling, TCAD process simulation, IC fabrication basics, layout-dependent effects, reliability effects (EM, IR drop, latchup, ESD, antenna) |
| Other Tools | Linux, MATLAB, Simulink |

*Currently deepening SystemVerilog, verification methodology (UVM), analog VLSI, and the digital implementation flow.*

---

## 🚀 Projects

| # | Project | Context | Report | Repository |
|---|---|---|---|---|
| 1 | FPGA-based Time-to-Digital Converter for Single-Photon OTDR | C-DOT (Govt. of India) Internship · May–Jul 2025 | [PDF](https://tinyurl.com/53fhrkma) | [OTDR-TDC-RTL](https://github.com/SMajumder2005/OTDR-TDC-RTL) |
| 2 | APB–AHB Bridge using Verilog | Maven Silicon Internship · May–Jun 2024 | [PDF](https://tinyurl.com/4rjvfd3u) | _To be added_ |
| 3 | Drone Routing Optimization for IoT Networks | B.Tech Final Year Project · Aug 2025–Apr 2026 | [PDF](https://tinyurl.com/2zn3wuva) | _To be added_ |
| 4 | RISC-V Processor in Verilog | Online self-paced course | [PDF](https://tinyurl.com/mr7kvnta) | [RISC-V-Verilog](https://github.com/SMajumder2005/RISC-V-Verilog) |
| 5 | AI-inspired Traffic Signal Controller (Verilog HDL & FSM) | ElevanceSkills online project | _To be added_ | [Traffic Signal Controller](https://github.com/SMajumder2005/Smart-Traffic-Controller) |

### 1. FPGA-Based Time-to-Digital Converter for Single-Photon OTDR
**C-DOT (Govt. of India) Internship, Delhi | May–July 2025** · FPGA Design · RTL Development · Digital Measurement

Designed and implemented a Time-to-Digital Converter (TDC) on FPGA for photon-level detection of optical backscattered signals in an OTDR-like system.

- Developed signal-processing logic to compute distances from timestamp data
- Interfaced the FPGA with a host PC using AXI DMA for real-time timestamp acquisition and analysis
- Worked on detection accuracy and resolution of photon events for fibre characterisation
- Performed functional verification of FPGA modules through simulation and hardware testing
- Gained experience in RTL verification, timing-analysis concepts and hardware debugging

🔗 [Project report (PDF)](https://tinyurl.com/53fhrkma) · [Repository: OTDR-TDC-RTL](https://github.com/SMajumder2005/OTDR-TDC-RTL) · [Internship certificate](https://tinyurl.com/2e7fvfdt)

---

### 2. APB–AHB Bridge Using Verilog
**Maven Silicon Internship | May–June 2024** · RTL Design · AMBA Protocols · Functional Verification

Designed and implemented an AMBA-compliant APB–AHB bridge enabling communication between the high-performance AHB bus and the low-power APB peripheral bus.

- Developed control logic for address decoding, handshaking and data transfer between the two protocols
- Verified correct data transfer using Verilog testbenches
- Gained hands-on exposure to the VLSI design and verification flow: RTL design, simulation and debugging

🔗 [Project report (PDF)](https://tinyurl.com/4rjvfd3u) · [Internship certificate](https://tinyurl.com/d7au9n2n) · Repository: _to be added once the source is ready to share._

---

### 3. Drone Routing Optimization for IoT Networks
**B.Tech Final Year Project | August 2025 – April 2026** · Optimization · Algorithms · Energy-Aware Routing

An optimization framework for UAV routing using the Travelling Salesman Problem (TSP) and Greedy algorithms.

- Modelled energy consumption using a velocity-dependent power model and an energy-aware cost matrix
- Used λ-based multi-objective optimization to balance energy efficiency and IoT node coverage
- Evaluated algorithmic performance and explored hardware-friendly implementation possibilities

🔗 [Project report (PDF)](https://tinyurl.com/2zn3wuva)

---

### 4. RISC-V Processor in Verilog
**Online self-paced course project** · Digital Design · Processor Architecture · RTL Simulation

A modular RISC-V processor core in Verilog covering fetch, decode, execute and write-back, with ALU, control unit, register file, datapath and a simulation testbench. Supports R-type, I-type, load/store, branch (BEQ, BNE, BGE), LUI and JAL instructions.

🔗 [Repository: RISC-V-Verilog](https://github.com/SMajumder2005/RISC-V-Verilog) · [Project report (PDF)](https://tinyurl.com/mr7kvnta)

---

### 5. AI-inspired Traffic Signal Controller using Verilog HDL and FSM
**ElevanceSkills online project** · Digital Design · Finite State Machines · RTL Simulation

Designed an AI-inspired traffic signal controller in Verilog HDL using Finite State Machines, with state-transition and signal-timing logic verified through RTL simulation using Verilog testbenches.

🔗 [Repository: Traffic Signal Controller](https://github.com/SMajumder2005/Smart-Traffic-Controller) · [Project completion certificate (PDF)](https://www.elevanceskills.com/certificates/6ade4bd06853d8886ca19186)

---

## 🧪 Integrated VLSI Designing Internship — SURE ProEd (A Unit of SURE Trust)

**7 Nov '26 – Till (Ongoing) | Selected through a competitive written test and technical interview for a 6-month intensive internship covering the end-to-end RTL-to-GDSII and analog VLSI design flow.**

- **Front-End Design & Verification:** Verilog RTL design, Clock Domain Crossing (CDC), linting, TCL scripting, and verification using SystemVerilog & UVM.
- **Synthesis, DFT & Physical Design:** Logical/physical synthesis, constraints, LEC, Static Timing Analysis (STA), Place & Route (PAR), and Physical Verification (PV).
- **Analog & Device Modeling:** Analog layout (MOSFETs, R/C, interdigitization, common-centroid matching), reliability effects (EM, IR drop, latchup, ESD, antenna), and MOS device modeling/TCAD process simulation.
- **Capstone Project:** Completing a 4-week specialized industry elective project (RTL / Verification / Synthesis & DFT / PD / AMS).

---

## 🎓 Education & Entrance Examinations

**National Institute of Technology Durgapur** — B.Tech, Electronics & Communication Engineering (2022–2026)

- CGPA: **8.41 / 10**
- Class XII (CBSE, 2022): 94.8% · Class X (CBSE, 2020): 95.6%
- GATE 2026 (ECE): **Score 625 · Percentile 98.35 · AIR 1577** — [Scorecard](https://tinyurl.com/ymby8cd7)
- PGEE 2026: **Rank 13**
- JEE Main 2022: **Percentile 98.38 · Rank 14,792** — [Scorecard](https://tinyurl.com/ttasew7p)
- JEE Advanced 2022: **Rank 20,524**
- WBJEE 2022: **Rank 1,494**

**Relevant coursework:** Digital Electronics, Digital System Design, Computer Architecture, Microprocessors & Microcontrollers, VLSI Design Fundamentals, Analog IC Design, CMOS Fundamentals, Signal & Systems, Operating Systems, Data Structures

*Academic marksheets and degree certificate are available on request.*

---

## 🏢 Internships, Training & Certificates

| Programme | Provider | When | Certificate |
|---|---|---|---|
| Integrated VLSI Designing Internship (RTL-to-GDSII & Analog VLSI) | SURE ProEd (A Unit of SURE Trust) | **7 Nov '26 – Till (Ongoing)** · selected via written test & technical interview | _To be added_ |
| Internship on VLSI Design Flow (RTL to GDS-II) | NIELIT Noida | Apr–May 2026 | [View](https://tinyurl.com/y9cees3p) |
| Internship (Time-to-Digital Converter for Single-Photon OTDR) | C-DOT (Govt. of India), Delhi | Jun–Jul 2025 | [View](https://tinyurl.com/2e7fvfdt) |
| Internship (APB–AHB Bridge) | Maven Silicon | May–Jun 2024 | [View](https://tinyurl.com/d7au9n2n) |
| MATLAB & Simulink | NIELIT Calicut | Jan 2024 | [View](https://tinyurl.com/4ssvxncp) |
| VLSI for Beginners | NIELIT Calicut | Dec 2023 | [View](https://tinyurl.com/56d6yfck) |
| CMOS Digital VLSI for Beginners | Udemy | Oct 2023 | [View](https://tinyurl.com/bdfsy3v3) |
| AI & ML Training Program | IIT Guwahati & TIDF | Jun 2023 | [View](https://tinyurl.com/3vsd2nx4) |
| Web Development Workshop | Team Aavishkar, NIT Durgapur | Mar 2023 | [View](https://tinyurl.com/48msrkjs) |

---

## 🔬 What I'm Working Towards

- SystemVerilog-based design verification, constrained-random testing and functional coverage
- Universal Verification Methodology (UVM)
- Synthesis, timing constraints and static timing analysis
- Analog layout, device modeling, and mixed-signal design concepts
- Well-documented projects with reproducible simulation steps and results

These are learning goals, not a claim of equal proficiency in every area.

---

## 🤝 Connect

- **GitHub:** [SMajumder2005](https://github.com/SMajumder2005)
- **LinkedIn:** [Souhardya Majumder](https://www.linkedin.com/in/souhardya-majumder-431231251/)
- **Email:** souhardya2005aps@gmail.com
- **Phone:** +91 91631 50238

I welcome opportunities to learn and contribute to digital hardware design, analog/mixed-signal design, verification and semiconductor engineering.
