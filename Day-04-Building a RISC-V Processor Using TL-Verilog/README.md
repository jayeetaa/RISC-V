# Day 04 – Building a RISC-V Processor Using TL-Verilog

## Workshop Information

| Detail | Description |
|---|---|
| Workshop | RISC-V Based MYTH Workshop |
| Instructor | Steve Hoover – Founder, Redwood EDA |
| Platform | Makerchip IDE |
| Hardware Description Language | Transaction-Level Verilog (TL-Verilog) |
| Architecture | RISC-V RV32I instruction subset |
| Day | 04 |

---

## 1. Overview

Day 04 of the RISC-V Based MYTH Workshop focused on understanding the internal architecture of a RISC-V processor and building a simple processor using Transaction-Level Verilog (TL-Verilog) in the Makerchip IDE.

The objective was to understand how a processor fetches instructions, decodes them, reads register values, performs arithmetic operations, writes results back into the register file and handles conditional branching.

The processor was developed step by step by implementing and connecting its major functional blocks:

- Program Counter (PC)
- Instruction Memory (IMem)
- Instruction Fetch
- Instruction Decoder
- Immediate Generation
- Register File (RF)
- Arithmetic Logic Unit (ALU)
- Register File Write-Back
- Branch Decision Logic
- Branch Target Calculation
- PC Feedback and Selection

The **Sum of 1 to 9** program was used to test the processor. The processor repeatedly adds numbers from 1 to 9 using arithmetic instructions and a conditional branch.

The expected result is:

```text
1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9 = 45
```

The final result is stored in register `x10` (`a0`).

---

## 2. Objectives

The main objectives of Day 04 were:

- Understand the basic architecture of a RISC-V processor.
- Understand the role of the Program Counter.
- Implement instruction fetching using instruction memory.
- Identify different RISC-V instruction formats.
- Understand opcode-based instruction classification.
- Generate immediate values for different instruction formats.
- Extract instruction fields such as `opcode`, `rd`, `rs1`, `rs2`, `funct3` and `funct7`.
- Understand register-field validity signals.
- Read operands from the register file.
- Decode individual RISC-V instructions.
- Implement ADD and ADDI arithmetic operations.
- Write the ALU result back into the register file.
- Implement conditional branch decision logic.
- Calculate branch target addresses.
- Update the Program Counter based on branch conditions.
- Analyze processor execution using Makerchip waveforms.
- Verify the final result of the Sum of 1 to 9 program.

---

## 3. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Makerchip IDE | Writing and simulating the processor |
| TL-Verilog | Describing processor hardware |
| RISC-V ISA | Instruction-set architecture |
| `risc-v_shell_lib.tlv` | RISC-V workshop support library |
| `m4_asm` | Generating RISC-V instructions |
| Instruction Memory | Stores program instructions |
| Register File | Stores register values |
| Makerchip Waveform Viewer | Observing signal changes during execution |
| CPU Visualization | Viewing the processor architecture |

---

## 4. Understanding the RISC-V Processor Architecture

A RISC-V processor consists of several functional blocks that work together to execute instructions.

Each block performs a specific task, beginning with instruction fetching and continuing through decoding, execution and write-back.

### 4.1 Major Components

| Component | Function |
|---|---|
| Program Counter (PC) | Holds the address of the instruction to be fetched |
| Instruction Memory (IMem) | Stores and provides instructions |
| Instruction Decoder | Identifies instruction types and operations |
| Register File (RF) | Stores register values and supplies source operands |
| ALU | Performs arithmetic and logical operations |
| Data Memory (DMem) | Handles load and store data operations |
| Branch Logic | Determines whether a conditional branch is taken |
| Branch Target Adder | Calculates the branch target address |
| PC Selection Logic | Selects the next sequential PC or branch target |

### 4.2 Instruction Execution Flow

The basic processor execution flow is:

```text
        Program Counter
               |
               v
       Instruction Memory
               |
               v
        Instruction Fetch
               |
               v
       Instruction Decode
               |
               v
        Register File Read
               |
               v
              ALU
               |
               v
      Register File Write-Back
               |
               v
        Next Instruction
```

