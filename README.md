<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1e1e2e,100:cba6f7&height=210&section=header&text=Aman%20Kumar&fontSize=50&fontColor=cdd6f4&animation=fadeIn&fontAlignY=38&desc=RTL%20to%20GDSII%20%C2%B7%20Open-source%20EDA%20%C2%B7%20Full-custom%20IC%20%C2%B7%20Linux&descSize=16&descColor=a6adc8&descAlignY=60" alt="header"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2800&pause=900&color=A6E3A1&background=1E1E2E&center=true&vCenter=true&width=720&height=50&lines=%24+make+flow+DESIGN%3Dsiliconseed;synthesis+%E2%86%92+floorplan+%E2%86%92+place+%E2%86%92+cts+%E2%86%92+route;setup%2Fhold+met+at+both+corners;DRC+clean+%7C+LVS+clean;gds+written.+tape-out+ready." alt="typing terminal"/>
</p>

<p align="center">
  <a href="https://yukicodepth.github.io/"><img src="https://img.shields.io/badge/site-yukicodepth.github.io-1e1e2e?style=flat-square&labelColor=313244&color=cba6f7"/></a>
  <a href="https://www.linkedin.com/in/aman-kumar-429086299"><img src="https://img.shields.io/badge/linkedin-aman--kumar-1e1e2e?style=flat-square&labelColor=313244&color=89b4fa"/></a>
  <a href="https://huggingface.co/YukiCodepth"><img src="https://img.shields.io/badge/hugging_face-YukiCodepth-1e1e2e?style=flat-square&labelColor=313244&color=f9e2af"/></a>
  <a href="mailto:iamankr886@gmail.com"><img src="https://img.shields.io/badge/mail-iamankr886-1e1e2e?style=flat-square&labelColor=313244&color=a6e3a1"/></a>
  <img src="https://komarev.com/ghpvc/?username=YukiCodepth&style=flat-square&color=cba6f7&labelColor=313244&label=views"/>
</p>

<br/>

```text
~ ❯ cat about.txt
```

I'm a B.Tech ECE student at **SRM Institute of Science and Technology, Chennai** (class of 2028). I like the part of engineering where Verilog becomes silicon: taking a design through synthesis, floorplan, placement, clock tree, routing and sign-off until the GDSII is clean. I work with open-source flows (Yosys, OpenLane, OpenROAD, Magic, KLayout) and with full-custom transistor-level design in Cadence Virtuoso, and I do it all on Linux.

<p align="center">
  <img src="assets/jetson-thor.jpg" width="62%" alt="NVIDIA Jetson Thor module"/>
  <br/>
  <sub>edge AI silicon I want to design for: NVIDIA Jetson Thor module</sub>
</p>

<br/>

```text
~ ❯ ls chips/
```

<table>
<tr>
<td width="33%" valign="top">

**SiliconSeed**
<br/><sub>`TRNG · ASIC · OpenLane`</sub>

Health-monitored ring-oscillator TRNG and process monitor. Four ROs, a two-flop synchronizer, a NIST SP 800-90B-style repetition-count monitor, a von Neumann corrector and an 8N1 UART. Taken RTL to GDSII on SCL 0.8 µm, closed timing at both corners, and passed KLayout DRC and LVS inside a 2 mm × 2 mm padframe for the eChipHub–NIELIT–SCL MPW shuttle.

</td>
<td width="33%" valign="top">

**32-bit Full-Custom ALU**
<br/><sub>`Virtuoso · Spectre · 180 nm`</sub>

Built bottom-up from 1 to 32 bits with CLA addition, subtraction, logic arrays and transmission-gate decoders at 1.8 V. DRC/LVS-clean layouts using common-centroid routing and matched bit-slice pitch. Quantus PEX showed about 18% extra delay on the critical carry path after layout.

</td>
<td width="33%" valign="top">

**Standard-Cell Library**
<br/><sub>`Virtuoso · DRC/LVS/PEX · 180 nm`</sub>

CMOS gates, master-slave D flip-flop, loadable registers, an 8-bit counter and a 4-bit CLA. Each cell goes through schematic, layout, DRC, LVS and PEX to a clean GDSII, with pre- and post-layout transients comparing RC effects on delay and setup/hold.

</td>
</tr>
</table>

<br/>

```text
~ ❯ flow --show
```

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1e1e2e','primaryTextColor':'#cdd6f4','primaryBorderColor':'#cba6f7','lineColor':'#6c7086','fontFamily':'monospace'}}}%%
flowchart LR
    A[Verilog RTL] --> B[Yosys synthesis]
    B --> C[Floorplan]
    C --> D[Placement]
    D --> E[CTS]
    E --> F[Routing]
    F --> G[STA]
    G --> H[DRC / LVS]
    H --> I[(GDSII)]
```

<br/>

```text
~ ❯ toolchain --list
```

| | |
|---|---|
| **RTL and simulation** | Verilog · Icarus Verilog · GTKWave · ModelSim · Xilinx Vivado |
| **Open-source physical design** | Yosys · OpenLane · OpenROAD · Magic · KLayout · Xschem |
| **Full-custom and sign-off** | Cadence Virtuoso · Spectre · Quantus PEX · Synopsys Fusion Compiler |
| **Linux and scripting** | Linux internals · Bash · Make · Git · Python · C |
| **Embedded** | PIC16 (Embedded C, MPLAB X) · TinyML · BLE |

<br/>

```text
~ ❯ fastfetch --linux
```

<table>
<tr>
<td width="45%" align="center" valign="middle">
  <img src="assets/linux.gif" width="100%" alt="i love linux"/>
</td>
<td width="55%" valign="middle">

```text
aman@yuki
---------------------
OS      : Linux
Shell   : bash
Editor  : vim
Flow    : Yosys · OpenROAD
Layout  : Magic · KLayout
Vibe    : rm -rf /  (not really)
```

<img src="https://skillicons.dev/icons?i=linux,ubuntu,arch,bash,vim,git,c,py&theme=dark" alt="linux stack"/>

</td>
</tr>
</table>

<br/>

```text
~ ❯ ls contributions/
```

- **tensorflow/tflite-micro** · PR #3579, merged. Fixed a deprecated vendor repo link in the docs (issue #3556).
- **canonical/ubuntu.com** · PR #16399, merged. Added OpenJDK 25 LTS to the Ubuntu 26.04 Java toolchain docs.
- **ziuus/slovio-ai** · PR #2, merged. Platform-specific contributor setup docs, verified on Ubuntu ARM64 and macOS Apple Silicon.

<br/>

```text
~ ❯ cat learning.log
```

- Synopsys, *RTL Architect: Using RTL Restructuring* (Sep 2026)
- Cadence, *Semiconductor 101* digital badge (2025)
- Webmaster, IEEE Antennas and Propagation Society, SRMIST (Aug 2025 – present)

<br/>

<p align="center">
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=YukiCodepth&show_icons=true&hide_border=true&bg_color=1e1e2e&title_color=cba6f7&text_color=cdd6f4&icon_color=89b4fa&ring_color=a6e3a1" alt="GitHub stats"/>
  <img height="150" src="https://streak-stats.demolab.com?user=YukiCodepth&hide_border=true&background=1E1E2E&ring=CBA6F7&fire=FAB387&currStreakNum=CDD6F4&sideNums=CDD6F4&currStreakLabel=A6E3A1&sideLabels=A6ADC8&dates=6C7086" alt="Streak"/>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:cba6f7,100:1e1e2e&height=110&section=footer" alt="footer"/>
