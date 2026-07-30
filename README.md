# Mini SoC (System-on-Chip) RTL Design and Verification

## Overview

The Mini SoC project is a modular, register-transfer level (RTL) System-on-Chip implementation written in Verilog HDL. Designed to demonstrate digital logic integration, hierarchical hardware design, and simulation verification workflows, this system integrates a 4-bit binary counter, a 2-bit Arithmetic Logic Unit (ALU), and a 2:1 multiplexer into a unified hardware pipeline.

The architecture processes counter state data through arithmetic operations and multiplexing logic, permitting dynamic signal routing based on external select signals (`alu_sel` and `mux_sel`).

---

## Architectural Block Diagram

Below is the top-level RTL architecture showing signal connections, sub-module boundaries, and control signal pathways across the Mini SoC pipeline:

![Mini SoC RTL Architecture](assets/mini_soc_architecture.png)

---

## System Architecture and Submodules

The top-level module `mini_soc` integrates three primary intellectual property (IP) blocks:

1. **4-Bit Binary Counter (`counter.v`)**
   - **Function**: Generates a 4-bit wide incrementing sequence (`count[3:0]`) synchronized to the positive edge of the clock signal (`clk`).
   - **Reset**: Synchronous high-active reset signal (`rst`) that clears the counter register to `4'b0000`.
   - **Bus Splitting**: The upper two bits (`count[3:2]`) serve as input operand `a` to the ALU as well as input channel `in0` of the output multiplexer. The lower two bits (`count[1:0]`) serve as input operand `b` to the ALU.

2. **2-Bit Arithmetic Logic Unit (`alu.v`)**
   - **Function**: Performs 2-bit binary arithmetic operations on inputs `a` (`count[3:2]`) and `b` (`count[1:0]`).
   - **Control**: Operation selection is driven by the `alu_sel` signal:
     - `alu_sel = 0`: Addition (`result = a + b`)
     - `alu_sel = 1`: Subtraction (`result = a - b`)
   - **Output**: Produces a 2-bit computed result vector (`alu_out[1:0]`).

3. **2:1 Multiplexer (`mux.v`)**
   - **Function**: Routes either the raw counter upper bits or the computed ALU result to the primary system output `soc_out[1:0]`.
   - **Control**: Driven by the `mux_sel` signal:
     - `mux_sel = 0`: Selects `in0` (`count[3:2]`)
     - `mux_sel = 1`: Selects `in1` (`alu_out[1:0]`)

---

## Module Interfaces and Signal Descriptions

| Signal Name | Direction | Bit Width | Source Module | Description |
| :--- | :--- | :--- | :--- | :--- |
| `clk` | Input | 1 bit | System | System clock signal for synchronous counter increments. |
| `rst` | Input | 1 bit | System | High-active reset signal to initialize counter state. |
| `alu_sel` | Input | 1 bit | Control | Selects ALU operation mode (0: Addition, 1: Subtraction). |
| `mux_sel` | Input | 1 bit | Control | Selects multiplexer routing channel (0: Counter bits, 1: ALU result). |
| `count[3:0]` | Internal Wire | 4 bits | `counter.v` | Internal 4-bit register tracking the counter state. |
| `alu_out[1:0]` | Internal Wire | 2 bits | `alu.v` | Output vector from the 2-bit ALU computation. |
| `soc_out[1:0]` | Output | 2 bits | `mini_soc` | Top-level system output vector. |

---

## Simulation and Waveform Verification

Simulation is orchestrated via the testbench file `mini_soc_tb.v`, which instantiates the Design Under Test (DUT), generates clock pulses with a 10ns period, and applies stimulus vectors across control inputs (`alu_sel`, `mux_sel`).

### Waveform Analysis

![GTKWave Simulation Output](assets/gtkwave_simulation.png)

### Verification Timeline

1. **Initialization (`t = 0ns` to `10ns`)**: `rst` is asserted high, holding `count[3:0]` at `4'b0000`.
2. **Reset Release (`t = 10ns`)**: `rst` drops to low. The counter starts incrementing on each positive clock edge (`t = 15ns`, `25ns`, `35ns`, ...).
3. **ALU Mode Transition (`t = 30ns`)**: `alu_sel` transitions to `1` (Subtraction mode), altering `alu_out` to evaluate `count[3:2] - count[1:0]`.
4. **Multiplexer Output Switch (`t = 60ns`)**: `mux_sel` switches to `1`, routing `alu_out` directly to `soc_out`.
5. **Addition Mode Reversion (`t = 100ns`)**: `alu_sel` switches back to `0` (Addition mode).
6. **Counter Direct Routing (`t = 120ns`)**: `mux_sel` reverts to `0`, routing raw counter bits `count[3:2]` to `soc_out`.
7. **Simulation Termination (`t = 170ns`)**: `$finish` is called to end waveform dump.

---

## Toolchain and Execution Guide

### Prerequisites

Ensure the following digital design tools are installed on your environment:
- **Verilator** (v4.200 or newer) or **Icarus Verilog** (`iverilog`)
- **Make** / **C++ Compiler** (GCC or Clang for Verilator C++ simulation model generation)
- **GTKWave** (Waveform viewer for `.vcd` files)

### Automated Execution Script (`run.sh`)

A Bash script `run.sh` is provided to compile, build, simulate, and view waveforms in a single command:

```bash
chmod +x run.sh
./run.sh
```

### Manual Compilation using Verilator

```bash
# Compile and create simulation executable
verilator --binary -j 0 -Wall counter.v alu.v mux.v mini_sov.v mini_soc_tb.v --top mini_soc_tb --timing --CFLAGS "-std=c++20" --trace

# Run simulation binary
./obj_dir/Vmini_soc_tb

# Open generated VCD waveform in GTKWave
gtkwave dump.vcd
```

### Manual Compilation using Icarus Verilog

```bash
# Compile Verilog sources
iverilog -o mini_soc_tb.vvp counter.v alu.v mux.v mini_sov.v mini_soc_tb.v

# Execute simulation to dump VCD waveforms
vvp mini_soc_tb.vvp

# View simulation waveforms
gtkwave dump.vcd
```

---

## Repository Structure

```
mini_soc/
├── assets/
│   ├── gtkwave_simulation.png       # Simulation GTKWave trace screenshot
│   └── mini_soc_architecture.png    # RTL architecture block diagram screenshot
├── alu.v                            # 2-bit Arithmetic Logic Unit module
├── counter.v                        # 4-bit synchronous binary counter module
├── mux.v                            # 2-bit 2:1 multiplexer module
├── mini_sov.v                       # Top-level SoC integration module
├── mini_soc_tb.v                    # System testbench with VCD waveform dumping
├── run.sh                           # Verilator & GTKWave automated execution script
├── LICENSE                          # MIT License file
└── README.md                        # Project documentation
```

---

## Contributors

- **M. Madhumitha** - Lead RTL Design & SoC Integration Engineer
- **M. V. Sri Harsha** - Design Verification & Testbench Engineer
- **M. Revathi** - Synthesis & Architecture Optimization Specialist

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.