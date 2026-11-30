<img width="1907" height="1198" alt="Screenshot 2026-11-30 205749" src="https://github.com/user-attachments/assets/996ed359-700c-47f7-a76a-4d0d9fb7bca5" />
# Day 03 – Digital Logic Design Using TL-Verilog

## Workshop Information

| Detail | Description |
|---|---|
| Workshop | RISC-V Based MYTH Workshop |
| Instructor | Steve Hoover – Founder, Redwood EDA |
| Platform | Makerchip IDE |
| Hardware Description Language | Transaction-Level Verilog (TL-Verilog) |
| Day | 03 |

---

## 1. Overview

Day 03 of the RISC-V Based MYTH Workshop focused on the fundamentals of digital logic design and the implementation of combinational, sequential, and pipelined circuits using Transaction-Level Verilog (TL-Verilog).

The session introduced the Makerchip online IDE, where hardware designs can be written, compiled, simulated, and analyzed using waveforms and automatically generated pipeline diagrams.

The workshop covered the following concepts:

- Fundamental logic gates and Boolean algebra.
- Combinational circuit design.
- Arithmetic circuits and multiplexers.
- Sequential logic and flip-flops.
- Pipeline stages and retiming.
- High-frequency design using pipelining.
- Validity-based pipeline control.
- Clock gating concepts.
- Hierarchical design and hardware replication.

## 2. Digital Logic Fundamentals

Digital circuits operate using binary values, represented by logic 0 and logic 1.

Logic gates are the fundamental building blocks used to construct digital circuits.

### 2.1 Logic Gates and Truth Tables

The seven fundamental logic gates are AND, OR, NOT, NAND, NOR, XOR, and XNOR.

| Gate | Boolean Expression | Function |
|---|---|---|
| AND | A & B | Output is HIGH when both inputs are HIGH |
| OR | A \| B | Output is HIGH when at least one input is HIGH |
| NOT | ~A | Inverts the input |
| NAND | ~(A & B) | Complement of AND |
| NOR | ~(A \| B) | Complement of OR |
| XOR | A ^ B | Output is HIGH when inputs differ |
| XNOR | ~(A ^ B) | Output is HIGH when inputs are equal |

### Combined Truth Table

| A | B | AND | OR | NAND | NOR | XOR | XNOR |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

### 2.2 Boolean Operators in TL-Verilog

| Operation | Operator | Example |
|---|---|---|
| AND | & | `$a & $b` |
| OR | \| | `$a \| $b` |
| NOT | ~ | `~$a` |
| XOR | ^ | `$a ^ $b` |
| XNOR | ~^ | `$a ~^ $b` |
| Logical AND | && | `$a && $b` |
| Logical OR | \|\| | `$a \|\| $b` |
| Logical NOT | ! | `!$a` |
| Equality | == | `$a == $b` |
| Conditional | ?: | `$sel ? $a : $b` |

**Bitwise vs Logical Operations**

- Bitwise operators operate on corresponding bits of vectors.
- Logical operators evaluate expressions as Boolean conditions and return a single Boolean result.

## 3. Combinational Circuit Design

A combinational circuit produces outputs based only on its current input values.

It does not retain previous states and does not require a clock for its logical operation.

Examples include adders, multiplexers, encoders, decoders, and comparators.

### 3.1 Full Adder

A full adder adds three one-bit inputs:

- A – First operand
- B – Second operand
- Cin – Carry input

It generates two outputs:

- Sum
- Carry output (Cout)

**Truth Table**

| A | B | Cin | Sum | Cout |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

**Boolean Equations**

```verilog
Sum  = A ^ B ^ Cin;
Cout = (A & B) | (B & Cin) | (A & Cin);
```

**Multi-bit Ripple Carry Adder**

Multiple full adders can be cascaded to construct a multi-bit ripple-carry adder.

The carry output of one stage becomes the carry input of the next stage.

For example, four cascaded full adders form a 4-bit ripple-carry adder.

