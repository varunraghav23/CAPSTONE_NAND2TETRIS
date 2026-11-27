# Nand2Tetris Capstone Project

## 🖥️ Hack Computer System & Assembler

This repository contains my **Nand2Tetris Capstone Project**, based on the **Hack Computer Architecture** from *The Elements of Computing Systems*.

The project implements the major hardware components of the Hack computer using **HDL** and includes a **Python-based Hack assembler** that converts Hack assembly language (`.asm`) into 16-bit machine code (`.hack`).

---

## 📌 Project Overview

The project is divided into two major parts:

### Part A — Hardware Implementation

The Hack computer hardware is implemented using HDL:

- `CPU.hdl` — Hack Central Processing Unit
- `Memory.hdl` — Main memory and memory-mapped I/O
- `Computer.hdl` — Complete Hack computer integration

### Part B — Software / Assembler Implementation

A Python assembler is included to translate Hack assembly programs into machine code:

- `assembler.py` — Two-pass Hack assembler
- `.asm` files — Hack assembly programs
- `.hack` files — Generated 16-bit machine code

---

## 🏗️ Project Architecture

The complete Hack computer is organized as:

```text
                 ┌──────────────────┐
                 │     ROM32K       │
                 │   Instructions   │
                 └────────┬─────────┘
                          │
                          ▼
                 ┌──────────────────┐
                 │       CPU        │
                 │                  │
                 │  A Register      │
                 │  D Register      │
                 │  ALU             │
                 │  Control Logic   │
                 │  Program Counter │
                 └───────┬──────────┘
                         │
              ┌──────────┴──────────┐
              │                     │
              ▼                     ▼
        ┌───────────┐         ┌───────────┐
        │   Memory  │         │    PC     │
        │ RAM/Screen│         │ Next Inst.│
        │ Keyboard  │         └───────────┘
        └───────────┘
```

---

## 🔧 Hardware Components

### CPU

The `CPU.hdl` file implements the Hack CPU.

It handles:

- A-instructions
- C-instructions
- A Register
- D Register
- ALU operations
- Memory read/write control
- Jump conditions
- Program Counter
- Instruction decoding

The CPU receives:

```text
inM
instruction
reset
```

and produces:

```text
outM
writeM
addressM
pc
```

---

### Memory

The `Memory.hdl` implementation integrates:

- `RAM16K`
- `Screen`
- `Keyboard`

The memory system uses address bits to determine whether the operation is accessing RAM, screen memory, or keyboard input.

Conceptually:

```text
                 Memory
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
     RAM16K       Screen      Keyboard
```

---

### Computer

`Computer.hdl` integrates the complete Hack computer using:

- `ROM32K`
- `CPU`
- `Memory`

The basic data flow is:

```text
ROM32K
   │
   ▼
 CPU
   │
   ├──────► Memory
   │
   ◄─────── Memory
   │
   ▼
  PC
   │
   └──────► Next Instruction
```

When the computer is reset, the Program Counter is reset and program execution starts from
