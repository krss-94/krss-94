<img width="100%" src="https://raw.githubusercontent.com/krss-94/krss-94/main/assets/banner.svg"/>

<br/>

**B.E. ECE undergraduate** (2024–2028) at Sathyabama Institute of Science
and Technology. Focused on hardware
security, FPGA design, and digital signal processing.

Targeting direct-to-industry hardware roles — Samsung, Apple, AMD, Intel,
Qualcomm, MediaTek. Not pursuing grad school.

[GitHub](https://github.com/krss-94) — [LinkedIn](https://www.linkedin.com/in/siva-srinivas-8ab29a324/) — [Email](mailto:sivasrinivasccvv@email.com)

<br/>

---

## 01 — Projects

**Sv32 MMU — Formally Verified Virtual-Memory Retrofit**
Parameterized RISC-V Sv32 MMU (split I/D TLBs, 2-level hardware page-table
walker, ASID, 4 MiB superpages, `sfence.vma`) retrofitted into a pipelined
RV32IM core. Lockstep-verified against Spike with paging on — 5 seeds × 1000
random programs, 0 divergences. Permission checker, arbiter, PTW, TLB and
`mmu_top` (2+2 entries, under stated contracts) plus 16 SVA assertions proved
unbounded via k-induction; 21/21 formal and 12/12 system-level planted mutants
killed. Root-caused 3 bugs, e.g. a stale page-table walk filling the ITLB after
`csrw satp`. 12-point TLB sweep on Artix-7: ~69–75 LUTs per TLB entry.
SystemVerilog · Yosys/Boolector · Verilator · Spike · Vivado
→ [repo](https://github.com/krss-94/rv32_sv32_mmu)

**RISC-V Fusion/Isolation Pipeline — Instruction Fusion & Isolation-Domain Gating**
Instruction fusion (5 idiom pattern-matchers) and isolation-domain gating on a
5-stage in-order RISC-V pipeline, lockstep-verified against Spike across 5
hardware configs — 92/92 tests passing. Root-caused and fixed a gating bug
where the multiply/divide gate was wired to a diagnostic no-op flag instead of
the real busy signal. Post-route timing (WNS) and SAIF power measured on Vivado;
open-source ASIC cross-check (Yosys, OpenROAD on sky130): fusion ~2–5% area,
isolation under 1%.
SystemVerilog · Vivado · Verilator · Spike
→ [repo](https://github.com/krss-94/riscv-fusion-isolation-pipeline)

**FPGA Masked-Share Routing — Physical Isolation Limits**
Investigated physical isolation of masked shares on Xilinx/AMD FPGAs,
building masked AND, XOR, and NAND gadgets and evaluating placement and
routing separation. Built a RapidWright-based switch-box/tile conflict
detector that identified 28 cross-share routing conflicts across 67 tiles,
reducing them to 2 physical locations in under 3 seconds. Evaluated
mitigation via Vivado rerouting and custom PIP-level graph search.
Verilog · Vivado · RapidWright · Python
→ [repo](https://github.com/krss-94/fpga-masked-share-routing)

**RSD — RISC-V Memory Dependency Predictor Hardware-Cost Study**
Established and verified a 1024×1-bit memory-dependency predictor
baseline — 50 LUTs, 14 registers, 32 LUTRAMs, 0 BRAMs. Timing and Fmax
analysis put a fixed-placement lower bound around 52.6 MHz, with the
critical path traced to fpExStage bypass-network fanout rather than the
predictor itself. Validated with Verilator across targeted workloads,
including 11 memory-dependency misprediction events. Extending to wider
predictor configurations as ongoing work.
SystemVerilog · Vivado · Verilator · Zedboard
→ [repo](https://github.com/krss-94/rsd)

**PAIRS** — Phase Artifact Reduction Using Interpolation and Re-Sampling
Multirate phase-vocoder pitch-shifting algorithm reducing transient
pre-echo artifacts against standard phase-vocoder baselines. Fixed L=2
architecture with Kaiser-windowed LPF and radix-2 FFT, ported to C on the
TMS320C6748 DSP kit.
*IEEE — under review*
C

<br/>

---

## 02 — Stack

**Languages** C, Python, Java
**Hardware** ESP32, Arduino Uno, Raspberry Pi, TMS320C6748 DSP Kit, LoRa Ra-02
**Digital Design / FPGA** Verilog, RTL Design, Vivado
**Tools** Git, RapidWright, Verilator
**Signal Processing** FFT, FIR/IIR Filters, Phase Vocoder, TKEO

<br/>

---

## 03 — GitHub

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=krss-94&show_icons=true&theme=github_dark&hide_border=true&bg_color=0d1117&title_color=1f6feb&icon_color=1f6feb&text_color=7d8590&include_all_commits=true" width="49%"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=krss-94&layout=compact&theme=github_dark&hide_border=true&bg_color=0d1117&title_color=1f6feb&text_color=7d8590" width="45%"/>

<br/><br/>

<img width="100%" src="https://ghchart.rshah.org/1f6feb/krss-94"/>

<sub><strong>SIVA SRINIVAS</strong></sub>

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/krss-94/krss-94/output/dist/github-snake-dark.svg"/>
  <img alt="contribution snake" width="100%" src="https://raw.githubusercontent.com/krss-94/krss-94/output/dist/github-snake.svg"/>
</picture>

</div>

<br/>

---

Open to hardware and embedded roles. Research collaboration welcome.
