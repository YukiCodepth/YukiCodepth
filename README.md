<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:050505,50:0a3d2c,100:050505&height=220&section=header&text=AMAN%20KUMAR&fontSize=54&fontColor=00f5a0&animation=fadeIn&fontAlignY=42&desc=RTL%20%E2%86%92%20GDSII%20%C2%B7%20Open-source%20EDA%20%C2%B7%20Full-custom%20IC%20%C2%B7%20Linux&descSize=15&descColor=a6adc8&descAlignY=64" alt="header"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=2800&pause=900&color=00F5A0&background=0A0A0A&center=true&vCenter=true&width=760&height=50&lines=%24+make+flow+DESIGN%3Dsiliconseed;yosys+%E2%86%92+floorplan+%E2%86%92+place+%E2%86%92+cts+%E2%86%92+route;setup%2Fhold+met+%40+4.5V%2F85C+and+5.5V%2F-20C;drc+0+violations+%7C+lvs+clean;gds+written.+tape-out+ready." alt="typing terminal"/>
</p>

<p align="center">
  <a href="https://yukicodepth.github.io/"><img src="https://img.shields.io/badge/SITE-yukicodepth.github.io-0a0a0a?style=flat-square&labelColor=1a1a1a&color=00f5a0"/></a>
  <a href="https://www.linkedin.com/in/aman-kumar-429086299"><img src="https://img.shields.io/badge/LINKEDIN-aman--kumar-0a0a0a?style=flat-square&labelColor=1a1a1a&color=00d4ff"/></a>
  <a href="https://huggingface.co/YukiCodepth"><img src="https://img.shields.io/badge/HUGGING_FACE-YukiCodepth-0a0a0a?style=flat-square&labelColor=1a1a1a&color=f9d423"/></a>
  <a href="mailto:iamankr886@gmail.com"><img src="https://img.shields.io/badge/MAIL-iamankr886-0a0a0a?style=flat-square&labelColor=1a1a1a&color=ff6b35"/></a>
  <img src="https://komarev.com/ghpvc/?username=YukiCodepth&style=flat-square&color=7b61ff&labelColor=1a1a1a&label=DIE+VIEWS"/>
</p>

<br/>

<p align="center"><b>▌ DIE PLOT · aman_kumar_ece_2028 · rev A</b></p>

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

<p align="center">
  <img src="PASTE_JETSON_LINK_HERE" width="62%" alt="NVIDIA Jetson Thor module"/>
  <br/>
  <sub>reference die: NVIDIA Jetson Thor module · the kind of silicon I want to design</sub>
</p>

<br/>

### ▌00 &nbsp;//&nbsp; ABOUT

I'm a B.Tech ECE student at **SRM Institute of Science and Technology, Chennai** (class of 2028). I like the part of engineering where Verilog becomes silicon: taking a design through synthesis, floorplan, placement, clock tree, routing and sign-off until the GDSII is clean. I work with open-source flows (Yosys, OpenLane, OpenROAD, Magic, KLayout) and with full-custom transistor-level design in Cadence Virtuoso, and I do it all on Linux.

<br/>

### ▌01 &nbsp;//&nbsp; IP BLOCKS

<table>
<tr>
<td width="33%" valign="top">

**🟩 SILICONSEED**
<br/><sub>`TRNG · ASIC · OPENLANE`</sub>

Health-monitored ring-oscillator TRNG and process monitor. Four ROs, a two-flop synchronizer, a NIST SP 800-90B-style repetition-count monitor, a von Neumann corrector and an 8N1 UART.

| | |
|---|---|
| **node** | SCL 0.8 µm |
| **flow** | Yosys → OpenLane |
| **signoff** | DRC · LVS ✔ |
| **frame** | 2×2 mm padframe |

Taken RTL to GDSII for the eChipHub–NIELIT–SCL MPW shuttle, with setup and hold met at both corners.

</td>
<td width="33%" valign="top">

**🟦 ALU-32**
<br/><sub>`FULL-CUSTOM · VIRTUOSO · SPECTRE`</sub>

Built bottom-up from 1 to 32 bits with CLA addition, subtraction, logic arrays and transmission-gate decoders at 1.8 V. Layouts use common-centroid routing and matched bit-slice pitch.

| | |
|---|---|
| **node** | 180 nm CMOS |
| **flow** | Virtuoso → Quantus |
| **signoff** | DRC · LVS ✔ |
| **finding** | ~18% post-layout carry delay |

</td>
<td width="33%" valign="top">

**🟨 STDCELL**
<br/><sub>`LIBRARY · LAYOUT · PEX`</sub>

CMOS gates, master-slave D flip-flop, loadable registers, an 8-bit counter and a 4-bit CLA. Each cell goes through schematic, layout, DRC, LVS and PEX to a clean GDSII.