The branch logic works alongside the normal execution path. It determines whether the processor should continue with the next sequential instruction or jump to a branch target.

### 4.3 Processor Architecture Diagram

![RISC-V Processor Architecture](screenshots/riscv_processor_architecture.png)

---

## 5. Program Used – Sum of 1 to 9

To verify the processor, a program was written to calculate the sum of numbers from 1 to 9.

### 5.1 Register Usage

| Register | ABI Name | Purpose |
|---|---|---|
| `x0` | `zero` | Always contains zero |
| `x10` | `a0` | Stores the final result |
| `x12` | `a2` | Stores the loop limit, 10 |
| `x13` | `a3` | Loop counter |
| `x14` | `a4` | Accumulator for the sum |

### 5.2 RISC-V Instruction Sequence

```asm
ADD   x10, x0,  x0
ADD   x14, x10, x0
ADDI  x12, x10, 10
ADD   x13, x10, x0
ADD   x14, x13, x14
ADDI  x13, x13, 1
BLT   x13, x12, loop
ADD   x10, x14, x0
```

### 5.3 TL-Verilog Assembly Definitions

The instructions are generated using the workshop `m4_asm` macro:

```tlv
m4_asm(ADD, r10, r0, r0)
m4_asm(ADD, r14, r10, r0)
m4_asm(ADDI, r12, r10, 1010)
m4_asm(ADD, r13, r10, r0)
m4_asm(ADD, r14, r13, r14)
m4_asm(ADDI, r13, r13, 1)
m4_asm(BLT, r13, r12, 1111111111000)
m4_asm(ADD, r10, r14, r0)
```

### 5.4 Working of the Program

1. Initialize `x10` to zero.
2. Initialize the accumulator register `x14`.
3. Store the loop limit 10 in `x12`.
4. Initialize the counter `x13` to zero.
5. Add the counter value to the accumulator.
6. Increment the counter by one.
7. Use BLT to check whether the counter is less than 10.
8. If the condition is true, branch back and repeat the addition.
9. When the condition becomes false, copy the accumulated result into `x10`.

The expected final result is:

```text
x10 = 45
```

---

## 6. Program Counter (PC)

### 6.1 Objective

The Program Counter is a register that holds the address of the instruction to be fetched.

In a standard 32-bit RISC-V instruction sequence, each instruction occupies 4 bytes. Therefore, during normal sequential execution, the PC advances by 4.

```text
Next PC = Current PC + 4
```

During reset, the PC is initialized to zero.

### 6.2 Important Signals

| Signal | Description |
|---|---|
| `$reset` | Receives the reset signal |
| `$pc` | Holds the current instruction address |
| `$imem_rd_en` | Enables instruction memory reading |
| `$imem_rd_addr` | Specifies the instruction memory address |

### 6.3 TL-Verilog Implementation

```tlv
$reset = *reset;

$pc[31:0] = >>1$reset ? 32'd0 :
            >>1$taken_br ? >>1$br_tgt_pc :
            (>>1$pc + 32'd4);

$imem_rd_en = !$reset;

$imem_rd_addr[M4_IMEM_INDEX_CNT-1:0] =
    $pc[M4_IMEM_INDEX_CNT+1:2];
```

### 6.4 Working

- `$reset` receives the external reset signal.
- During reset, the PC is initialized to zero.
- During normal sequential execution, the PC increments by 4.
- When a branch is taken, the PC is redirected to the branch target.
- `$imem_rd_en` enables instruction-memory reads when reset is inactive.
- `$imem_rd_addr` selects the instruction-memory word using the PC address bits.

The `>>1` notation accesses the signal value from the previous cycle in TL-Verilog.

### 6.5 Expected PC Sequence

During normal sequential execution:

```text
0 → 4 → 8 → 12 → 16 → 20 → ...
```

**Waveform Observation**

The waveform should show the PC initialized to zero and then advancing by 4 during sequential execution. When a branch is taken, the PC should select the branch target instead.

![Program Counter Waveform](screenshots/pc_waveform.png)

---

## 7. Instruction Memory and Instruction Fetch

### 7.1 Objective