### 3.2 Multiplexer (MUX)

A multiplexer is a combinational circuit that selects one input from multiple input signals using a select signal.

A 2:1 MUX consists of:

- Two data inputs.
- One select input.
- One output.

**Truth Table**

| Select (S) | Output |
|---|---|
| 0 | X2 |
| 1 | X1 |

**Boolean Expression**

```verilog
F = (S & X1) | (~S & X2);
```

**TL-Verilog Implementation**

```verilog
$out = $sel ? $in1 : $in2;
```

**Explanation**

- When `$sel = 1`, output receives `$in1`.
- When `$sel = 0`, output receives `$in2`.

Larger multiplexers can be constructed by combining smaller multiplexers.
<img width="1917" height="1198" alt="Screenshot 2026-11-30 151659" src="https://github.com/user-attachments/assets/3e50510b-0628-4de7-bb72-67dfee8b4065" />

---

## 4. Makerchip IDE – Initial Setup

Makerchip is an online hardware design and simulation platform used throughout the workshop.

It provides an integrated environment for:

- Writing TL-Verilog code.
- Compiling hardware descriptions.
- Simulating digital circuits.
- Analyzing waveforms.
- Viewing automatically generated pipeline diagrams.

The initial exercise involved opening Makerchip IDE, executing the provided Pythagoras example, and exploring the editor, waveform viewer, diagram, and compilation log.

### Makerchip Pythagoras Example
<img width="1915" height="1170" alt="Screenshot 2026-11-30 145626" src="https://github.com/user-attachments/assets/cc8085ef-7a7b-450e-834d-67eb0a6f5980" />

*Initial Makerchip environment showing the source code, waveform, pipeline diagram, and compilation log.*

---

## 5. Combinational Logic Implementation in TL-Verilog

### 5.1 Basic Logic Operations

TL-Verilog simplifies signal declaration and connectivity using the `$` prefix.

**Implementation**

```verilog
$out = !$in1;               // NOT
$out = $in1 && $in2;        // Logical AND
$out = $in1 || $in2;        // Logical OR
$out = $in1 ^ $in2;         // XOR
```
<img width="1917" height="1198" alt="Screenshot 2026-11-30 150908" src="https://github.com/user-attachments/assets/bf140379-2a10-4b14-9d13-fa35081cb52c" />
These expressions demonstrate the implementation of basic Boolean operations using TL-Verilog.

### 5.2 Vector Operations

A vector is a collection of multiple bits treated as a single signal.

**Implementation**

```verilog
$out[4:0] = $in1[3:0] + $in2[3:0];
```

**Signal Interpretation**

| Signal | Width | Description |
|---|---|---|
| `$in1[3:0]` | 4 bits | First operand |
| `$in2[3:0]` | 4 bits | Second operand |
| `$out[4:0]` | 5 bits | Addition result |

A 5-bit output is used to accommodate a possible carry generated while adding two 4-bit unsigned operands.
<img width="1917" height="1198" alt="Screenshot 2026-11-30 151301" src="https://github.com/user-attachments/assets/735153f4-50c4-4d15-8da0-c9a94e558612" />
**Observation:** Signal widths determine the range of values that can be represented in digital hardware.

### 5.3 Multiplexer Implementation

```verilog
$out = $sel ? $in1 : $in2;
```

- `$sel = 1`: Output receives `$in1`.
- `$sel = 0`: Output receives `$in2`.

### 5.4 Combinational Calculator

A combinational calculator performs four arithmetic operations:

1. Addition
2. Subtraction
3. Multiplication
4. Division

The operation is selected using a 2-bit opcode.

**TL-Verilog Implementation**

