# Day 5 – Pipelining RISC-V CPU

## Overview

Day 5 focuses on implementing a pipelined RISC-V CPU using **TL-Verilog** in the Makerchip platform as part of the RISC-V MYTH Workshop.

The implementation extends the RISC-V processor developed in the previous days by introducing pipeline stages, instruction decoding, arithmetic and logical operations, branch handling, register forwarding, and data memory access.

The processor executes a program that calculates the sum of integers from 1 to 9 and verifies the result through a load/store operation.

## Objectives

- Implement a pipelined RISC-V processor using TL-Verilog.
- Understand instruction fetch, decode, register read, execution, memory access, and write-back stages.
- Implement RV32I instruction decoding.
- Support arithmetic and logical instructions.
- Implement conditional branches and jump instructions.
- Handle pipeline hazards using valid signals and forwarding.
- Implement load and store operations.
- Verify the processor using the Sum of 1 to 9 program.

## Tools and Technologies

- **Platform:** Makerchip IDE
- **Language:** TL-Verilog
- **Architecture:** RISC-V RV32I
- **Simulation:** SandPiper / Verilator
- **Visualization:** Makerchip CPU Visualization

## Pipeline Architecture

The processor is organized into the following stages:

| Stage | Function |
|---|---|
| @0 | Program Counter (PC) update and instruction memory address |
| @1 | Instruction fetch, instruction decoding, and immediate generation |
| @2 | Register file read, operand forwarding, and target address calculation |
| @3 | ALU operations, branch evaluation, hazard handling, and register write control |
| @4 | Data memory read/write operations |
| @5 | Load data handling and simulation result verification |

## Instruction Support

The implementation includes decoding and execution logic for the following RV32I instruction groups.

### Arithmetic Instructions
- ADD
- SUB
- ADDI

### Logical Instructions
- AND
- OR
- XOR
- ANDI
- ORI
- XORI

### Shift Instructions
- SLL
- SRL
- SRA
- SLLI
- SRLI
- SRAI

### Comparison Instructions
- SLT
- SLTU
- SLTI
- SLTIU

### Branch Instructions
- BEQ
- BNE
- BLT
- BGE
- BLTU
- BGEU

### Jump Instructions
- JAL
- JALR

### Memory Instructions
- LB/LH/LW decoding through the load instruction group
- SB/SH/SW

### Upper Immediate Instructions
- LUI
- AUIPC

## Pipeline Hazard Handling

The processor uses valid signals to control instruction execution and handle pipeline dependencies.

### Register Forwarding

Forwarding logic is implemented to use the result from the previous pipeline stage when the destination register matches a source register of the current instruction.

This reduces data dependency problems without always waiting for the register file write-back.

### Branch and Jump Handling

The program counter is updated based on branch and jump conditions:

- Taken branch target
- JAL target
- JALR target
- Normal sequential PC increment

### Load Handling

Load instructions are handled separately so that loaded data can be written back to the destination register after the memory access stage.

## Test Program – Sum of 1 to 9

The test program calculates:

\[
1+2+3+4+5+6+7+8+9=45
\]

### Register Usage

| Register | Purpose |
|---|---|
| x10 (a0) | Stores the final sum |
| x12 (a2) | Loop limit (10) |
| x13 (a3) | Loop counter |
| x14 (a4) | Accumulated sum |
| x15 | Receives the value loaded from data memory |

### Program Flow

1. Initialize the sum register to zero.
2. Set the loop limit to 10.
3. Initialize the loop counter to zero.
4. Add the counter value to the accumulated sum.
5. Increment the counter.
6. Continue looping while the counter is less than 10.
7. Move the final sum into x10.
8. Store the result into data memory.
9. Load the stored value into x15.
10. Check the final result in the simulation.

## Memory Operations

The program uses the following instructions:

```assembly
SW x10, 4(x0)
LW x15, 4(x0)
```

- `SW` stores the final sum from x10 at memory address 4.
- `LW` loads the stored value into x15.

## Expected Result

| Description | Expected Value |
|---|---:|
| Sum of integers from 1 to 9 | 45 |
| Final loaded value in x15 | 45 |
| Verification condition | x15 == 45 |

The simulation includes the following pass condition:

```verilog
*passed = |cpu/xreg[15]>>5$value == (1+2+3+4+5+6+7+8+9);
*failed = 1'b0;
```

The `passed` signal checks whether register x15 contains the expected value of 45.

## Result

The Day 5 implementation brings together instruction decoding, pipelined execution, register forwarding, branch handling, and data memory operations.

The Sum of 1 to 9 test program is used to verify the final loaded value in register x15.
<img width="1916" height="1171" alt="Screenshot 2026-12-02 145150" src="https://github.com/user-attachments/assets/20b2ec12-8d08-4edc-8829-439e6212a526" />
<img width="1917" height="1198" alt="Screenshot 2026-12-02 124946" src="https://github.com/user-attachments/assets/32ff8854-85e0-499b-942c-b46149e5af6f" />

<img width="1917" height="1172" alt="Screenshot 2026-12-02 144943" src="https://github.com/user-attachments/assets/8445543f-c11e-4387-b098-2c3b91b428ab" />
<img width="1907" height="1176" alt="Screenshot 2026-12-02 145024" src="https://github.com/user-attachments/assets/10867b25-86cb-41fe-9cad-0a1512ad02a7" />
<img width="1905" height="1193" alt="Screenshot 2026-12-02 145051" src="https://github.com/user-attachments/assets/84695601-70f2-4af3-9992-592f4f58c05d" />
<img width="1915" height="1180" alt="Screenshot 2026-12-02 145122" src="https://github.com/user-attachments/assets/343538e1-a454-415a-a19d-7a88816a817a" />

**Expected final verification value: 45 (0x0000002D).**

## Conclusion

The Day 5 implementation demonstrates a pipelined RISC-V CPU using TL-Verilog. It combines the major processor operations, including instruction fetch, decode, execution, memory access, and write-back.

The implementation also introduces forwarding and valid-signal-based control to manage pipeline dependencies and supports load/store operations through data memory.

This completes the Day 5 RISC-V pipelining implementation and its Sum of 1 to 9 verification test.

## Repository Structure

```text
RISC-V-MYTH/
│
└── Day-05/
    ├── README.md
    ├── Day-05.tlv
    └── screenshots/
        ├── cpu_visualization.png
        └── simulation_result.png
```

*Note: Add your actual TL-Verilog source file and Makerchip screenshots to the repository. The filenames above are suggested names.*