Instruction Memory stores the RISC-V instructions that the processor needs to execute.

The PC supplies the instruction address, and instruction memory provides the corresponding 32-bit instruction.

### 7.2 Instruction Memory Signals

| Signal | Description |
|---|---|
| `$imem_rd_en` | Enables instruction-memory reading |
| `$imem_rd_addr` | Selects the instruction location |
| `$imem_rd_data` | Provides the fetched instruction |
| `$instr` | Holds the instruction for decoding |

### 7.3 Instruction Memory Instantiation

The workshop instruction-memory macro is instantiated using:

```tlv
m4+imem(@1)
```

### 7.4 Address Calculation

Each instruction is 32 bits, which is equal to 4 bytes.

Therefore, the instruction memory can use a word address instead of the byte address.

```text
Instruction Memory Index = PC / 4
```

| PC Address | Instruction Memory Index |
|---:|---:|
| 0 | 0 |
| 4 | 1 |
| 8 | 2 |
| 12 | 3 |
| 16 | 4 |

The two least significant bits of the PC are not required for selecting a 32-bit instruction word.

### 7.5 Instruction Fetch

The fetched instruction is assigned using:

```tlv
$instr[31:0] = $imem_rd_data[31:0];
```

The instruction-fetch flow is:

```text
       $pc
        |
        v
  $imem_rd_addr
        |
        v
  Instruction Memory
        |
        v
  $imem_rd_data
        |
        v
      $instr
```

**Waveform Observation**

The waveform should show the instruction-memory address changing with the PC and the corresponding instruction appearing at the read-data output.

![Instruction Fetch Waveform](screenshots/instruction_fetch.png)

---

## 8. Instruction Formats and Identification

### 8.1 Objective

RISC-V instructions have different formats depending on the operation being performed.

The processor must identify the instruction format before extracting its fields.

The six basic instruction formats are:

| Format | Purpose |
|---|---|
| R-Type | Register-to-register operations |
| I-Type | Immediate operations and loads |
| S-Type | Store operations |
| B-Type | Conditional branch operations |
| U-Type | Upper-immediate operations |
| J-Type | Jump operations |

### 8.2 Instruction-Type Identification

The instruction format is identified using bits `[6:2]` of the instruction.

The implementation uses signals such as:

```tlv
$is_i_instr
$is_r_instr
$is_s_instr
$is_b_instr
$is_u_instr
$is_j_instr
```

The `==?` operator performs pattern matching. The `x` character represents a don't-care bit.

### 8.3 Working

- R-type instructions perform register-to-register operations.
- I-type instructions use an immediate value.
- S-type instructions are used for store operations.
- B-type instructions perform conditional branching.
- U-type instructions contain upper immediate values.
- J-type instructions are used for jump operations.

Identifying the format helps the processor determine how the remaining instruction bits should be interpreted.

![Instruction Format Identification](screenshots/instruction_format.png)

---

## 9. Immediate Generation

### 9.1 Objective

An immediate is a constant value encoded directly inside an instruction.

Different RISC-V instruction formats store immediate values in different bit positions. Therefore, the processor reconstructs the immediate according to the identified instruction type.

The generated immediate is stored in:

```tlv
$imm[31:0]
```

### 9.2 Immediate Generation Logic

```tlv
$imm[31:0] = $is_i_instr ? {{21{$instr[31]}}, $instr[30:20]} :
             $is_s_instr ? {{21{$instr[31]}}, $instr[30:25], $instr[11:7]} :
             $is_b_instr ? {{20{$instr[31]}}, $instr[7],
                            $instr[30:25], $instr[11:8], 1'b0} :
             $is_u_instr ? {$instr[31:12], 12'b0} :
             $is_j_instr ? {{12{$instr[31]}}, $instr[19:12],
                            $instr[20], $instr[30:21], 1'b0} :
                           32'b0;
```

### 9.3 Explanation

| Format | Immediate Generation |
|---|---|
| I-Type | Extracts the immediate from instruction bits `[31:20]` and sign-extends it |
| S-Type | Combines bits `[31:25]` and `[11:7]` |
| B-Type | Reconstructs the branch offset from non-contiguous bits |
| U-Type | Places the 20-bit immediate in the upper 20 bits |
| J-Type | Reconstructs the jump offset from non-contiguous bits |