```verilog
|calc
    @1
        $reset = *reset;

        $val1[31:0] = $rand1[3:0];
        $val2[31:0] = $rand2[3:0];
        $op[1:0]    = $rand3[1:0];

        $sum[31:0]  = $val1 + $val2;
        $diff[31:0] = $val1 - $val2;
        $prod[31:0] = $val1 * $val2;

        $qout[31:0] = ($val2 != 0) ?
                       ($val1 / $val2) : 32'hDEAD_BEEF;

        $out[31:0] = ($op[1:0] == 2'b00) ? $sum  :
                     ($op[1:0] == 2'b01) ? $diff :
                     ($op[1:0] == 2'b10) ? $prod :
                                            $qout;
```

**Opcode Mapping**

| Opcode | Operation |
|---|---|
| 00 | Addition |
| 01 | Subtraction |
| 10 | Multiplication |
| 11 | Division |

The division operation includes a zero-divisor check.

**Observation:** Arithmetic operations are computed in parallel, and the opcode-controlled conditional expression selects the required result.

<img width="1917" height="1198" alt="Screenshot 2026-11-30 152906" src="https://github.com/user-attachments/assets/78b49967-bb69-4df0-a241-8c5e49a3197a" />
---

## 6. Sequential Logic

Sequential circuits differ from combinational circuits because their outputs depend on both current inputs and previously stored values.

They use storage elements such as flip-flops to retain state between clock cycles.

### 6.1 Clock and Flip-Flops

**Clock:** A periodic signal used to synchronize sequential operations.

**Flip-Flop:** A storage element that stores one bit of information.

**Reset:** A signal used to initialize a circuit to a known state.

### 6.2 Fibonacci Sequence

The Fibonacci sequence demonstrates sequential data dependencies.

Each new Fibonacci number is generated by adding the two preceding numbers.

**Mathematical Expression**

```text
F(n) = F(n-1) + F(n-2)
```

**TL-Verilog Implementation**

```verilog
$num[31:0] = $reset ? 1 : (>>1$num + >>2$num);
```

**Understanding the Implementation**

| Expression | Description |
|---|---|
| `$num[31:0]` | 32-bit pipeline signal |
| `$reset` | Reset condition |
| `>>1$num` | Value from one cycle earlier |
| `>>2$num` | Value from two cycles earlier |
| `?:` | Conditional selection |

When reset is asserted, the signal is initialized to 1.
Otherwise, the current value is generated by adding the values from the previous two cycles.

<img width="1917" height="1198" alt="Screenshot 2026-11-30 161117" src="https://github.com/user-attachments/assets/391e8280-3e00-4068-9b65-1a8c8b6bb2d6" />
### 6.3 Counter Circuit

A counter is a sequential circuit that increments its stored value on successive clock cycles.

**Implementation**

```verilog
$num[31:0] = $reset ? 0 : (>>1$num + 1);
```

**Operation**

- When reset is asserted, the counter is initialized to zero.
- Otherwise, the previous cycle's value is incremented by one.
- The updated value is retained for the next cycle.
<img width="1917" height="1198" alt="Screenshot 2026-11-30 163212" src="https://github.com/user-attachments/assets/fdfa6194-e137-4f6e-9a7d-43698c21c01c" />

### 6.4 Sequential Calculator

The combinational calculator was modified to introduce sequential behavior.

The first operand is obtained from the previous cycle's output.

```verilog
$val1[31:0] = >>1$out;
$val2[31:0] = $rand2[3:0];
$op[1:0]    = $rand3[1:0];
```

The arithmetic operations remain:

```verilog
$sum[31:0]  = $val1 + $val2;
$diff[31:0] = $val1 - $val2;
$prod[31:0] = $val1 * $val2;
$qout[31:0] = ($val2 != 0) ?
               ($val1 / $val2) : 32'hDEAD_BEEF;
```

**Observation:** The result of one clock cycle can become an input to the next cycle.
<img width="1917" height="1187" alt="Screenshot 2026-11-30 170332" src="https://github.com/user-attachments/assets/522c4ebb-6686-49f7-8823-218b6f272575" />

---

## 7. Pipelined Logic

### 7.1 Introduction to Pipelining

Pipelining is a technique in which a complex operation is divided into multiple smaller stages.

