# ASMC System Reference

Bare-metal hardware reference and language specification for AssemblyCraft (ASMC) and the ASMC Virtual Machine.

## Overview

```markdown
AssemblyCraft (ASMC) is a low-level architecture designed for bare-metal execution and operating system development.

System capabilities include:
* 1MB Unified Flat Byte-Addressable Linear RAM
* 16 General-Purpose 64-bit CPU Registers (`rax` - `r15`)
* Dual-Mode Hardware Display (80x25 VGA Text Mode & 320x200 256-Color Graphics Framebuffer)
* Memory-Mapped Hardware I/O (MMIO) for Keyboard, Timer, Display, and Storage
* Sector-based Virtual Hard Disk Controller for direct disk reading
* Stack and Subroutine Management with automated pointer offsets

```

## Memory Layout & MMIO

Physical memory mapping and hardware-controlled MMIO registers.

### Linear RAM Map

```markdown
The Virtual Machine exposes a 1,048,576 byte (1MB) contiguous memory address space:

* `0x00000 - 0x00FFF`: System Stack Space (`rsp` initialized to `0x07FFE`)
* `0x01000 - 0x07FFF`: Data Segment / Allocated Static Variables
* `0x08000 - 0x9FFFF`: Code Segment / Executable Bytecode Buffer
* `0xA0000 - 0xB7FFF`: VRAM Mode 1 Graphics Framebuffer (320x200 8-bit pixels)
* `0xB8000 - 0xBC1FF`: VRAM Mode 0 VGA Text Framebuffer (80x25 character matrix)
* `0xFF000 - 0xFF018`: Memory-Mapped Hardware I/O (MMIO) Registers

```

### MMIO Control Registers

```markdown
Hardware devices are controlled via memory reads and writes to reserved MMIO addresses:

# MMIO_KEYBOARD (0xFF000)

> Read Byte [0xFF000]

Returns the ASCII keycode of the last key pressed.

# MMIO_KEY_STATUS (0xFF001)

> Read/Write Byte [0xFF001]

Holds `1` when a keypress is pending in the buffer. Writing `0` clears the key interrupt state.

# MMIO_TIMER (0xFF004)

> Read Doubleword [0xFF004]

Returns the hardware real-time clock counter in milliseconds.

# MMIO_DISPLAY_MODE (0xFF008)

> Write Byte [0xFF008]

Controls display hardware state:
* `0`: 80x25 VGA Color Text Mode
* `1`: 320x200 256-Color Graphics Mode

# MMIO_DISK_SECTOR (0xFF010)

> Write Doubleword [0xFF010]

Sets the target hard disk sector number to read.

# MMIO_DISK_ADDR (0xFF014)

> Write Doubleword [0xFF014]

Sets the target RAM destination address where disk sector data will be loaded.

# MMIO_DISK_CMD (0xFF018)

> Write Byte [0xFF018]

Triggers disk hardware operations. Writing `1` executes a 512-byte sector fetch into RAM.

```

## CPU Architecture

Register layout and status flag management.

### Register Set

```markdown
16 General-Purpose CPU Registers:

* `rax` (0): Accumulator / Syscall ID / Return Value (`ret`)
* `rbx` (1): General Purpose
* `rcx` (2): Counter / Function Argument 3 (`arg3`)
* `rdx` (3): Data / Function Argument 4 (`arg4`)
* `rsi` (4): Source Index / Function Argument 2 (`arg2`)
* `rdi` (5): Destination Index / Function Argument 1 (`arg1`)
* `rbp` (6): Base Pointer
* `rsp` (7): Stack Pointer (Initialized at `0x07FFE`)
* `r8`  (8): Function Argument 5 (`arg5`)
* `r9`  (9): Function Argument 6 (`arg6`)
* `r10` - `r15` (10-15): General Extended Registers

```

### CPU Status Flags

```markdown
# Zero Flag (ZF)

> ZF

Set to `True` if comparison operands match (`v1 == v2`).

# Sign Flag (SF)

> SF

Set to `True` if first operand is strictly smaller than second operand (`v1 < v2`).

```

## Hardware Peripherals

Interacting directly with display, disk, and input hardware without firmware interrupts.

### VGA Text Mode (Mode 0)

```markdown
VGA Text Mode occupies memory from `0xB8000` to `0xBC1FF`. It represents an 80-column by 25-row grid where each cell occupies 2 bytes:

* Byte 0: ASCII Character Code
* Byte 1: Text Color Attribute (High 4 bits = Background color, Low 4 bits = Foreground color)

```asm
section .text
main:
    ; Draw a green 'A' at top-left corner (0xB8000)
    mov rdi, 0xB8000
    mov rax, 65          ; 'A'
    mov [rdi], rax
    mov rax, 0x0A        ; Light Green text on Black background
    mov [rdi + 1], rax
