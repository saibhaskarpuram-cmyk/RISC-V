# Day 1 – RISC-V ISA Fundamentals and GNU Compiler Toolchain

## Overview

The first day introduced the RISC-V instruction set architecture, the relationship between software and hardware, the GNU compiler toolchain, functional instruction-set simulation, and 64-bit integer formats. The practical exercises were carried out in a preconfigured Linux environment on GitHub Codespaces.

## 1. RISC-V Fundamentals

### 1.1 Instruction Set Architecture (ISA)

RISC-V is an open, modular instruction set architecture (ISA) built around Reduced Instruction Set Computer principles. An ISA specifies the instructions available to software, the programmer-visible registers, and the expected architectural behavior of a processor.

It acts as the interface between software and hardware. It does not prescribe the internal microarchitecture used to implement a processor. The RV64I base integer ISA supports 64-bit integer operations and follows a load-store design.

### 1.2 Relationship between ISA, RTL and physical design

A processor moves through several implementation stages:

1. **ISA specification** – defines the instructions and architectural behavior.
2. **Microarchitecture** – determines how the processor carries out those instructions internally.
3. **RTL design** – describes the hardware behavior using a register-transfer-level language.
4. **Logic synthesis** – converts RTL into a network of logic elements.
5. **Standard-cell mapping** – maps the logic into cells from a technology library.
6. **Physical design** – places the cells and routes the required connections.

RTL expresses register-level hardware behavior. A synthesized netlist represents the circuit as connected logic cells, while the physical layout represents the placement and interconnection of those cells.

The training material used PicoRV32 as an RTL example. PicoRV32 is a 32-bit processor, while the disassembly example discussed in the material is for RV64. They illustrate different abstraction-level concepts; the RV64 executable was not run on PicoRV32. RTL implementation and physical layout were discussed conceptually and were not part of the practical work in this lab.

### 1.3 Software-to-hardware execution path

A typical C program passes through the following toolchain stages:

```text
C source
   ↓
Preprocessor
   ↓
Compiler
   ↓
Assembly source
   ↓
Assembler
   ↓
Object file
   ↓
Linker
   ↓
Executable
```

The compiler translates C code into assembly language. The assembler converts assembly instructions into machine-code representations and creates object files. The linker combines object files and required libraries, resolves symbol references, and produces the final executable.

System software supports applications by providing services such as input/output and memory management.

## 2. RISC-V Software Toolchain Experiments

### 2.1 Native C program – Sum of natural numbers

The first practical exercise was a C program that reads an integer `N` and calculates the sum of all integers from 1 through `N`.

```c
#include <stdio.h>

int main()
{
    int i, sum = 0, n;

    printf("Enter n value : ");
    scanf("%d", &n);

    for (i = 1; i <= n; i++)
        sum = sum + i;

    printf("Sum from 1 to %d is %d \n", n, sum);
    return 0;
}
```

The program was compiled and executed on the host system with:

```bash
gcc sum1ton.c -o sum1ton_result
./sum1ton_result
```

The observed run used `N = 12`:

```text
Enter n value : 12
Sum from 1 to 12 is 78
```

The mathematical result is:

\[
\frac{N(N+1)}{2} = \frac{12 \times 13}{2} = 78
\]

This agrees with the program output. The native compilation command above is reconstructed from a partially obscured screenshot, while the displayed execution result was visible.

### 2.2 Cross-compiling for RISC-V with GCC