Intermediate results are captured between stages using pipeline registers.

**Benefits**

- Improved operating frequency potential.
- Increased transaction throughput.
- Better hardware utilization.
- Reduced combinational delay per pipeline stage.

### 7.2 Pythagoras Pipeline

The Pythagoras theorem demonstrates multi-stage pipeline implementation.

**Mathematical Expression**

```text
c = sqrt(a² + b²)
```

The calculation is divided into three stages.

| Pipeline Stage | Operation |
|---|---|
| Stage 1 | Calculate a² and b² |
| Stage 2 | Add the squared values |
| Stage 3 | Calculate the square root |

**Pipeline Operation**

- Stage 1 computes the squares of both inputs.
- Stage 2 adds the intermediate results.
- Stage 3 calculates the final square root.
<img width="1908" height="1198" alt="Screenshot 2026-11-30 173129" src="https://github.com/user-attachments/assets/4fd8dd51-aec9-49b5-9521-bcc3b21dfca5" />

### 7.3 Pipeline Retiming

Pipeline retiming involves changing the placement of operations and registers across pipeline stages to modify the timing distribution of a design.

In TL-Verilog, stage assignments are represented using `@` notation.

**Example**

```verilog
@1
    $aa_sq[31:0] = $aa * $aa;
```

The square operation is assigned to stage 1.

Changing stage assignments and adjusting dependent expressions allows operations to be redistributed across stages.

### 7.4 High-Frequency Design Using Pipelining

Consider the complete Pythagoras calculation:

```text
c = sqrt(a² + b²)
```

If all operations are performed in a single clock cycle, the circuit must complete:

1. Squaring the first input.
2. Squaring the second input.
3. Adding the squared values.
4. Computing the square root.

The total combinational delay can become large.

**Pipelined Implementation**

| Stage | Operation |
|---|---|
| 1 | Calculate the squares |
| 2 | Add the squared values |
| 3 | Calculate the square root |

**Example of Pipeline Execution**

| Clock Cycle | Stage 1 | Stage 2 | Stage 3 |
|---|---|---|---|
| 1 | A | - | - |
| 2 | B | A | - |
| 3 | C | B | A |
| 4 | D | C | B |

Different transactions can be processed simultaneously in different stages.

**Important Design Considerations**

- Pipelining can increase maximum operating frequency.
- Throughput improves after the pipeline is filled.
- Latency may increase because results pass through multiple stages.
- Additional pipeline registers introduce area and clock-power overhead.
- The slowest stage determines the achievable clock period.

---

## 8. Pipeline Signals and Identifiers

TL-Verilog uses specific symbols and naming conventions to represent pipeline signals, scopes, and stage relationships.

| Notation | Description |
|---|---|
| `$signal` | Pipeline signal |
| `\|name` | Pipeline scope |
| `/name` | Hierarchical scope |
| `@n` | Pipeline stage |
| `?$valid` | Validity-based conditional scope |
| `*reset` | SystemVerilog interface signal |
| `>>1$signal` | Signal value from one cycle earlier |
| `>>2$signal` | Signal value from two cycles earlier |

The workshop also included a pipeline diagram exercise using the Makerchip environment.

The reproduced diagram contained four unassigned values and six pipeline stages, matching the structure demonstrated during the session.

---

## 9. Integrating Counter and Calculator Pipeline

The earlier counter and calculator examples were extended into a combined pipeline exercise.

This implementation brings together:

- Sequential state.
- Arithmetic operations.
- Pipeline stages.
- Counter logic.
- Signal dependencies.
- Waveform analysis.

The objective was to understand how multiple logic operations can be organized within a pipelined design.
<img width="1917" height="1198" alt="Screenshot 2026-11-30 181708" src="https://github.com/user-attachments/assets/9cdddcf1-c7d8-4c9b-9830-2787a7600cde" />

---

## 10. Two-Cycle Calculator

For high-frequency designs, it may be beneficial to distribute calculator operations across multiple stages.

