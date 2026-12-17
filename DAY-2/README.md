# Day 2 – Understanding ABI and the Fundamentals of Verification

## Overview

Day 2 covered the Application Binary Interface (ABI), RISC-V register conventions, memory organization, instruction formats, and communication between C programs and assembly routines. Practical exercises were performed using the RISC-V GNU toolchain and Spike simulator within GitHub Codespaces.

## Table of Contents

- [1. Application Binary Interface](#1-application-binary-interface)
- [2. Practical Implementation Using ABI Function Calls](#2-practical-implementation-using-abi-function-calls)
- [3. Introduction to Basic Verification](#3-introduction-to-basic-verification)
- [Tools Used](#tools-used)
- [Learning Outcomes](#learning-outcomes)

---

## 1. Application Binary Interface

### 1.1 Understanding API, ABI and ISA

The Application Binary Interface (ABI) establishes rules that enable independently compiled software components to work together. It defines how functions exchange arguments, return results, use registers, manage the stack, and represent data.

The API, ABI, ISA and RTL represent different levels of interaction between software and hardware.

| Abstraction | Purpose |
|---|---|
| API | Provides a source-level interface for accessing functions and libraries |
| ABI | Defines binary-level rules that allow compiled programs to interact |
| ISA | Specifies processor instructions and the architectural state visible to software |
| RTL | Describes hardware behavior through register transfers and digital logic |

An operating system can also provide a system-call ABI through which applications request kernel services. This is different from the normal function calling convention.

The ISA describes the operations supported by a processor, whereas the ABI establishes common rules for using those operations when developing software.

### 1.2 Memory Organization and Register Structure

The RV64I architecture contains 32 general-purpose integer registers, numbered from `x0` to `x31`. Each register has a width of 64 bits, represented by XLEN = 64.

Register `x0` is permanently set to zero. The processor uses load and store instructions to transfer information between memory and registers.

| Data unit | Bits | Bytes |
|---|---:|---:|
| Byte | 8 | 1 |
| Halfword | 16 | 2 |
| Word | 32 | 4 |
| Doubleword | 64 | 8 |

RISC-V uses byte-addressable memory. Every memory byte has its own address, and larger data values occupy multiple consecutive addresses.

The following instruction demonstrates loading a 64-bit value from memory:

```assembly
ld x8, 16(x23)
```

The instruction components are:

- `x8` – Destination register (`rd`).
- `x23` – Base address register (`rs1`).
- `16` – Signed offset measured in bytes.
- `ld` – Loads a 64-bit doubleword from memory.

For example, if `x23 = 0`, the calculated memory address is 16. The processor reads eight consecutive bytes, from address 16 through address 23.

In a little-endian system, the byte stored at the lowest memory address represents the least significant eight bits of the loaded value.

For an array containing 64-bit elements, the address of an element at index `i` is calculated as:

```text
Address = Base Address + 8 * i
```

Therefore, an offset of 16 bytes accesses the third element when array indexing begins at zero. The zero address used in this example is only illustrative; real programs must access valid memory locations.

### 1.3 Load, Add and Store Operations

RISC-V follows a load-store architecture. Arithmetic operations are performed using register values, while memory is accessed explicitly through load and store instructions.

Consider the following instruction sequence:

```assembly
ld  x8, 16(x23)
add x8, x24, x8
sd  x8, 8(x23)
```

The operations take place in the following order:

1. The `ld` instruction retrieves a 64-bit value from memory.
2. The `add` instruction adds the loaded value to the contents of `x24`.
3. The `sd` instruction writes the resulting value into memory at the address represented by `x23 + 8`.

| Instruction | Format | Operation |
|---|---|---|
| `ld` | I-type | Reads a 64-bit value from memory |
| `add` | R-type | Adds two register values modulo 2^64 |
| `sd` | S-type | Writes a 64-bit register value into memory |

#### Instruction Encoding

The base RV64I instructions discussed here use a 32-bit instruction encoding, even though the processor's integer registers are 64 bits wide.

The instruction formats contain different fields depending on the operation being performed.

| Format | Bits 31–25 | Bits 24–20 | Bits 19–15 | Bits 14–12 | Bits 11–7 | Bits 6–0 |
|---|---|---|---|---|---|---|
| R-type | funct7 | rs2 | rs1 | funct3 | rd | opcode |
| I-type | imm[11:5] | imm[4:0] | rs1 | funct3 | rd | opcode |
| S-type | imm[11:5] | rs2 | rs1 | funct3 | imm[4:0] | opcode |

- I-type instructions contain a 12-bit immediate value used by operations such as loads.
- R-type instructions use two source registers and a destination register for arithmetic operations.
- S-type instructions use two source registers and a split immediate field for store operations.

The opcode and function fields identify the instruction and help the processor decoder generate the required control signals.

| Instruction | Opcode | funct3 | funct7 (where applicable) |
|---|---|---|---|
| `ld` | `0000011` | `011` | — |
| `add` | `0110011` | `000` | `0000000` |
| `sd` | `0100011` | `011` | — |

The processor uses these fields to determine register-file operations, immediate generation, ALU functionality and memory access.

### 1.4 RISC-V ABI Register Mapping

The RISC-V ABI assigns standard names to the 32 architectural registers. These names describe their conventional roles and do not represent additional physical registers.

| Registers | ABI names | Usage | Preserved across calls? |
|---|---|---|---|
| x0 | zero | Constant zero | Immutable |
| x1 | ra | Return address | No |
| x2 | sp | Stack pointer | Yes |
| x3 | gp | Global pointer | Fixed / unallocatable |
| x4 | tp | Thread pointer | Fixed / unallocatable |
| x5–x7 | t0–t2 | Temporary registers | No |
| x8 | s0/fp | Saved register / optional frame pointer | Yes |
| x9 | s1 | Saved register | Yes |
| x10–x11 | a0–a1 | Function arguments and return values | No |
| x12–x17 | a2–a7 | Function arguments | No |
| x18–x27 | s2–s11 | Saved registers | Yes |
| x28–x31 | t3–t6 | Temporary registers | No |

**Important technical clarification:** Registers `t3` through `t6` are caller-saved temporary registers, not callee-saved registers.

The calling convention separates registers into two main groups:

- **Caller-saved registers:** A called function can modify these registers. The calling function must save any values that it needs after the function returns.
- **Callee-saved registers:** If a function modifies these registers, it must restore their original values before returning.

Under the standard LP64 calling convention, the stack pointer must be aligned to a 16-byte boundary when a procedure is entered and must remain aligned during execution.

---

## 2. Practical Implementation Using ABI Function Calls

### 2.1 Implementing a Summation Algorithm Using Assembly

The practical session introduced the use of assembly language for performing calculations inside a C application.

The objective was to calculate the sum of natural numbers starting from 1 and ending at 9.

The mathematical expression is:

$$
S = \sum_{i=1}^{9} i = \frac{9(9+1)}{2} = 45
$$

A loop-based approach can perform this calculation by following these steps:

1. Initialize an accumulator with zero.
2. Set the counter to the first natural number.
3. Add the current counter value to the accumulator.
4. Increment the counter.
5. Continue until all numbers from 1 to 9 have been processed.
6. Return or display the final sum.

This explains the algorithm conceptually. The exact assembly implementation is not visible in the available lab screenshot.

### 2.2 Connecting C Programs with Assembly Functions

C and assembly can be combined within a single application. The C program handles the main application logic, while an assembly routine performs the required low-level operations.

The RISC-V integer calling convention uses the following registers:

- `a0`–`a7`: Used to pass up to eight integer arguments.
- `a0`: Normally contains a single integer return value.
- `ra`: Holds the return address during a conventional function call.

The interaction between the C application and the assembly function can be represented as:

```text
Main C program
       |
       | Arguments in a0, a1, ...
       v
Assembly function
       |
       | Result in a0
       v
Main C program
```

For successful integration, the function declaration in C must match the assembly function's symbol name and calling convention.

The assembly function must also follow the ABI rules, including preserving callee-saved registers and restoring the stack pointer if it creates a stack frame.

The practical experiment used two source files:

| File | Purpose |
|---|---|
| `1to9_custom.c` | Contains the main C application |
| `load.S` | Contains the assembly routine linked with the C program |

The `.S` file extension indicates assembly source that is processed by the C preprocessor before being assembled.

### 2.3 Cross-Compilation, Linking and Spike Simulation

The practical session used the following command to compile and link the C and assembly files:

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.S
```

The command options are explained below:

| Option | Purpose |
|---|---|
| `riscv64-unknown-elf-gcc` | RISC-V GNU cross-compiler driver |
| `-Ofast` | Enables aggressive compiler optimizations |
| `-mabi=lp64` | Selects the LP64 integer ABI |
| `-march=rv64i` | Specifies the RV64I base integer instruction set |
| `-o 1to9_custom.o` | Specifies the output filename |

The compiler driver processes the C source, assembles the assembly source and links the generated object files with the required runtime components.

Although the output filename ends in `.o`, it is a linked executable because the `-c` option was not used.

#### Running the Program Using Spike

After compilation, the executable was run using the Spike RISC-V ISA simulator.

```bash
spike pk 1to9_custom.o
```

#### Observed Output

```text
bbl loader
Sum of number from 1 to 9 is 45
```

The program produced the expected result of 45.

This confirms that the C and assembly application executed successfully for the tested input.

#### Inspecting the Executable Using Objdump

The generated executable can be examined using the RISC-V disassembler:

```bash
riscv64-unknown-elf-objdump -d 1to9_custom.o | less
```

This command performs the following operations:

- `riscv64-unknown-elf-objdump` – Starts the RISC-V executable inspection tool.
- `-d` – Disassembles executable sections.
- `1to9_custom.o` – Specifies the generated executable.
- `| less` – Displays the output in a scrollable terminal view.

Disassembly is useful for studying function calls, register usage, arithmetic operations, branch instructions and return operations.

The available screenshot confirms that the disassembly command was executed, but does not display the complete instruction listing. Therefore, no particular instruction sequence or register trace is claimed as an observed result of this experiment.

---

## 3. Introduction to Basic Verification

### 3.1 Functional Verification at the ISA Level

The Spike simulation performed during the practical session provides an initial functional check of the compiled RISC-V application.

The overall execution process can be represented as:

```text
C and assembly source files
          |
          v
RISC-V compilation and linking
          |
          v
RISC-V ELF executable
          |
          v
Spike functional simulation
          |
          v
Compare actual output with expected output
```

The test result is summarized below:

| Test | Expected output | Observed output | Result |
|---|---:|---:|---|
| Sum from 1 to 9 | 45 | 45 | Pass |

The matching output demonstrates correct execution for this particular test case.

However, a single successful test does not establish complete verification of the application or processor.

### 3.2 Connection Between ISA Simulation and RTL Verification

Spike is an instruction set simulator that models the architectural behavior of RISC-V instructions.

RTL simulation is different because it evaluates a particular hardware design. It examines clock-driven state changes, datapath operations, control logic and other implementation-specific behavior.

A processor verification environment can use an ISA simulator as a reference model. The same program can be executed on both the reference model and the RTL processor, and their architectural results can be compared.

Such comparisons may include:

- Register updates.
- Memory read and write operations.
- Program counter changes.
- Instruction execution results.

The RTL verification environment must support the executable's instruction set, memory map and runtime requirements.

The main verification levels are:

| Verification level | Purpose |
|---|---|
| ISA simulation | Checks the architectural behavior of instructions and programs |
| RTL simulation | Evaluates the behavior of a specific hardware implementation |
| Gate-level simulation | Checks the synthesized gate-level netlist through simulation |
| Static Timing Analysis | Evaluates timing constraints without requiring functional simulation stimulus |

**Progress status:** The available lab evidence confirms successful C and assembly compilation, linking and Spike simulation. A separate RTL processor verification experiment is not demonstrated by the supplied material and is therefore not marked as completed.

---

## Tools Used

| Tool | Purpose |
|---|---|
| GitHub Codespaces | Provides the Linux-based development environment |
| RISC-V GNU GCC | Compiles C and assembly programs for RISC-V |
| RISC-V GNU Objdump | Converts executable machine instructions into assembly listings |
| Spike | Simulates RISC-V instruction set behavior |
| RISC-V Proxy Kernel (pk) | Provides runtime support for application execution |
| GitHub | Maintains source code and project documentation |

## Learning Outcomes

After completing Day 2, the following concepts and practical skills were covered:

- Learned the differences between API, ABI, ISA and RTL.
- Understood the RV64 integer register organization and memory addressing.
- Studied byte, halfword, word and doubleword data sizes.
- Learned base-plus-offset addressing and 64-bit load/store operations.
- Examined RISC-V I-type, R-type and S-type instruction formats.
- Understood ABI register names and their responsibilities.
- Studied function argument passing, return values and caller/callee register preservation.
- Practiced combining C source files with assembly routines.
- Used the RISC-V GNU toolchain to compile and link a mixed-language application.
- Executed the generated program using the Spike simulator.
- Confirmed the expected summation result through functional simulation.
- Understood how ISA-level simulation differs from RTL and gate-level verification.

## Conclusion

Day 2 provided an understanding of how software communicates with processor hardware through the Application Binary Interface. The session covered RISC-V register conventions, memory organization, instruction encoding and function calling rules.

The practical C and assembly integration experiment demonstrated the compilation and linking of multiple source files into a RISC-V executable. Execution through Spike produced the expected summation result of 45.

These concepts establish a foundation for understanding processor architecture, assembly programming, ABI-compliant software development and further RTL verification activities.

## Acknowledgement

This documentation is based on the VSDIAT RISC-V Chip Design Training. The theoretical concepts are associated with the training material provided by VLSI System Design (VSD). The practical experiment was performed in the GitHub Codespaces environment.

---

