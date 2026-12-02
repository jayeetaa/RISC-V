
# RISC-V Processor Design – MYTH Workshop

**Author:** Jayeetaa Yeddanapalli  
**GitHub:** [@jayeetaa](https://github.com/jayeetaa)  
**Repository:** [RISC-V](https://github.com/jayeetaa/RISC-V)

---

## About This Repository

This repository documents my hands-on learning and practical exercises through the **RISC-V Based MYTH Workshop**, covering RISC-V architecture, the GNU compiler toolchain, digital logic design, Transaction-Level Verilog (TL-Verilog), processor architecture, and pipelined CPU design.

The workshop progresses from C programming and RISC-V assembly language to digital logic design and the development and verification of a RISC-V processor using TL-Verilog in the Makerchip IDE.

The exercises use Ubuntu Linux, Oracle VirtualBox, the RISC-V GNU Toolchain, Spike Simulator, Makerchip IDE, and supporting tools.

## Workshop Information

| Detail | Description |
|---|---|
| Workshop | RISC-V Based MYTH Workshop |
| Instructor | Steve Hoover |
| Organization | Redwood EDA |
| Architecture | RISC-V |
| Hardware Description Language | Transaction-Level Verilog (TL-Verilog) |
| Design Platform | Makerchip IDE |
| Simulation | Spike, SandPiper, Verilator |
| Focus | RISC-V Architecture and Processor Design |

---

## Learning Journey

### Day 01 – Introduction to RISC-V Architecture and GNU Compiler Toolchain

**Topics Covered**
- Introduction to RISC-V Instruction Set Architecture.
- Software-to-hardware execution flow.
- C programming using GCC.
- RISC-V GNU cross-compilation.
- Object files and ELF format.
- Assembly generation and disassembly using Objdump.
- Compiler optimization using `-O1` and `-Ofast`.
- Program execution using Spike Simulator.
- Spike debugging and register inspection.
- Signed and unsigned integer representation.

**Practical Implementation**
- Developed a C program to calculate the sum of integers from 1 to 100.
- Cross-compiled the program for the RISC-V 64-bit architecture.
- Generated and inspected RISC-V object files.
- Executed the compiled program using Spike.

**Verified Output**
```text
Sum of numbers from 1 to 100 is 5050
```

[View Day 01 – Introduction to ISA](./Day-01-Introduction-to-ISA/)

---

### Day 02 – Application Binary Interface (ABI)

**Topics Covered**
- RISC-V GNU Compiler Toolchain.
- C and RISC-V assembly language integration.
- Application Binary Interface concepts.
- Function arguments and return values.
- RISC-V register conventions.
- Assembly programming using `a0`, `a1`, `a2`, `a3`, and `a4`.
- Cross-compilation using RISC-V GCC.
- ELF executable generation.
- Assembly disassembly using Objdump.
- Workshop collateral exploration.
- Firmware generation and hexadecimal file formats.
- Verilog testbench-based processor simulation.

**Practical Implementation**

Implemented a summation program using a C application and an external RISC-V assembly function.

The assembly function uses:
- `ADD` – Register-to-register addition.
- `ADDI` – Immediate addition.
- `BLT` – Conditional branching.
- `RET` – Function return.

**Verified Output**
```text
Sum of numbers from 1 to 9 is 45
```

Also explored the PicoRV32 processor simulation environment using Icarus Verilog and VVP.

[View Day 02 – Application Binary Interface](./Day-02-Application-Binary-Interface/)

---

### Day 03 – Digital Logic Design Using TL-Verilog

**Topics Covered**

**Digital Logic Fundamentals**
- AND, OR, NOT, NAND, NOR, XOR, and XNOR gates.
- Boolean algebra and truth tables.
- Bitwise and logical operators.

**Combinational Logic**
- Full Adder.
- Ripple Carry Adder.
- Multiplexer (MUX).
- Vector operations.
- Combinational calculator.

**Sequential Logic**
- Clock and flip-flop concepts.
- Reset operations.
- Fibonacci sequence generator.
- Counter implementation.
- Sequential calculator.

**Pipelining**
- Pipeline stages and retiming.
- Throughput and latency.
- High-frequency design.
- Two-stage and multi-stage calculators.
- Validity-based pipeline control.
- Clock gating concepts.

**Advanced TL-Verilog Concepts**
- Pipeline scopes and stage notation.
- Hierarchical design and hardware replication.
- Makerchip NAV-TLV diagrams.
- Waveform analysis.
- Makerchip VIZ visualization.

**Practical Implementations**
- Full Adder and Multiplexer.
- Combinational arithmetic calculator.
- Fibonacci sequence generator.
- Sequential counter.
- Pythagoras pipeline.
- Two-cycle calculator with validity.
- Hierarchical Pythagoras calculation.

[View Day 03 – Digital Logic Design Using TL-Verilog](./Day-03-Digital%20Logic%20Design%20Using%20TL-Verilog/)

---

### Day 04 – Building a RISC-V Processor Using TL-Verilog

**Topics Covered**
- RISC-V RV32I processor architecture.
- Program Counter implementation.
- Instruction memory and instruction fetching.
- RISC-V instruction formats.
- Instruction decoding.
- Immediate generation.
- Instruction field extraction and validity.
- Register file read and write operations.
- Arithmetic Logic Unit (ALU).
- ADD and ADDI instructions.
- Conditional branch instructions.
- Branch target calculation.
- Program Counter feedback and selection.
- Makerchip waveform analysis and CPU visualization.

**Processor Components**

| Component | Function |
|---|---|
| Program Counter | Maintains the instruction address |
| Instruction Memory | Stores processor instructions |
| Instruction Decoder | Identifies instruction operations |
| Immediate Generator | Generates immediate values |
| Register File | Reads and stores register values |
| ALU | Performs arithmetic operations |
| Branch Logic | Evaluates conditional branches |
| Write-Back Logic | Writes results into registers |

**Practical Implementation**

Built a simple RISC-V processor using TL-Verilog and Makerchip. The processor executes a program to calculate the sum of integers from 1 to 9 using ADD, ADDI, and BLT instructions.

**Verification Result**
```text
x10 (a0) = 45
Hexadecimal = 0x0000002D
```

[View Day 04 – Building a RISC-V Processor Using TL-Verilog](./Day-04-Building%20a%20RISC-V%20Processor%20Using%20TL-Verilog/)

---

### Day 05 – Pipelining RISC-V CPU

**Topics Covered**
- Pipelined RISC-V CPU architecture.
- Instruction fetch and decode.
- Register file operations.
- Arithmetic and logical instruction execution.
- RV32I instruction decoding.
- Pipeline stages and signal propagation.
- Register forwarding.
- Pipeline hazard handling.
- Valid-signal-based pipeline control.
- Conditional branches and jump instructions.
- Data memory read and write operations.
- Load and store instruction handling.
- CPU visualization and simulation verification.

**Pipeline Architecture**

| Stage | Function |
|---|---|
| @0 | Program Counter update and instruction memory address |
| @1 | Instruction fetch, decoding, and immediate generation |
| @2 | Register file read, forwarding, and target address calculation |
| @3 | ALU operations, branch evaluation, and hazard handling |
| @4 | Data memory read/write operations |
| @5 | Load data handling and result verification |

**Instruction Groups Covered**

- Arithmetic: ADD, SUB, ADDI.
- Logical: AND, OR, XOR, ANDI, ORI, XORI.
- Shift: SLL, SRL, SRA, SLLI, SRLI, SRAI.
- Comparison: SLT, SLTU, SLTI, SLTIU.
- Branch: BEQ, BNE, BLT, BGE, BLTU, BGEU.
- Jump: JAL, JALR.
- Memory: LB, LH, LW, SB, SH, SW.
- Upper Immediate: LUI, AUIPC.

**Pipeline Concepts**
- Register forwarding to handle data dependencies.
- Valid signals to control meaningful pipeline transactions.
- Branch and jump-based Program Counter selection.
- Load data handling through memory and write-back stages.

**Practical Implementation**

Worked on extending the RISC-V processor with pipelined execution, forwarding logic, branch handling, and data memory operations.

The sum of integers from 1 to 9 program is used as a verification example. The calculated result is stored in data memory and loaded into register x15.

**Expected Verification Result**
```text
Sum of numbers from 1 to 9 = 45
x15 = 45
Hexadecimal = 0x0000002D
```

**Pass Condition**
```verilog
*passed = |cpu/xreg[15]>>5$value == (1+2+3+4+5+6+7+8+9);
*failed = 1'b0;
```

[View Day 05 – Pipelining RISC-V CPU](./Day-05-Pipelining%20RISC-V%20CPU/)

---

## Tools and Technologies

| Tool / Technology | Application |
|---|---|
| Ubuntu Linux | Development environment |
| Oracle VirtualBox | Linux virtual machine |
| GCC | C program compilation |
| RISC-V GNU Toolchain | RISC-V cross-compilation |
| GNU Assembler | Assembly program compilation |
| GNU Objdump | Instruction disassembly |
| Spike Simulator | RISC-V instruction simulation |
| Proxy Kernel (pk) | Application execution environment |
| Icarus Verilog | Verilog simulation |
| VVP | Testbench simulation execution |
| PicoRV32 | RISC-V processor core exploration |
| Makerchip IDE | TL-Verilog development and simulation |
| TL-Verilog | Hardware design |
| SandPiper | TL-Verilog compilation |
| Verilator | Simulation and verification |

---

## Key Learning Outcomes

Through the five days of practical exercises, I gained experience in:

1. Understanding RISC-V architecture and instruction execution.
2. Working with the RISC-V GNU Compiler Toolchain.
3. Writing and debugging C and RISC-V assembly programs.
4. Understanding function calling conventions and ABI.
5. Analyzing ELF files and machine-level instructions.
6. Designing combinational and sequential digital circuits.
7. Implementing digital logic using TL-Verilog.
8. Understanding pipeline stages, latency, and throughput.
9. Implementing a RISC-V processor datapath.
10. Understanding instruction decoding and immediate generation.
11. Implementing register file operations and ALU functionality.
12. Understanding conditional branching and control flow.
13. Exploring pipeline forwarding and hazard handling.
14. Understanding memory read and write operations.
15. Simulating and verifying processor functionality using Makerchip.

---

## Repository Structure

```text
RISC-V/
│
├── README.md
│
├── Day-01-Introduction-to-ISA/
│   └── README.md
│
├── Day-02-Application-Binary-Interface/
│   └── README.md
│
├── Day-03-Digital Logic Design Using TL-Verilog/
│   └── README.md
│
├── Day-04-Building a RISC-V Processor Using TL-Verilog/
│   └── README.md
│
└── Day-05-Pipelining RISC-V CPU/
    └── README.md
```

Each day's folder contains its respective README documenting concepts, practical exercises, implementation details, commands, observations, and available screenshots.

---

## References and Learning Resources

- [RISC-V International](https://riscv.org/)
- [Makerchip IDE](https://makerchip.com/)
- [Redwood EDA](https://www.redwoodeda.com/)
- [TL-Verilog](https://www.tl-x.org/)
- [RISC-V MYTH Workshop – GitHub](https://github.com/stevehoover/RISC-V_MYTH_Workshop)
- [RISC-V Workshop Collaterals](https://github.com/kunalg123/riscv_workshop_collaterals)

---

## Conclusion

The RISC-V Based MYTH Workshop provided practical exposure to processor architecture, digital logic design, and hardware implementation using TL-Verilog.

Starting with C programming, assembly language, and the GNU compiler toolchain, the learning journey progressed through combinational and sequential logic design, pipelining, processor datapath implementation, and pipeline hazard handling.

These exercises helped me understand how a RISC-V processor works, how its functional blocks communicate, and how processor designs can be developed, simulated, and verified using TL-Verilog and Makerchip.

**RISC-V MYTH Workshop – Days 01 to 05.**

---

**Author:** Jayeetaa Yeddanapalli  
**GitHub:** [jayeetaa](https://github.com/jayeetaa)  
**Repository:** [RISC-V](https://github.com/jayeetaa/RISC-V)
