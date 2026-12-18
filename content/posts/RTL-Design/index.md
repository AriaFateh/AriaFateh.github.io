---
title: "Building PARS-16, a 16-Bit Processor"
date: 2026-12-18
draft: false
summary: "I built a single-cycle processor in Digital and wrote a Python assembler for it. Here’s how I connected instruction encoding, datapath design, and testing."
description: "A Computer Architecture project at Sharif University of Technology covering a single-cycle PARS-16 processor, conditional execution, and a custom assembler."
tags: ["Computer Architecture", "Digital Design", "Assembly"]
showTableOfContents: true
featureImage: "ALU.png"
images: ["ALU.png"]
alt: "The PARS-16 arithmetic logic unit schematic in Digital"
imagePosition: "center 34%"
---

For my Computer Architecture course at Sharif University of Technology, I built a 16-bit processor in the Digital logic simulator. The course gave us the PARS-16 instruction set. My job was to turn those rules into a working circuit. I also wrote a Python assembler so I could write a program in assembly, load the resulting machine code into the processor, and check what the circuit actually did with it.

![Full PARS-16 schematic showing the instruction path, control unit, registers, ALU, and memory](Processor1.png "The complete processor in Digital. The diagrams below show the individual blocks and how they connect.")

## Fetching an instruction and choosing the next address

The course specified 16-bit instruction words and an 8-bit program counter (PC), giving the processor 256 instruction addresses. Data memory has its own 16-bit address, so it can take the full output of the arithmetic logic unit (ALU). Keeping instruction ROM and data RAM separate lets a load or store access RAM in the same cycle that the processor fetches the instruction from ROM.

I put the `PC + 1` increment and the branch addition in the PC block. A normal instruction advances to `PC + 1`. A relative branch adds its displacement to that same value. The branch adder only needs eight bits because the destination wraps modulo 256. For a register jump, a multiplexer takes the low eight bits of the register directly. I also brought `PC + 1` out of the block so `JAL` could save the same value in `R7` as the return address. That gave me one place to handle sequential execution, branches, and returns.

![PC subcircuit with an eight-bit register, incrementer, branch adder, and address selectors](PC.png "The PC circuit computes `PC + 1` and uses it for both sequential execution and relative branches.")

## Reading operands and sharing the ALU

The register file has two read ports and one write port. I used a multiplexer for each read port and a demultiplexer to route the write enable to a single register. That lets an instruction read both operands and write its result at the clock edge in the same cycle. The zero register has a concrete payoff. `CMP` can use subtraction, send the result to `R0`, and keep only the flags. A register copy can use addition with `R0`. Both operations use hardware that already exists.

![Register file with eight 16-bit register positions, a write demultiplexer, and two read multiplexers](RegisterFile.png "Two independently selected read outputs let the datapath fetch both operands in one cycle.")

I put addition, subtraction, bitwise operations, and logical shifts behind an output multiplexer. The opcode-derived ALU selection picks the result that goes back into the datapath. The same adder serves register addition, immediate addition, and the base-plus-offset calculation for loads and stores. The instruction format only gives those offsets four bits, so I sign-extended them before passing them to the 16-bit ALU. That made small negative offsets work through the same address path as positive ones.

![ALU with arithmetic, logic, and shift circuits feeding a result multiplexer, plus flag logic](ALU.png "The selected ALU result drives the zero and negative flags. Carry and overflow have their own logic.")

## Making a failed condition leave state alone

PARS-16 puts a two-bit condition field on every instruction. The control logic checks that field against the saved flags. The result matters anywhere an instruction can change state. For a false condition, the PC advances to the following instruction and the circuit suppresses register, memory, and flag writes. That is what makes a conditional store safe to skip and a skipped `JAL` safe for the return address in `R7`.

I kept the flag register separate from the ALU because the ALU’s outputs describe the operation happening right now, while a conditional instruction needs to read a result saved on an earlier clock edge. An eligible ALU instruction updates the flags only when its `S` bit is set and its condition passes. This lets a comparison set the flags and leaves them available to later instructions, even if ordinary arithmetic runs in between. The ISA’s `.LT` condition checks the negative flag alone, so the sign of a subtraction only gives the intended signed comparison when that subtraction fits in 16 bits. The sort tests use inputs in that range.

![Four clocked flag registers for zero, negative, carry, and overflow, with an update enable and reset](FlagRegister.png "The flag register keeps the last enabled result available for subsequent instructions.")

![Opcode decoder and gates that generate operand, write-back, memory, and PC control signals](ControlUnit.png "The control unit decodes the opcode and uses the condition result to gate writes and select the PC path.")

## Following an instruction through the whole circuit

I put the operand choices and the write-back choices at the points where the paths meet. A load illustrates why. The instruction comes out of ROM, the register file supplies the base address, and the ALU adds the sign-extended offset. The write-back multiplexer then selects the RAM word. An ordinary `ADD` uses the same register write port and selects the ALU result. `JAL` selects the saved next address. The register file only needs a destination, a value, and a write enable, regardless of which route produced the value.

![Processor fetch and decode wiring showing the PC, instruction ROM, field splitters, and control unit](Processor2.png "The fetch side. The ROM word splits into the condition, opcode, and operand fields.")

I also needed a way to see the state the program left behind. The register debug selector reuses the second read port while the clock is stopped. A separate address input lets the test read data RAM. Together with the PC, instruction, and flag outputs, those connections let a test check where execution ended and what value the program actually stored.

![Processor execution wiring showing the register file, ALU, data RAM, flags, and write-back multiplexer](Processor3.png "The execution side. The ALU feeds data memory, and write-back selects the value returned to the register file.")

## Writing the assembler

I wrote the assembler in Python because editing raw hex made every program change a potential encoding mistake. An insertion can move a branch target, and a pseudoinstruction can occupy more than one word. My assembler makes one pass to assign word addresses and record labels, then a second pass to encode instructions and resolve branch displacements relative to `PC + 1`. It also checks operand ranges and can emit a ROM image, a Digital test program, or a listing that shows the source beside each machine word.

Pseudoinstructions let me keep the assembly readable and use the same small instruction set in hardware. The assembler turns `CMP R2, R0` into `SUB.S R0, R2, R0`. It turns `HALT` into a branch back to itself, which leaves the processor at a known address for inspection. `LI` can emit one or two instructions for constants it can encode with `MOVI` or `LUI` and a small adjustment. Counting those words in the first pass keeps the labels after them at the right addresses.

These are a few lines from the assembled array-sum program. The branch at address `0x04` encodes an offset of `5` because the destination is `0x0A` and the next address is `0x05`.

| Word address | Assembly | Machine word |
| --- | --- | --- |
| `0x03` | `CMP R2, R0` | `0x0421` |
| `0x04` | `B.EQ done` | `0x7005` |
| `0x0A` | `done: SW R4, 0(R0)` | `0x2600` |
| `0x0B` | `HALT` | `0x33FF` |

## Checking the program against the circuit

The sum program reads eight words from RAM, accumulates the total in `R4`, and writes it to address zero. In one test the stored result is `0x0064`, or 100. I also used bubble sort to exercise repeated loads and stores, comparisons, and branches. The assembler produced 12 words for the sum and 20 for the sort, and both matched the words in the Digital tests. A fresh simulation run passed all 32 cases in the processor file, including the case that checks that a skipped `JAL` preserves `R7`.

Building the assembler and the processor together let me follow a line of assembly all the way through. `B.EQ done` refers to a label in a text file, becomes the word `0x7005`, and takes the branch only if the saved zero flag is set. Once I could check each of those steps, I could see exactly where the software and the circuit agreed.