| | |
|---|---|
| **node** | 180 nm CMOS |
| **cells** | gates · DFF · CTR · CLA |
| **signoff** | DRC · LVS · PEX ✔ |
| **study** | pre vs post-layout delay |

</td>
</tr>
</table>

<br/>

### ▌02 &nbsp;//&nbsp; RTL → GDSII

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0a0a0a','primaryTextColor':'#e6edf3','primaryBorderColor':'#00f5a0','lineColor':'#6c7086','fontFamily':'monospace','clusterBkg':'#0f1210','clusterBorder':'#1f2a24'}}}%%
flowchart LR
    subgraph FE[FRONT-END]
        A[Verilog RTL] --> B[Simulate<br/>Icarus · GTKWave]
        B --> C[Synthesize<br/>Yosys]
    end
    subgraph BE[BACK-END]
        D[Floorplan] --> E[Place] --> F[CTS] --> G[Route]
    end
    subgraph SO[SIGN-OFF]
        H[STA<br/>setup · hold] --> I[DRC · LVS<br/>KLayout]
    end
    C --> D
    G --> H
    I --> J[(GDSII)]
    style J fill:#0a3d2c,stroke:#00f5a0,stroke-width:2px
```

<br/>

### ▌03 &nbsp;//&nbsp; LAYER LEGEND

| | layer | tools |
|---|---|---|
| 🟩 | **RTL · simulation** | Verilog · Icarus Verilog · GTKWave · ModelSim · Xilinx Vivado |
| 🟦 | **Open-source physical design** | Yosys · OpenLane · OpenROAD · Magic · KLayout · Xschem |
| 🟨 | **Full-custom · sign-off** | Cadence Virtuoso · Spectre · Quantus PEX · Synopsys Fusion Compiler |
| 🟧 | **System · scripting** | Linux internals · Bash · Make · Git · Python · C |
| 🟪 | **Embedded** | PIC16 (Embedded C, MPLAB X) · TinyML · BLE |

<br/>

### ▌04 &nbsp;//&nbsp; LINUX

<table>
<tr>
<td width="42%" align="center" valign="middle">
  <img src="https://img1.picmix.com/output/pic/normal/1/5/8/5/12765851_2c6d9.gif" width="100%" alt="i love linux"/>
</td>
<td width="58%" valign="middle">

```text
aman@yuki ~ ❯ fastfetch
────────────────────────────
OS      Linux
Shell   bash
Editor  vim
Flow    Yosys · OpenROAD
Layout  Magic · KLayout
Vibe    sudo make me a chip
```

<img src="https://skillicons.dev/icons?i=linux,ubuntu,arch,bash,vim,git,c,py&theme=dark" alt="linux stack"/>

</td>
</tr>
</table>

<br/>

### ▌05 &nbsp;//&nbsp; UPSTREAM

| repo | PR | what changed |
|---|---|---|
| `tensorflow/tflite-micro` | #3579 ✔ merged | Fixed a deprecated vendor repo link in the docs (issue #3556) |
| `canonical/ubuntu.com` | #16399 ✔ merged | Added OpenJDK 25 LTS to the Ubuntu 26.04 Java toolchain docs |
| `ziuus/slovio-ai` | #2 ✔ merged | Contributor setup docs verified on Ubuntu ARM64 and macOS Apple Silicon |

<br/>

### ▌06 &nbsp;//&nbsp; QUALIFICATIONS

- Synopsys, *RTL Architect: Using RTL Restructuring* (Sep 2026)
- Cadence, *Semiconductor 101* digital badge (2025)
- Webmaster, IEEE Antennas and Propagation Society, SRMIST (Aug 2025 – present)

<br/>

### ▌07 &nbsp;//&nbsp; PINOUT

| pin | signal | net |
|---|---|---|
| A1 | web | [yukicodepth.github.io](https://yukicodepth.github.io/) |
| A2 | linkedin | [aman-kumar-429086299](https://www.linkedin.com/in/aman-kumar-429086299) |
| A3 | models | [huggingface.co/YukiCodepth](https://huggingface.co/YukiCodepth) |
| A4 | mail | [iamankr886@gmail.com](mailto:iamankr886@gmail.com) |

<br/>

<p align="center">
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=YukiCodepth&show_icons=true&hide_border=true&bg_color=0a0a0a&title_color=00f5a0&text_color=e6edf3&icon_color=00d4ff&ring_color=00f5a0" alt="GitHub stats"/>
  <img height="150" src="https://streak-stats.demolab.com?user=YukiCodepth&hide_border=true&background=0A0A0A&ring=00F5A0&fire=FF6B35&currStreakNum=E6EDF3&sideNums=E6EDF3&currStreakLabel=00F5A0&sideLabels=A6ADC8&dates=6C7086" alt="Streak"/>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:050505,50:0a3d2c,100:050505&height=90&section=footer" alt="footer"/>