In this exercise, the calculator is divided into two stages.

**Stage 1**

- Obtain the operands.
- Perform addition.
- Perform subtraction.
- Perform multiplication.
- Perform division.

**Stage 2**

- Select the required arithmetic result based on the opcode.
- Generate the final output.

**TL-Verilog Implementation**

```verilog
|calc
    @1
        $reset = *reset;

        $val1[31:0] = >>2$out;
        $val2[31:0] = $rand2[3:0];
        $op[1:0]    = $rand3[1:0];

        $sum[31:0]  = $val1 + $val2;
        $diff[31:0] = $val1 - $val2;
        $prod[31:0] = $val1 * $val2;
        $qout[31:0] = ($val2 != 0) ?
                       ($val1 / $val2) : 32'hDEAD_BEEF;

        $valid = $reset ? 0 : (1'b1 + >>1$valid);

    @2
        $cal[31:0] = ($op[1:0] == 2'b00) ? $sum  :
                     ($op[1:0] == 2'b01) ? $diff :
                     ($op[1:0] == 2'b10) ? $prod :
                                            $qout;

        $out = (!$valid || $reset) ? 32'b0 : $cal;
```

The arithmetic operations are described in stage 1, while result selection and output generation are described in stage 2.
<img width="1917" height="1198" alt="Screenshot 2026-11-30 190046" src="https://github.com/user-attachments/assets/c8059e82-edde-49ee-a1dc-40fdad5fab5c" />
---

## 11. Validity in TL-Verilog

Validity indicates whether a particular pipeline transaction contains meaningful data.

Unlike conventional RTL, TL-Verilog provides a dedicated validity-based conditional scope.

**Syntax**

```verilog
?$valid
    @1
        // Logic for valid transactions
```

When `$valid` is asserted, the logic inside the scope is considered active for a valid transaction.

### 11.1 Advantages of Validity

- Identifies meaningful transactions.
- Simplifies pipeline control.
- Improves design readability.
- Helps avoid treating invalid data as meaningful results.
- Supports optimization by identifying unnecessary computations.

### 11.2 Validity and Clock Gating

Clock gating is a low-power design technique used to reduce unnecessary clock switching activity.

**Relationship with Validity**

Validity information can help identify when pipeline data needs to be processed or captured.

This information can be used as part of the control conditions for clock gating and other power optimizations.

**Important Distinction**

- Validity identifies whether a transaction contains meaningful data.
- Clock gating controls whether the clock is delivered to a sequential element or group of elements.
- Validity does not automatically imply that the clock is gated.

---

## 12. Pythagoras Pipeline with Validity

The Pythagoras pipeline was extended by introducing a validity condition.

This exercise combines pipeline stages, reset handling, validity, and accumulation of results.

### 12.1 TL-Verilog Version Declaration

```verilog
\m5_TLV_version 1d: tl-x.org
```

Specifies the TL-Verilog version information used by Makerchip.

### 12.2 SystemVerilog Section