```

```

### VGA Graphics Framebuffer (Mode 1)

```markdown
To switch to 320x200 256-color graphics mode, write `1` to `MMIO_DISPLAY_MODE` (`0xFF008`). Pixels are written directly to memory starting at address `0xA0000`:

```asm
section .text
main:
    ; Switch to Graphics Mode
    mov rdi, 0xFF008
    mov rax, 1
    mov [rdi], rax

    ; Plot white pixel at coordinates (X=100, Y=50)
    ; Address offset = 0xA0000 + (Y * 320) + X = 0xA0000 + 16000 + 100
    mov rdi, 0xA3E8C
    mov rax, 15          ; White color code
    mov [rdi], rax
```

```

### Hard Disk Controller

```markdown
Read raw 512-byte sectors from storage directly into RAM memory:

```asm
section .text
load_kernel_sector:
    ; Set sector number to read (Sector 1)
    mov rdi, 0xFF010
    mov rax, 1
    mov [rdi], rax

    ; Set destination RAM buffer (0x10000)
    mov rdi, 0xFF014
    mov rax, 0x10000
    mov [rdi], rax

    ; Send Read Command
    mov rdi, 0xFF018
    mov rax, 1
    mov [rdi], rax
```

```

## Instruction Set

Core CPU mnemonics and operational rules.

### Data & Memory

```markdown
# MOV

> mov \<dest\>, \<src\>

Copies source operand or memory contents into destination register.

# PUSH

> push \<src\>

Decrements `rsp` by 4 and writes a 32-bit doubleword to stack RAM.

# POP

> pop \<dest\>

Reads 32-bit value from `rsp` stack address and increments `rsp` by 4.

```

### Control Flow

```markdown
# CALL

> call \<target_label\>

Pushes current instruction pointer onto the stack and jumps to procedure label.

# RET

> ret

Pops instruction pointer address from stack RAM and jumps back.

# CMP

> cmp \<op1\>, \<op2\>

Compares `op1` with `op2` and updates `ZF` and `SF` CPU flags.

# JMP

> jmp \<target_label\>

Unconditional branch to target address label.

# Conditional Jumps

> je, jne, jg, jl, jge, jle \<target_label\>

Branch based on active CPU flags:
* `je`: Jump if Equal (`ZF == True`)
* `jne`: Jump if Not Equal (`ZF == False`)
* `jg`: Jump if Greater (`ZF == False` and `SF == False`)
* `jl`: Jump if Less (`SF == True` and `ZF == False`)
* `jge`: Jump if Greater or Equal (`SF == False`)
* `jle`: Jump if Less or Equal (`SF == True` or `ZF == True`)

```

### ALU Operations

```markdown
# XOR

> xor \<dest\>, \<src\>

Performs bitwise XOR logic (`dest = dest ^ src`).

# ADD

> add \<dest\>, \<src\>

Adds source operand to destination register (`dest = dest + src`).

# SUB

> sub \<dest\>, \<src\>

Subtracts source value from destination register (`dest = dest - src`).

# MUL

> mul \<dest\>, \<src\>

Multiplies destination register by source value (`dest = dest * src`).

# DIV

> div \<dest\>, \<src\>

Divides destination register by source value (`dest = dest // src`).

```

## System Call Interface

Built-in system interrupts invoked via `syscall` based on the value stored in `rax`.

### Interrupt Firmware Table

```markdown
# SYS_HALT (rax = 0)

> mov rax, 0
> syscall

Halts the Virtual Machine execution unit.

# SYS_SERIAL_OUT (rax = 1)

> mov rdi, \<string_addr\>
> mov rax, 1
> syscall

Outputs string at RAM address `rdi` to the VGA text display console.

# SYS_SERIAL_IN (rax = 2)

> mov rax, 2
> syscall

Checks MMIO keyboard buffer and returns character ASCII code into `rax`.

# SYS_GET_TICKS (rax = 3)

> mov rax, 3
> syscall

Reads system uptime millisecond counter into `rax`.

# SYS_CLEAR_SCREEN (rax = 4)

> mov rax, 4
> syscall

Clears VGA text buffer and resets cursor coordinates to `(0, 0)`.

# SYS_VIDEO_WRITE (rax = 5)

> mov rdi, \<string_addr\>
> mov rsi, \<x_coord\>
> mov rdx, \<y_coord\>
> mov rax, 5
> syscall

Writes string at `rdi` directly to VGA Text Mode matrix at `(rsi, rdx)`.

```