Sign extension preserves the signed value when an immediate is expanded to 32 bits.

For B-type and J-type instructions, the least significant bit is zero because the offsets are aligned.

**Waveform Observation**

Observe `$imm` along with `$instr` and the instruction-type signals. The immediate should change according to the currently fetched instruction.

![Immediate Generation](screenshots/immediate_generation.png)

---

## 10. Instruction Field Extraction and Validity

### 10.1 Objective

After identifying the instruction format, the processor extracts the individual fields from the 32-bit instruction.

These fields provide the register addresses and operation information needed by the decoder and register file.

### 10.2 Instruction Fields

| Field | Bit Positions | Purpose |
|---|---|---|
| `opcode` | `[6:0]` | Identifies the general instruction operation |
| `rd` | `[11:7]` | Destination register |
| `funct3` | `[14:12]` | Further identifies the operation |
| `rs1` | `[19:15]` | First source register |
| `rs2` | `[24:20]` | Second source register |
| `funct7` | `[31:25]` | Additional operation information |

### 10.3 Validity Signals

Not every instruction uses all the fields.

For example:

- ADD uses `rd`, `rs1` and `rs2`.
- ADDI uses `rd` and `rs1`.
- A branch instruction uses `rs1` and `rs2`, but does not write to `rd`.

Validity signals identify which fields are meaningful for the current instruction.

The implementation uses:

```tlv
$funct7_valid
$rs2_valid
$rs1_valid
$funct3_valid
$rd_valid
```

The extracted field values are used only when their corresponding validity conditions are satisfied.

**Waveform Observation**

Observe the instruction fields and their validity signals. Check that the required fields are enabled for ADD, ADDI and branch instructions.

![Instruction Fields and Validity](screenshots/instruction_fields_validity.png)

---

## 11. Individual Instruction Decoding

### 11.1 Objective

Instruction decoding identifies the exact operation that the processor must perform.

The decoder uses the `funct7`, `funct3` and `opcode` fields.

### 11.2 Decode Bits

```tlv
$dec_bits[10:0] = {$funct7[5], $funct3, $opcode};
```

### 11.3 Instruction Decode Signals

The implementation identifies the following instructions:

```tlv
$is_beq
$is_bne
$is_blt
$is_bge
$is_bltu
$is_bgeu
$is_addi
$is_add
```

### 11.4 Explanation

| Instruction | Operation |
|---|---|
| BEQ | Branch if equal |
| BNE | Branch if not equal |
| BLT | Branch if less than (signed) |
| BGE | Branch if greater than or equal (signed) |
| BLTU | Branch if less than (unsigned) |
| BGEU | Branch if greater than or equal (unsigned) |
| ADD | Add two register values |
| ADDI | Add a register value and an immediate |

Branch instructions share the same opcode, but their `funct3` values distinguish the comparison operation.

ADD and ADDI are identified using their respective opcode patterns.

**Waveform Observation**

When an ADD instruction is fetched, `$is_add` should be asserted. When ADDI is fetched, `$is_addi` should be asserted. When the BLT instruction is fetched, `$is_blt` should be asserted.

![Individual Instruction Decode](screenshots/instruction_decode.png)

---

## 12. Register File Read

### 12.1 Objective

The register file stores the processor's register values and provides the source operands required by the ALU and branch logic.

The processor uses two read ports to obtain the values of `rs1` and `rs2`.

### 12.2 Register File Read Logic

```tlv
$rf_rd_en1 = $rs1_valid;
$rf_rd_index1[4:0] = $rs1;

$rf_rd_en2 = $rs2_valid;
$rf_rd_index2[4:0] = $rs2;

$src1_value[31:0] = $rf_rd_data1;
$src2_value[31:0] = $rf_rd_data2;
```

### 12.3 Important Signals