```verilog
\SV
    `include "sqrt32.v";
    m4_include_lib(https://raw.githubusercontent.com/stevehoover/makerchip_examples/refs/heads/master/pythagoras_viz.tlv)

    m5_makerchip_module
```

The `\SV` section allows conventional SystemVerilog declarations, module infrastructure, and external includes to be used alongside TL-Verilog.

### 12.3 Reset Signal Mapping

```verilog
$reset = *reset;
```

- `$reset` is a TL-Verilog pipeline signal.
- `*reset` refers to the reset signal provided through the SystemVerilog interface.

### 12.4 Pythagoras Pipeline Implementation

```verilog
\TLV
|calc
    ?$valid
        @1
            $aa_sq[7:0] = $aa[3:0] ** 2;
            $bb_sq[7:0] = $bb[3:0] ** 2;

        @2
            $cc_sq[8:0] = $aa_sq + $bb_sq;

        @3
            $cc[4:0] = sqrt($cc_sq);

        @4
            $tot_dist[63:0] = $reset ? '0 :
                              $valid ? >>1$tot_dist + $cc :
                                       $RETAIN;
```

**Pipeline Stages**

| Stage | Operation |
|---|---|
| @1 | Calculate squares of the two inputs |
| @2 | Add the squared values |
| @3 | Calculate the square root |
| @4 | Accumulate the total distance |
<img width="1917" height="1187" alt="Screenshot 2026-11-30 203053" src="https://github.com/user-attachments/assets/362a175d-dad2-44fd-8afd-8d285f8a0992" />

### 12.5 Visualization and Logging

```verilog
m5+pythagorean_viz_and_log(1)
```

This macro invokes the Pythagoras visualization and logging functionality included through the external library.

---

## 13. Two-Cycle Calculator with Validity

The two-cycle calculator was further extended using validity-based pipeline control.

The objective is to ensure that the output is treated as meaningful only when the corresponding transaction has progressed through the pipeline.

This exercise demonstrates the combination of:

- Two-stage calculator architecture.
- Arithmetic result generation.
- Opcode-based result selection.
- Validity propagation.
- Reset handling.
- Pipeline output control.

The validity signal distinguishes valid transactions from inactive pipeline cycles.
<img width="1912" height="1190" alt="Screenshot 2026-11-30 203924" src="https://github.com/user-attachments/assets/e8f3f0a3-0892-4446-947d-371c527fb19d" />

---

## 14. Makerchip Visualization – VIZ Tab

Makerchip provides multiple views for understanding a hardware design.

The NAV-TLV diagram is generated automatically based on pipeline scopes, stage assignments, and signal dependencies.

The VIZ tab provides a separate graphical visualization of the design.

### 14.1 The \viz_js Block

`\viz_js` is a JavaScript-based visualization block that uses the Fabric.js drawing library.

It allows the designer to create graphical representations of hardware simulation.

### 14.2 Components of a Visualization Block

| Component | Purpose |
|---|---|
| box | Defines the visualization area and appearance |
| init() | Initializes graphical objects |
| render() | Updates graphical objects during simulation |
| where | Defines the position of the visualization relative to its parent |

### 14.3 Accessing Signal Values

```javascript
'$out'.asInt()       // Read signal as an integer
'$valid'.asBool()    // Read signal as a Boolean
'$out'.asHexStr()    // Read signal as hexadecimal
```

Signals from previous stages can also be accessed using stage references.

```javascript
'>>1$out'
```

### 14.4 Calculator Visualization Example

```javascript
\viz_js
    box: {width: 260, height: 110, fill: "#fcf5ee", stroke: "gray"},
    init() {
        return {
            txt: new fabric.Text("", {
                left: 10,
                top: 10,
                fontSize: 16,
                fontFamily: "Courier New",
            })
        }
    },
    render() {
        this.obj.txt.set({text:
            "val1: " + '$val1'.asInt() + "\n" +
            "val2: " + '$val2'.asInt() + "\n" +
            "op:   " + '$op'.asInt() + "\n" +
            "out:  " + '$out'.asInt()
        })
        return []
    },
```

### 14.5 Steps to Enable Visualization

1. Complete the TL-Verilog implementation.
2. Compile the design and verify that the log does not contain errors.
3. Add the `\viz_js` block at the appropriate scope and indentation.
4. Compile the design again.
5. Open the VIZ tab.
6. Step through the simulation and observe the changing signal values.

**Common Issue:** If the VIZ tab displays "This model has no visualization", check whether the design contains a valid `\viz_js` block.

---

## 15. Hierarchical Design in TL-Verilog

Hierarchy is used to organize a complex hardware design into smaller, logically related sections.

It allows repeated hardware structures to be represented efficiently without duplicating the same implementation.

### 15.1 Scope Types

| Notation | Description | Purpose |
|---|---|---|
| `\|name` | Pipeline scope | Defines a pipeline |
| `/name` | Hierarchical scope | Groups and organizes hardware |
| `@n` | Pipeline stage | Specifies the timing stage |

### 15.2 Example – Distance Calculation

Consider the calculation of the distance from the origin using the Pythagoras theorem.

```text
Distance = sqrt(x² + y²)
```

**TL-Verilog Implementation**

```verilog
\TLV
    |calc
        /coord[1:0]
            @1
                $sq[9:0] = $value[3:0] ** 2;

        @2
            $cc_sq[10:0] = /coord[0]$sq + /coord[1]$sq;

        @3
            $cc[4:0] = sqrt($cc_sq);
```

### 15.3 Understanding Hierarchical Replication

```verilog
/coord[1:0]
```

This creates two instances:

```text
/coord[0]
/coord[1]
```

Each instance contains its own `$value` and `$sq` signals and performs the same squaring operation independently.

This is conceptually similar to an array of module instances or a Verilog generate construct.

### 15.4 Accessing Signals Across Hierarchical Scopes

Within a hierarchical scope, signals can be referenced directly.

```verilog
$sq
```

To access a signal from another scope, the hierarchical path is used.

```verilog
/coord[0]$sq
/coord[1]$sq
```
<img width="1907" height="1198" alt="Screenshot 2026-11-30 205749" src="https://github.com/user-attachments/assets/27c3f5b8-efb2-401c-9a1f-02c5bc786af1" />

### 15.5 Benefits of Hierarchical Design

- Reduces repetitive code.
- Supports scalable hardware replication.
- Organizes related signals into logical groups.
- Simplifies complex design structures.
- Improves code readability and maintainability.

---

## 16. Key Takeaways

| Area | Concepts Learned |
|---|---|
| Digital Logic | Logic gates, truth tables, Boolean operators |
| Combinational Logic | Full adders, multiplexers, vector operations |
| Arithmetic Design | Addition, subtraction, multiplication, division |
| Sequential Logic | Clock, flip-flops, reset, feedback |
| Sequential Examples | Fibonacci sequence and counters |
| Pipelining | Pipeline stages, registers, retiming |
| Performance | Throughput, latency and clock frequency |
| Pipeline Control | Validity and transaction management |
| Power Optimization | Clock gating concepts |
| Visualization | Waveforms, NAV-TLV and VIZ |
| Hierarchical Design | Scope creation and hardware replication |

## 17. Learning Outcomes

By completing Day 03, I gained an understanding of:

- Fundamental logic gates and Boolean expressions.
- Combinational circuit design.
- Full adders and ripple-carry adders.
- Multiplexer operation and conditional selection.
- Signal widths and vector operations.
- Sequential logic, flip-flops, and counters.
- Fibonacci sequence generation.
- Pipeline stages, latency, and throughput.
- Pipeline retiming and high-frequency design.
- Validity-based pipeline control.
- Clock gating concepts.
- Hierarchical design and hardware replication.
- Makerchip visualization using NAV-TLV and VIZ.

## 18. Conclusion

Day 03 provided practical exposure to digital hardware design using TL-Verilog and Makerchip IDE.

Starting from fundamental logic gates, the workshop progressively introduced combinational circuits, sequential behavior, pipelined computation, validity-based control, and hierarchical hardware organization.

An important takeaway was understanding how TL-Verilog simplifies pipeline description by allowing operations to be assigned directly to stages, reducing the need for manually connecting intermediate registers.

The concepts covered in this session establish the foundation for understanding datapath construction, control logic, and pipeline organization in a RISC-V processor.

---

## 19. Tools and References

| Resource | Link |
|---|---|
| Makerchip IDE | https://makerchip.com/ |
| Redwood EDA | https://www.redwoodeda.com/ |
| RISC-V International | https://riscv.org/ |
| TL-Verilog | https://www.tl-x.org/ |

**Workshop:** RISC-V Based MYTH Workshop

**Day 03 – Completed: Digital Logic Design Using TL-Verilog**
