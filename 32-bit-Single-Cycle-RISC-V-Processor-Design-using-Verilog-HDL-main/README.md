# 32-bit Single-Cycle RISC-V (RV32I) Processor Design using Verilog HDL

A modular **32-bit single-cycle RISC-V (RV32I) processor** implemented in **Verilog HDL**, featuring separate datapath and control modules for instruction fetch, decode, execution, memory access, and register write-back. The processor supports a subset of the RV32I instruction set, including arithmetic, logical, immediate, load/store, branch, jump, and upper-immediate instructions, and was functionally validated using **ModelSim** simulation.

---

# Project Overview

This project demonstrates the RTL design and implementation of a **32-bit single-cycle RISC-V processor**, where every instruction completes within a single clock cycle.

The processor is organized using a modular architecture that separates the **control path** from the **datapath**, providing a structured implementation of the instruction execution pipeline. Each module performs a dedicated function including instruction fetch, decoding, immediate generation, ALU execution, memory access, and register write-back.

The project provides practical exposure to processor architecture, RTL design, instruction decoding, datapath design, and functional simulation using Verilog HDL.

---

# Features

- 32-bit Single-Cycle RV32I Processor
- Modular RTL Architecture
- Separate Datapath and Control Unit
- 32 × 32-bit Register File
- Arithmetic Logic Unit (ALU)
- Multi-format Immediate Generator (I, S, B, U and J Types)
- Instruction Fetch Unit with Program Counter
- Instruction Memory and Data Memory
- Branch and Jump Control Logic
- Register Write-back Multiplexer
- Functional Simulation using ModelSim
- Synthesizable Verilog RTL

---

# Processor Architecture

```
                    +----------------------+
                    | Instruction Fetch    |
                    |   Program Counter    |
                    +----------+-----------+
                               |
                               ▼
                    +----------------------+
                    | Instruction Memory   |
                    +----------+-----------+
                               |
                         32-bit Instruction
                               |
                               ▼
                    +----------------------+
                    |    Control Unit      |
                    +----------+-----------+
                               |
                        Control Signals
                               |
                               ▼
                    +----------------------+
                    |      Datapath        |
                    |----------------------|
                    | Register File        |
                    | Immediate Generator  |
                    | ALU                  |
                    | Data Memory          |
                    +----------+-----------+
                               |
                               ▼
                        Register Write-back
```

---

# Supported Instructions

### R-Type

- ADD
- SUB
- SLL
- SLT
- SLTU
- XOR
- SRL
- SRA
- OR
- AND

### I-Type

- ADDI
- SLLI
- SLTI
- SLTIU
- XORI
- SRLI
- SRAI
- ORI
- ANDI

### Memory Instructions

- LW
- SW

### Branch Instructions

- BEQ
- BNE
- BLT
- BGE
- BLTU
- BGEU

### Jump Instructions

- JAL

### Upper Immediate Instructions

- LUI

---

# Module Description

| Module | Description |
|---------|-------------|
| **Instruction Fetch Unit** | Maintains the Program Counter (PC), computes PC+4, and handles branch/jump target selection. |
| **Instruction Memory** | Stores the instruction program and supplies 32-bit instructions to the processor. |
| **Control Unit** | Decodes opcode, funct3, and funct7 fields to generate all processor control signals and ALU control. |
| **Immediate Generator** | Generates sign-extended I, S, B, U, and J-type immediate values from instruction fields. |
| **Register File** | Implements thirty-two 32-bit general-purpose registers with dual-read and single-write ports. |
| **ALU** | Performs arithmetic, logical, comparison, and shift operations required by RV32I instructions. |
| **Data Memory** | Performs load and store operations for memory access instructions. |
| **Datapath** | Integrates the register file, immediate generator, ALU, memory, operand selection, and write-back logic. |
| **Top Module** | Connects all processor modules and coordinates complete instruction execution. |
| **Testbench** | Generates clock and reset signals, executes the processor, and produces simulation waveforms for verification. |

---

# Instruction Execution Flow

1. Fetch the instruction from Instruction Memory using the Program Counter.
2. Decode the instruction and generate the required control signals.
3. Read source operands from the Register File.
4. Generate immediate operands when required.
5. Execute arithmetic, logical, comparison, or address calculations in the ALU.
6. Access Data Memory for load and store instructions.
7. Select the appropriate write-back source (ALU result, memory data, immediate value, or PC+4).
8. Write the result back to the destination register.
9. Update the Program Counter for sequential execution or branch/jump instructions.

---

# Functional Simulation

The processor was functionally validated using **ModelSim**.

Simulation verifies:

- Instruction Fetch
- Program Counter Updates
- Instruction Decoding
- Register Read and Write Operations
- Immediate Generation
- ALU Execution
- Load and Store Operations
- Branch and Jump Execution
- Register Write-back
- Overall Datapath Functionality

---
# Simulation Waveforms

The following waveforms demonstrate the functional execution of the processor in ModelSim. The simulation is divided into three parts, each highlighting different stages of instruction execution and validating the corresponding datapath and control logic.

---

## Waveform 1 – R-Type Instruction Execution

<img width="1424" height="377" alt="Wave Part -1" src="https://github.com/user-attachments/assets/f70f0b1e-ac26-4e4b-9f39-e70b66fa0bc6" />


This waveform captures the execution of register-to-register (R-type) instructions immediately after reset.

- Reset is asserted for the initial cycles, keeping the Program Counter (PC) at `0x00000000` while initializing the register file and data memory.
- After reset is released, the PC increments sequentially by **4 bytes** each clock cycle, fetching one instruction at a time.
- The Control Unit decodes R-type instructions and generates the corresponding ALU control signals for arithmetic and logical operations.
- Source operands are read from the Register File, processed by the ALU, and written back to the destination register on the next rising clock edge.
- Since R-type instructions do not use immediate values or data memory, the **Immediate Generator**, **Memory Write**, **Branch**, and **Jump** signals remain inactive throughout this window.

**Key Instructions Demonstrated**

- ADD
- SLL
- XOR
- SRL
- AND
- OR

---

## Waveform 2 – I-Type, Load and Store Instructions

<img width="1416" height="385" alt="Wave Part - 2" src="https://github.com/user-attachments/assets/2d6fee4c-d71f-42db-addb-2cbe7818dcd8" />


This waveform demonstrates immediate-based ALU operations together with memory access instructions.

- The Immediate Generator produces sign-extended operands used by I-type instructions such as **ADDI**, **SLLI**, **SLTI**, **SRLI**, **ORI**, and **ANDI**.
- The ALU uses the immediate value as its second operand, validating the datapath operand-selection logic.
- Load instructions compute an effective memory address using `rs1 + immediate`, read data from memory, and write the loaded value back to the Register File.
- Store instructions calculate the target memory address and assert the **mem_write** signal while disabling register write-back.
- An intentionally invalid opcode is included to demonstrate safe processor behavior, where unsupported instructions are ignored without modifying the architectural state.

**Key Instructions Demonstrated**

- ADDI
- SLLI
- SLTI
- SRLI
- ORI
- ANDI
- LB
- SW

---

## Waveform 3 – Store, Branch, LUI and JAL Instructions
<img width="1427" height="380" alt="Wave Part - 3" src="https://github.com/user-attachments/assets/1be6c67d-0428-4816-8580-ed0650ed831b" />

This waveform validates the remaining control-flow and upper-immediate instructions supported by the processor.

- The **Store** instruction asserts the memory write signal and writes register data into Data Memory without updating the Register File.
- Branch instructions (**BEQ**, **BNE**, and **BGE**) compare register operands and evaluate branch conditions. In this demonstration, all branch conditions evaluate to false, so the PC continues sequentially.
- The **LUI** instruction writes the generated upper immediate directly into the destination register through the write-back multiplexer.
- The **JAL** instruction simultaneously stores `PC + 4` into the destination register and updates the Program Counter using the generated jump offset.
- After the jump target is reached, the processor fetches from uninitialized instruction memory, resulting in undefined instruction values, which marks the end of the demo program.

**Key Instructions Demonstrated**

- SW
- BEQ
- BNE
- BGE
- LUI
- JAL

---

## Simulation Summary

The complete simulation verifies the functional correctness of the implemented single-cycle RV32I processor, including:

- Instruction Fetch and Program Counter update
- Instruction decoding and control signal generation
- Register File read and write operations
- Immediate generation for multiple instruction formats
- ALU arithmetic, logical, comparison, and shift operations
- Load and Store memory transactions
- Branch and Jump control flow
- Register write-back from ALU, Data Memory, Immediate Generator, and `PC + 4`
- Modular datapath integration and single-cycle instruction execution
# Tools Used

- Verilog HDL
- ModelSim
- GitHub

---

# Learning Outcomes

This project strengthened practical understanding of:

- RTL Design using Verilog HDL
- Computer Architecture
- RISC-V (RV32I) Instruction Set Architecture
- Processor Datapath Design
- Control Unit Design
- Instruction Decoding
- Register File Design
- ALU Design
- Memory Interface Design
- Functional Simulation and Debugging
- Modular Hardware Design
---

# Author

**Avinash Tanti**

M.Tech, Communication Engineering & Networks  
National Institute of Technology Karnataka (NITK), Surathkal

---

# License

This project is intended for educational and learning purposes.