| Signal | Purpose |
|---|---|
| `$rf_rd_en1` | Enables the first read port |
| `$rf_rd_index1` | Selects the first source register |
| `$rf_rd_data1` | Provides the first register value |
| `$rf_rd_en2` | Enables the second read port |
| `$rf_rd_index2` | Selects the second source register |
| `$rf_rd_data2` | Provides the second register value |
| `$src1_value` | First source operand |
| `$src2_value` | Second source operand |

### 12.4 Register File Macro

The MYTH workshop provides a register-file macro. It is instantiated using:

```tlv
m4+rf(@1, @1)
```

The macro handles the internal register storage and read/write operations.

In this exercise, the processor connects its read and write signals to the provided register-file interface instead of manually creating the register array.

**Waveform Observation**

Observe the read enables, read addresses, read-data outputs and source operand values. The values supplied to the ALU should correspond to the selected source registers.

![Register File Read](screenshots/register_file_read.png)

---

## 13. ALU Operations – ADD and ADDI

### 13.1 Objective

The Arithmetic Logic Unit performs operations based on the decoded instruction.

For this implementation, the ALU supports the ADD and ADDI operations required by the Sum of 1 to 9 program.

### 13.2 ADD Instruction

ADD performs register-to-register addition.

```text
result = rs1 + rs2
```

The ALU adds the values obtained from the two source registers.

### 13.3 ADDI Instruction

ADDI performs register-immediate addition.

```text
result = rs1 + immediate
```

The ALU adds the first source-register value and the generated immediate.

### 13.4 ALU Implementation

```tlv
$result[31:0] = $is_addi ? $src1_value + $imm :
                ($is_add ? $src1_value + $src2_value : 32'bx);
```

### 13.5 Working

- When `$is_addi` is active, the ALU adds `$src1_value` and `$imm`.
- When `$is_add` is active, the ALU adds `$src1_value` and `$src2_value`.
- The selected arithmetic result is passed to the register-file write-back logic.

In the Sum of 1 to 9 program, ADD performs the accumulation and ADDI increments the counter.

**Waveform Observation**

Observe `$src1_value`, `$src2_value`, `$imm`, `$is_add`, `$is_addi` and `$result`.

The ALU result should match the arithmetic operation selected by the decoder.

![ADD and ADDI Execution](screenshots/add_addi.png)

---

## 14. Register File Write-Back

### 14.1 Objective

After the ALU calculates the result, it must be written into the destination register so that subsequent instructions can use the updated value.

### 14.2 Write-Back Logic

```tlv
$rf_wr_en = ($rd == 5'b0) ? 1'b0 : $rd_valid;

$rf_wr_index[4:0] = $rd;
$rf_wr_data[31:0] = $result;
```

### 14.3 Important Signals

| Signal | Purpose |
|---|---|
| `$rf_wr_en` | Enables register-file writing |
| `$rf_wr_index` | Selects the destination register |
| `$rf_wr_data` | Contains the data to be written |

### 14.4 Working

- `$rf_wr_en` determines whether a register should be updated.
- `$rf_wr_index` identifies the destination register.
- `$rf_wr_data` carries the ALU result.
- Writing is disabled when the destination register is `x0`.

In RISC-V, register `x0` is hardwired to zero and cannot be modified.

**Waveform Observation**

Check that the write enable is active for instructions that write a result, that the destination address matches `rd`, and that the write data matches the ALU result.

![Register File Write-Back](screenshots/register_file_writeback.png)

---

## 15. Conditional Branching and Branch Target Calculation

### 15.1 Objective

During normal sequential execution, the PC increments by 4. However, programs also require loops and decision-making.

Conditional branch instructions allow the processor to change the execution sequence depending on a comparison between two register values.

### 15.2 Branch Instructions

The decoder identifies six conditional branch instructions:

| Instruction | Condition |
|---|---|
| BEQ | Branch if equal |
| BNE | Branch if not equal |
| BLT | Branch if less than (signed) |
| BGE | Branch if greater than or equal (signed) |
| BLTU | Branch if less than (unsigned) |
| BGEU | Branch if greater than or equal (unsigned) |

### 15.3 Branch Decision Logic

The processor compares the two source-register values and generates `$taken_br`.