A second experiment generated a program for the RISC-V target architecture. This experiment used a fixed input value of `N = 15`.

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
```

The command options are:

| Option | Description |
|---|---|
| `riscv64-unknown-elf-gcc` | GNU compiler configured for a RISC-V ELF target |
| `-Ofast` | Enables aggressive compiler optimizations |
| `-mabi=lp64` | Selects the LP64 ABI and data model |
| `-march=rv64i` | Selects the RV64 base integer instruction set |
| `-o sum1ton.o` | Sets the name of the output file |

Under the LP64 data model, `int` is 32 bits, while `long` and pointers are 64 bits. Although the output file has an `.o` extension, this command creates a linked executable because the `-c` option was not specified.

### 2.3 Running the program with Spike

Spike is a functional RISC-V ISA simulator. The proxy kernel (`pk`) provides the runtime support needed to execute the application.

The program was launched with:

```bash
spike pk sum1ton.o
```

The observed output was:

```text
bbl loader
Sum from 1 to 15 is 120
```

For `N = 15`, the expected result is:

\[
\frac{15 \times 16}{2} = 120
\]

The simulator output matches the calculated result, confirming the program's functional behavior for this input.

### 2.4 Inspecting machine instructions with GNU Objdump

GNU Objdump was used to examine the executable's disassembled instructions:

```bash
riscv64-unknown-elf-objdump -d sum1ton.o | less
```

The `-d` option disassembles executable sections. Piping the output to `less` makes it possible to inspect the listing page by page.

The displayed ELF format, `elf64-littleriscv`, identifies the file as a 64-bit little-endian RISC-V ELF binary.

A portion of the displayed `main` disassembly was:

```asm
100b0: 00021537  lui  a0,0x21
100b4: ff010113  addi sp,sp,-16
100b8: 07800613  li   a2,120
100bc: 00f00593  li   a1,15
100c0: 18050513  addi a0,a0,384
100c4: 00113423  sd   ra,8(sp)
100c8: 340000ef  jal  ra,10408 <printf>
100cc: 00813083  ld   ra,8(sp)
100d0: 00000513  li   a0,0
100d4: 01010113  addi sp,sp,16
100d8: 00008067  ret
```

The instructions shown include:

| Instruction | Meaning |
|---|---|
| `lui` | Loads an upper immediate value |
| `addi` | Adds an immediate value to a register |
| `li` | Pseudo-instruction that loads an immediate |
| `sd` | Stores a doubleword |
| `ld` | Loads a doubleword |
| `jal` | Jumps to an address and saves the return address |
| `ret` | Pseudo-instruction used to return from a function |

The displayed `main` routine loads the values 15 and 120 directly instead of performing a visible summation loop. This is consistent with compile-time constant folding for a calculation whose input is fixed. The exact fixed-input source code cannot be confirmed from the supplied screenshots.

### 2.5 Understanding the LUI instruction

`lui rd, immediate` is a U-type instruction. It places a 20-bit immediate in bits 31 through 12 of the result, sets the lower 12 bits to zero, and sign-extends the result to the register width in RV64.

The U-type instruction fields are:

| Bit positions | Field |
|---|---|
| 31–12 | Immediate value |
| 11–7 | Destination register |
| 6–0 | Opcode (`0110111`) |

The disassembly contained this instruction pair:

```asm
lui  a0,0x21
addi a0,a0,384
```

The `lui` instruction creates the value `0x21000`. The following `addi` adds `384`, which is `0x180` in hexadecimal. The resulting address is `0x21180`, which is used as the format-string address passed to `printf`.

### 2.6 Interactive debugging with Spike

Spike's debug mode was used to step through the program and inspect register contents.

Start the simulator in debug mode:

```bash
spike -d pk sum1ton.o
```

At the Spike prompt, the following commands were used to run up to `main` on hart 0 and inspect selected registers:

```text
until pc 0 100b0
reg 0 a0
reg 0 a1
reg 0 a2
reg 0 sp
```

Pressing Enter at the prompt advances execution one instruction at a time.

The recorded register values were:

| Register | Before stepping | After stepping |
|---|---|---|
| `a0` | `0x1` | `0x21180` |
| `a1` | `0x7f7e9b58` | `0xf` |
| `a2` | `0x0` | `0x78` |
| `sp` | `0x7f7e9b50` | `0x7f7e9b40` |

After the instructions execute, the argument registers contain the format-string address, the value 15, and the result 120. The stack pointer moves down by 16 bytes to reserve space for the stack frame.

This debugging exercise demonstrates architectural instruction execution and register-state changes. Spike is an ISA simulator; it does not model RTL pipeline timing or the timing of physical hardware.

## 3. Integer Number Representation

### 3.1 Data sizes

The common data units used in the RV64 context are:

| Data unit | Size in bits | Size in bytes |
|---|---:|---:|
| Byte | 8 | 1 |
| Halfword | 16 | 2 |
| Word | 32 | 4 |
| Doubleword | 64 | 8 |

In RV64, `XLEN = 64`, which means the integer registers are 64 bits wide.

### 3.2 Unsigned 64-bit values

An unsigned integer represented using `N` bits can hold values from zero through \(2^N - 1\).

For an unsigned 64-bit value, the maximum is:

**18,446,744,073,709,551,615**

Its hexadecimal representation is:

```text
0xFFFFFFFFFFFFFFFF
```

This bit pattern contains 64 binary ones. The decimal value above is the correct maximum unsigned 64-bit value; the decimal example shown in the lecture illustration was not the maximum.

### 3.3 Signed 64-bit values

A signed integer using two's-complement representation has the range:

\[
-2^{N-1} \text{ through } 2^{N-1}-1
\]

For a 64-bit signed integer, the important boundary values are:

| Value | Decimal representation | Hexadecimal representation |
|---|---:|---|
| Maximum signed value | 9223372036854775807 | `0x7FFFFFFFFFFFFFFF` |
| Minimum signed value | -9223372036854775808 | `0x8000000000000000` |
| Negative one | -1 | `0xFFFFFFFFFFFFFFFF` |

Two's complement allows the same binary adder hardware to be used for signed and unsigned addition. The interpretation of the result and the conditions used to identify overflow differ.

### 3.4 Checking 64-bit integer limits

The signed and unsigned limits were checked by compiling the corresponding C programs for RV64 and running them with Spike:

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o unsignedHighest.o unsignedHighest.c
spike pk unsignedHighest.o

riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o signedHighest.o signedHighest.c
spike pk signedHighest.o
```

