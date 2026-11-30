# Aman Kumar

B.Tech Electronics and Communication Engineering, SRM Institute of Science and Technology, Chennai (2024–2028)

Interests: VLSI design, RTL-to-GDSII flow, open-source EDA, Linux

[Website](https://yukicodepth.github.io/) · [LinkedIn](https://www.linkedin.com/in/aman-kumar-429086299) · [Hugging Face](https://huggingface.co/YukiCodepth) · [Email](mailto:iamankr886@gmail.com)

---

## About

I work on digital and mixed-signal IC design, taking designs from Verilog RTL through synthesis, floorplanning, placement, clock tree synthesis, routing and sign-off to a clean GDSII. I use open-source flows (Yosys, OpenLane, OpenROAD, Magic, KLayout) and full-custom design in Cadence Virtuoso, and I do most of my work on Linux.

---

## Chip Design Projects

| Project | Description | Flow and Technology | Result |
|---|---|---|---|
| SiliconSeed | Ring-oscillator TRNG with a NIST SP 800-90B-style health monitor, von Neumann corrector and UART transmitter, integrated in a 2 mm × 2 mm padframe | Verilog, Yosys, OpenLane, KLayout; SCL 0.8 µm | Setup and hold met at worst and best corners; DRC and LVS clean; prepared for the eChipHub–NIELIT–SCL MPW shuttle |
| 32-bit Full-Custom ALU | Modular ALU built from 1 to 32 bits with CLA addition, subtraction, logic arrays and transmission-gate decoders | Cadence Virtuoso, Spectre, Quantus PEX; 180 nm CMOS | DRC and LVS clean; about 18% added carry-path delay after layout |
| Standard-Cell Library | CMOS gates, master-slave D flip-flop, loadable registers, 8-bit counter and 4-bit CLA | Cadence Virtuoso; 180 nm CMOS | Schematic to clean GDSII; pre- and post-layout delay and setup/hold analysis |

---

## Design Flow

RTL (Verilog) → Synthesis (Yosys) → Floorplan → Placement → Clock Tree Synthesis → Routing → Static Timing Analysis → DRC and LVS (KLayout) → GDSII

---

## Technical Skills

| Area | Tools and Languages |
|---|---|
| RTL and simulation | Verilog, Icarus Verilog, GTKWave, ModelSim, Xilinx Vivado |
| Open-source physical design | Yosys, OpenLane, OpenROAD, Magic, KLayout, Xschem |
| Full-custom and sign-off | Cadence Virtuoso, Spectre, Quantus PEX, Synopsys Fusion Compiler |
| Systems and scripting | Linux, Bash, Make, Git, Python, C |
| Embedded | PIC16 (Embedded C, MPLAB X), TinyML, Bluetooth Low Energy |

---

## Open Source Contributions

- **tensorflow/tflite-micro**: PR #3579 (merged). Fixed a deprecated vendor repository link in the documentation.
- **canonical/ubuntu.com**: PR #16399 (merged). Added OpenJDK 25 LTS to the Ubuntu 26.04 Java toolchain documentation.
- **ziuus/slovio-ai**: PR #2 (merged). Added contributor setup documentation verified on Ubuntu ARM64 and macOS Apple Silicon.

---

## Certifications and Leadership

- Synopsys: RTL Architect, Using RTL Restructuring (Sep 2026)
- Cadence: Semiconductor 101 digital badge (2025)
- Webmaster, IEEE Antennas and Propagation Society, SRMIST (Aug 2025 – present)

---

## Contact

- Email: iamankr886@gmail.com
- LinkedIn: [aman-kumar-429086299](https://www.linkedin.com/in/aman-kumar-429086299)
- Website: [yukicodepth.github.io](https://yukicodepth.github.io/)