```tlv
$taken_br = $is_beq  ? $src1_value == $src2_value :
            $is_bne  ? $src1_value != $src2_value :
            $is_blt  ? (($src1_value < $src2_value) ^
                        ($src1_value[31] != $src2_value[31])) :
            $is_bge  ? (($src1_value >= $src2_value) ^
                        ($src1_value[31] != $src2_value[31])) :
            $is_bltu ? $src1_value < $src2_value :
            $is_bgeu ? $src1_value >= $src2_value :
                       1'b0;
```

The signed comparison logic accounts for the sign bits of the operands. Unsigned comparisons directly compare the values as unsigned quantities.

### 15.4 Branch Target Calculation

The branch target address is calculated by adding the generated immediate to the current PC.

```tlv
$br_tgt_pc[31:0] = $pc + $imm;
```

### 15.5 PC Update with Branch Feedback

The PC selects between the branch target and the next sequential address.

```tlv
$pc[31:0] = >>1$reset ? 32'd0 :
            >>1$taken_br ? >>1$br_tgt_pc :
            (>>1$pc + 32'd4);
```

### 15.6 Working

- If the branch condition is true, `$taken_br` becomes active.
- The PC is updated with `$br_tgt_pc`.
- If the branch condition is false, the PC advances by 4.
- In the Sum of 1 to 9 program, BLT checks whether the counter is less than 10.
- If the condition is true, execution returns to the loop.
- Once the condition becomes false, execution continues to the final ADD instruction.

**Waveform Observation**

Observe `$is_blt`, `$src1_value`, `$src2_value`, `$taken_br`, `$br_tgt_pc` and `$pc`.

When the branch condition is satisfied, the next PC should select the branch target. Otherwise, it should continue sequentially.

![Branch Decision and PC Feedback](screenshots/branch_feedback.png)

---

## 16. Integration of Processor Components

After implementing the individual processor blocks, the instruction memory, register file and CPU visualization macros are connected.

### 16.1 Macro Instantiation

```tlv
|cpu
    m4+imem(@1)
    m4+rf(@1, @1)
    //m4+dmem(@4)

m4+cpu_viz(@4)
```

### 16.2 Explanation

- `m4+imem(@1)` instantiates the instruction memory.
- `m4+rf(@1, @1)` instantiates the register file.
- `m4+dmem(@4)` is commented out because the current Sum of 1 to 9 program does not require data-memory operations.
- `m4+cpu_viz(@4)` enables the CPU visualization in Makerchip.

The individual processor components are connected to form the simple RISC-V processor used in this exercise.

![Complete Processor Integration](screenshots/processor_integration.png)

---

## 17. Simulation and Waveform Analysis

After integrating the processor components, the design is simulated in Makerchip.

The waveform viewer helps observe how the processor signals change during execution.

### 17.1 Important Signals to Observe

| Signal | Purpose |
|---|---|
| `$pc` | Current instruction address |
| `$instr` | Fetched instruction |
| `$imem_rd_addr` | Instruction-memory address |
| `$imem_rd_data` | Instruction-memory output |
| `$imm` | Generated immediate |
| `$rs1` | First source register |
| `$rs2` | Second source register |
| `$rd` | Destination register |
| `$result` | ALU result |
| `$taken_br` | Branch decision |
| `$br_tgt_pc` | Branch target address |
| `$rf_wr_en` | Register write enable |
| `$rf_wr_data` | Register write data |

### 17.2 What the Waveform Demonstrates

The waveform can be used to inspect:

1. PC initialization and sequential increment.
2. Instruction-memory address generation.
3. Instruction fetching.
4. Instruction-type identification.
5. Immediate generation.
6. Register-file read operations.
7. ADD and ADDI execution.
8. Register-file write-back.
9. BLT branch decision.
10. Branch target generation and PC redirection.

![Complete Processor Waveform](screenshots/processor_waveform.png)

---

## 18. Final Result Verification

The Sum of 1 to 9 program uses the following registers:

| Register | Purpose | Final Value |
|---|---|---:|
| `x10 (a0)` | Final output | 45 |
| `x12 (a2)` | Loop limit | 10 |
| `x13 (a3)` | Counter | 10 |
| `x14 (a4)` | Accumulated sum | 45 |

