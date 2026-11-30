<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:050505,50:0a3d2c,100:050505&height=200&section=header&text=AMAN%20KUMAR&fontSize=52&fontColor=00f5a0&animation=fadeIn&fontAlignY=42&desc=RTL%20%E2%86%92%20GDSII%20%C2%B7%20Open-source%20EDA%20%C2%B7%20Full-custom%20IC%20%C2%B7%20Linux&descSize=15&descColor=a6adc8&descAlignY=66" alt="header"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=2800&pause=1200&color=00F5A0&background=0A0A0A&center=true&vCenter=true&width=760&height=50&lines=%24+make+flow+DESIGN%3Dsiliconseed;synthesis+%E2%86%92+floorplan+%E2%86%92+place+%E2%86%92+cts+%E2%86%92+route;setup%2Fhold+met+at+both+corners;drc+0+violations+%7C+lvs+clean;gds+written.+tape-out+ready." alt="typing terminal"/>
</p>

<p align="center">
  <a href="https://yukicodepth.github.io/"><img src="https://img.shields.io/badge/SITE-yukicodepth.github.io-0a0a0a?style=flat-square&labelColor=1a1a1a&color=00f5a0"/></a>
  <a href="https://www.linkedin.com/in/aman-kumar-429086299"><img src="https://img.shields.io/badge/LINKEDIN-aman--kumar-0a0a0a?style=flat-square&labelColor=1a1a1a&color=00d4ff"/></a>
  <a href="https://huggingface.co/YukiCodepth"><img src="https://img.shields.io/badge/HUGGING_FACE-YukiCodepth-0a0a0a?style=flat-square&labelColor=1a1a1a&color=f9d423"/></a>
  <a href="mailto:iamankr886@gmail.com"><img src="https://img.shields.io/badge/MAIL-iamankr886-0a0a0a?style=flat-square&labelColor=1a1a1a&color=ff6b35"/></a>
</p>

<br/>

```text
╔══════════════════════════════════════════════════════════════════╗
║ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪  ║
║                                                                  ║
║  ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐  ║
║  │   SILICONSEED    │ │      ALU-32      │ │     STDCELL      │  ║
║  │   TRNG · ASIC    │ │   full-custom    │ │ DFF · CTR · CLA  │  ║
║  │ 0.8µm · GDSII ✔  │ │   180nm · PEX    │ │    DRC/LVS ✔     │  ║
║  └──────────────────┘ └──────────────────┘ └──────────────────┘  ║
║                                                                  ║
║  ┌────────────────────────────────────────────────────────────┐  ║
║  │ LINUX · BASH · GIT  ▪  YOSYS · OPENROAD · MAGIC · KLAYOUT  │  ║
║  └────────────────────────────────────────────────────────────┘  ║
║                                                                  ║
║ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪ ▪  ║
╚══════════════════════════════════════════════════════════════════╝
```

<!--
JETSON IMAGE (optional): edit this README on github.com, drag the JPG into the editor,
copy the https link it makes, then replace this comment with:
<p align="center"><img src="THE_LINK" width="60%"/><br/><sub>reference die: NVIDIA Jetson Thor module</sub></p>
-->

<br/>

### ▌01 &nbsp;//&nbsp; ABOUT

B.Tech ECE student at **SRM Institute of Science and Technology, Chennai** (class of 2028). I like the part of engineering where Verilog becomes silicon: taking a design through synthesis, floorplan, placement, clock tree, routing and sign-off until the GDSII is clean. I use open-source flows (Yosys, OpenLane, OpenROAD, Magic, KLayout) and full-custom design in Cadence Virtuoso, all on Linux.

<br/>

### ▌02 &nbsp;//&nbsp; CHIP PROJECTS

| Project | What it is | Flow | Result |
|---|---|---|---|
| **SiliconSeed** | Ring-oscillator TRNG with NIST-style health monitor, von Neumann corrector and UART, in a 2×2 mm padframe | Yosys → OpenLane, SCL 0.8 µm | Timing met at both corners, DRC and LVS clean, built for the eChipHub–NIELIT–SCL MPW shuttle |
| **32-bit ALU** | Full-custom, built from 1 to 32 bits: CLA, logic arrays, transmission-gate decoders | Virtuoso → Spectre → Quantus, 180 nm | DRC and LVS clean, about 18% extra carry-path delay after layout |
| **Standard cells** | Gates, MS-DFF, loadable registers, 8-bit counter, 4-bit CLA | Virtuoso, 180 nm | Schematic to clean GDSII, pre- vs post-layout delay study |

<br/>

### ▌03 &nbsp;//&nbsp; FLOW

```text
RTL ─▶ Yosys ─▶ Floorplan ─▶ Place ─▶ CTS ─▶ Route
                                              │
GDSII ◀─ DRC / LVS (KLayout) ◀─ STA (setup · hold) ◀┘
```

<br/>

### ▌04 &nbsp;//&nbsp; TOOLCHAIN

| | Layer | Tools |
|---|---|---|
| 🟩 | RTL and simulation | Verilog · Icarus Verilog · GTKWave · ModelSim · Vivado |
| 🟦 | Open-source physical design | Yosys · OpenLane · OpenROAD · Magic · KLayout · Xschem |
| 🟨 | Full-custom and sign-off | Cadence Virtuoso · Spectre · Quantus PEX · Synopsys Fusion Compiler |
| 🟧 | System and scripting | Linux internals · Bash · Make · Git · Python · C |
| 🟪 | Embedded | PIC16 (Embedded C, MPLAB X) · TinyML · BLE |

<br/>

### ▌05 &nbsp;//&nbsp; LINUX

<table>
<tr>
<td width="40%" align="center" valign="middle">
  <img src="https://img1.picmix.com/output/pic/normal/1/5/8/5/12765851_2c6d9.gif" width="260" alt="i love linux"/>
</td>
<td width="60%" valign="middle">

```text
aman@yuki ~ ❯ fastfetch
─────────────────────────
OS      Linux
Shell   bash
Editor  vim
Flow    Yosys · OpenROAD
Layout  Magic · KLayout
```

</td>
</tr>
</table>

<p align="center">
  <img src="https://skillicons.dev/icons?i=linux,ubuntu,arch,bash,vim,git,c,py&theme=dark" alt="linux stack"/>
</p>

<br/>

### ▌06 &nbsp;//&nbsp; OPEN SOURCE

- **tensorflow/tflite-micro** · PR #3579, merged. Fixed a deprecated vendor repo link in the docs.
- **canonical/ubuntu.com** · PR #16399, merged. Added OpenJDK 25 LTS to the Ubuntu 26.04 Java docs.
- **ziuus/slovio-ai** · PR #2, merged. Setup docs verified on Ubuntu ARM64 and macOS Apple Silicon.

<br/>

### ▌07 &nbsp;//&nbsp; CREDENTIALS

- Synopsys, *RTL Architect: Using RTL Restructuring* (Sep 2026)
- Cadence, *Semiconductor 101* digital badge (2025)
- Webmaster, IEEE Antennas and Propagation Society, SRMIST (Aug 2025 – present)

<br/>

<p align="center">
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=YukiCodepth&show_icons=true&hide_border=true&bg_color=0a0a0a&title_color=00f5a0&text_color=e6edf3&icon_color=00d4ff&ring_color=00f5a0" alt="GitHub stats"/>
</p>
