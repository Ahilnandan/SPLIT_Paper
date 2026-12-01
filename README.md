# SPLIT

**An open-source framework for end-to-end concurrent DNN inference on a run-time configurable, dynamically shared PE array.**

## Paper

**The SPLIT paper is anonymized for double-blind review.**

[Read the SPLIT paper (PDF)](612_DATE_DoubleBlind.pdf)

**Note on ASIC comparison: No prior state-of-the-art work combines custom ISA instructions
with a run-time reconfigurable PE array in an ASIC implementation, so there is no directly
comparable published design. We therefore re-implemented the ReNN-RV baseline in ASIC and
used it as the reference in our SPLIT paper.**

SPLIT is a RISC-V-hosted DNN accelerator written in Chisel. A PicoRV32 core drives a
10×10 array of run-time reconfigurable processing elements (RePEs) through a custom ISA
extension. Unlike single-stream designs, SPLIT lets **two independent DNN inference
streams share the same array concurrently**, splitting it column-wise at run time and
reallocating whichever columns one stream leaves idle to the other.

Validated by cycle-accurate simulation, FPGA prototyping on a Xilinx ZCU104, and a
post-route ASIC flow in SkyWater 130 nm.

---

## What it does

**Dynamic column partitioning.** A single boundary register (`splitCol`) divides the array
into a *main* and a *side* partition. Each partition re-indexes off that boundary, so both
address their columns from zero. One register, one subtraction, one mux per column.

**Hardware gap filling.** A layer whose channel count isn't a multiple of ten leaves
columns dark in its last column pass. Under `GAPFILL_AUTO`, hardware measures the
partner's occupancy and grants it the remainder, so the second stream absorbs the gap
instead of it going to waste.

**Concurrency-hidden Winograd.** F(2×2, 3×3) cuts a 3×3 convolution from 36 multiplies to
16. Both transforms are add-only networks; the array itself runs a plain 4-tap MAC on
operands that already carry the transform, so no Winograd-specific arithmetic mode is
needed. The input transform is scheduled inside the partner stream's swap-out window.

**Autonomous spatial walking.** `WALK_START` replaces a CPU-driven per-position polling
loop, traversing every spatial position and channel group in hardware. Measured
per-session overhead drops from ~644 cycles to ~18.

**Loop replay.** A loop body is decoded once at record time into a `LoopFIFO` holding
pre-computed path-mux control state, not decoded instructions — so replayed iterations
pay neither fetch nor decode.

---

## Repository layout

```
chisel/
  src/main/scala/rennrv/     RTL source (Chisel3)
  src/test/scala/rennrv/     ChiselTest / Verilator testbenches
  generated/                 Elaborated Verilog (FPGA config)
  generated_asic/            Elaborated Verilog (ASIC config, SRAM macros)
  vivado/                    Block-design + simulation TCL for ZCU104
  pd/                        Innovus place-and-route scripts
  picorv32_src/              Vendored PicoRV32 core
rennrv_sim/
  dnn/                       Layer descriptors for the evaluated networks
  isa/                       Instruction encodings (Python mirror of Constants.scala)
scripts/                     Dispatch-program generators and weight packers
Latek/                       Paper source
```

### Key modules

| File | Role |
|---|---|
| `SoC.scala` | Top level — host, interconnect, coprocessor |
| `Pipeline.scala` | Fetch-Decode / Execute / Write-Back, `splitCol`, gap-fill grant |
| `PartitionExec.scala` | Per-partition session FSM and weight handshake |
| `PEArray.scala`, `PEColumn.scala`, `RePEUnit.scala` | The 10×10 datapath |
| `LoopFIFO.scala` | Record-once / replay-many instruction store |
| `WinogradInputTransform.scala`, `Winograd2DSequencer.scala` | The Bᵀ·B transform path |
| `ConvWindowPacker.scala` | Windowed depthwise gather |
| `BurstDmaEngine.scala` | AXI4 burst master for weight/activation streaming |
| `AxiInterconnect.scala` | AXI4-Lite crossbar, five memory-mapped targets |

---

## The ISA

Four instruction modes, all inside RISC-V's reserved custom-opcode space:

| Mode | Purpose |
|---|---|
| `M_Micro` | Micro-level control — recording, dispatch, buffer swaps, gap fill |
| `M_Inter` | Inter-layer configuration — array width, bit width, loop count |
| `M_Intra` | Intra-layer computation — MAC and non-MAC operations |
| `M_Activations` | Convolution geometry — input/output dims, kernel, stride, padding |

`M_Activations` and nine `M_Micro` instructions are new in SPLIT. Encodings live in
`chisel/src/main/scala/rennrv/Constants.scala` and are mirrored in
`rennrv_sim/isa/instructions.py` — **both must be kept in sync.**

---

## Building

### Simulation

Requires JDK 11+, sbt, and Verilator.

```bash
cd chisel
sbt test                              # full suite
sbt 'testOnly rennrv.SoCMobileNetTest' # one test
```

### Generate Verilog

```bash
cd chisel
sbt 'runMain rennrv.Elaborate'
```

Output lands in `generated/`. The ASIC configuration (SRAM macros, power pins) elaborates
to `generated_asic/` — use that one for Genus and Innovus, not `generated/`.

### Dispatch programs

The accelerator executes a host program that emits coprocessor instructions at run time.

```bash
python scripts/gen_mobilenetv2_program.py --real
```

### FPGA

```bash
cd chisel/vivado
vivado -mode batch -source rennrv_bd.tcl
```

Targets `xczu7ev` on a ZCU104. The host program and weights load over JTAG; cycle counts
read back from the accelerator's status registers.

---

## Results

Measured against the ReNN-RV baseline:

| Model | Winograd | Gap-Fill | Combined |
|---|---:|---:|---:|
| MobileNetV2 | 1.030× | 1.057× | **1.285×** |
| GhostNetV2 | 1.050× | 1.065× | **1.347×** |
| EfficientNet-B0 | 1.015× | 1.042× | **1.237×** |
| VGG19 | 2.086× | 1.023× | **2.550×** |
| ResNet50 | 1.257× | 1.025× | **1.559×** |
| DenseNet-161-BC | 1.258× | 1.039× | **1.534×** |

Post-route ASIC, SkyWater 130 nm, TT corner, 1.8 V: 52.50 mm² core area,
26.906 mm² instance area, 0.841 W at 100 MHz with timing closure (TNS = 0).

FPGA on ZCU104: 80 DSP, 47.8 K LUT, 26.7 K FF, closing at 200 MHz.

---

## Status

This is research code accompanying a paper submission. It is complete enough to elaborate,
simulate, and run on hardware, but it is not a product — expect rough edges in the
generator scripts and limited documentation outside this file.

The `rennrv` and `rennrv_asic` Scala packages are near-duplicates that differ mainly by
their package line and SRAM instantiation. Shared-logic changes have to be applied to both.

## License

See `chisel/picorv32_src/` for the upstream PicoRV32 license, which covers the vendored
core. The remainder of this repository is released for research use.

## Citation

If you use this work, please cite the accompanying paper:

> *SPLIT: An Open-Source Framework for End-to-End Concurrent DNN Inference via a
> Run-Time Configurable Dynamically Shared PE Array.*