The accumulator progresses as follows:

| Iteration | Accumulated Sum |
|---:|---:|
| 1 | 1 |
| 2 | 3 |
| 3 | 6 |
| 4 | 10 |
| 5 | 15 |
| 6 | 21 |
| 7 | 28 |
| 8 | 36 |
| 9 | 45 |

The final ADD instruction transfers the accumulated value from `x14` to `x10`.

### 18.1 Pass and Fail Conditions

The final result is checked using:

```tlv
*passed = |cpu/xreg[10]>>5$value == (1+2+3+4+5+6+7+8+9);

*failed = 1'b0;
```

### 18.2 Explanation

- `cpu/xreg[10]` refers to register `x10` in the CPU hierarchy.
- `>>5` identifies the specified pipeline stage in the TL-Verilog hierarchy.
- The pass condition checks whether the value in `x10` equals the expected sum.
- The fail condition is kept at zero in this implementation.

### 18.3 Expected Result

```text
Decimal      = 45
Hexadecimal  = 0x0000002D
```

The expected result is:

```text
x10 = 45
```

![Final Result Verification](screenshots/final_result.png)

---

## 19. Complete Processor Visualization

The final CPU visualization in Makerchip displays the connected processor components and their relationships.

The visualization helps understand how the individual blocks work together:

- The PC generates the instruction address.
- Instruction memory supplies the instruction.
- The decoder identifies the instruction and extracts its fields.
- The register file supplies the source operands.
- The ALU performs ADD and ADDI operations.
- The write-back logic stores the result.
- Branch logic determines whether the PC should be redirected.

![Final RISC-V CPU Visualization](screenshots/cpu_visualization.png)

---

## 20. Key Learning Outcomes

Through Day 04 of the RISC-V Based MYTH Workshop, I learned:

1. **RISC-V Processor Architecture:** Understood the major functional blocks of a processor and how they communicate.

2. **Program Counter:** Learned how the PC is initialized, incremented and updated during branch execution.

3. **Instruction Fetching:** Understood how instructions are fetched from instruction memory using the PC address.

4. **Instruction Decoding:** Learned how opcode bits identify instruction formats and individual operations.

5. **Immediate Generation:** Understood how immediate values are reconstructed for different RISC-V instruction formats.

6. **Register File:** Learned how source operands are read and how results are written into destination registers.

7. **ALU Operations:** Implemented ADD and ADDI arithmetic operations.

8. **Branch Logic:** Understood how conditional branch instructions compare register values and change program flow.

9. **TL-Verilog and Makerchip:** Gained practical experience in describing, simulating and visualizing processor hardware using TL-Verilog.

10. **Processor Verification:** Used waveform analysis and pass/fail conditions to verify the final result.

---

## 21. Conclusion

Day 04 focused on building a simple RISC-V processor using TL-Verilog in the Makerchip IDE.

Starting with the Program Counter and instruction fetching, the processor was developed incrementally by implementing instruction decoding, immediate generation, register-file operations, ALU execution, write-back and conditional branching.

The individual blocks were integrated using the MYTH workshop support macros. The Sum of 1 to 9 program was used to test the processor and understand how arithmetic instructions and branch control work together.

Finally, the simulation and verification logic checked the accumulated result of **45 (0x0000002D)** in register `x10`.

This exercise provided practical understanding of the internal working of a simple RISC-V processor and how its datapath and control logic are implemented using TL-Verilog.

---

## Repository Structure

```text
Day-04-Building-RISC-V-Processor/
│
├── README.md
│
└── screenshots/
    ├── riscv_processor_architecture.png
    ├── pc_waveform.png
    ├── instruction_fetch.png
    ├── instruction_format.png
    ├── immediate_generation.png
    ├── instruction_fields_validity.png
    ├── instruction_decode.png
    ├── register_file_read.png
    ├── add_addi.png
    ├── register_file_writeback.png
    ├── branch_feedback.png
    ├── processor_integration.png
    ├── processor_waveform.png
    ├── final_result.png
    └── cpu_visualization.png
```

*Note: Replace the screenshot filenames with the actual names of the images saved in your repository.*