The reported values were:

| Data type | Limit checked | Observed value |
|---|---|---:|
| `unsigned long long int` | Maximum | 18446744073709551615 |
| `signed long long int` | Maximum | 9223372036854775807 |
| `signed long long int` | Minimum | -9223372036854775808 |

All three observed values agree with the theoretical 64-bit limits. The exact source code for these two test programs was not visible in the supplied material, so it is not reproduced here.

## 4. Tools and Environment

| Tool | Role in the experiments |
|---|---|
| GitHub Codespaces | Provided the Linux development environment |
| GCC | Compiled the native C program |
| RISC-V GNU GCC | Compiled the program for the RISC-V target |
| GNU Objdump | Displayed the executable's machine instructions |
| Spike | Simulated RISC-V architectural behavior and supported debugging |
| Proxy kernel (`pk`) | Supplied application runtime support during Spike execution |
| Vim | Used for editing source files |

## 5. Learning Outcomes

By completing the Day 1 activities, the following concepts and practical skills were covered:

- Learned how the ISA, microarchitecture, RTL, synthesized logic and physical implementation relate to one another.
- Practiced compiling and running a C program natively and for a RISC-V target.
- Used Spike to run a RISC-V executable and check its functional output.
- Examined disassembled machine instructions and considered the effect of compiler optimization.
- Studied U-type instruction encoding and the operation of `lui`.
- Used Spike debug commands to inspect the program counter, argument registers and stack pointer.
- Reviewed signed and unsigned 64-bit integer ranges and verified their boundary values.

## 6. Conclusion

Day 1 provided an introduction to RISC-V and the software toolchain used to build and inspect programs for the architecture. The experiments connected C source code with compiled machine instructions and architectural register behavior. These concepts form a foundation for the next day's topics, which include the ABI, assembly-language function calls and processor verification.

## Acknowledgement

The theoretical concepts and illustrations were based on VLSI System Design (VSD) training material. The practical work was documented through experiments carried out in GitHub Codespaces. Any redistribution of the original lecture illustrations should follow the applicable permissions.

---

[Back to main repository](../README.md)
