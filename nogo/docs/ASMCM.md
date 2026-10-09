# ASMCM Documentation

Complete user and reference manual for **ASMCM** (AssemblyCraft Manager & Environment), the integrated development editor, compiler front-end, and bare-metal Virtual Machine emulator.

## Overview

```markdown
ASMCM is the official environment for writing, compiling, debugging, and executing AssemblyCraft (.asmc) applications and binaries (.asmcx).

System components:
* Integrated Code Editor with AssemblyCraft syntax highlighting and dirty state tracking
* One-click "Run Software" workflow using hidden temporary compilation
* Standalone executable binary compiler (.asmcx generation)
* Bare-Metal Virtual Machine window featuring an interactive VGA display and live CPU state inspector
* Full command-line interface (CLI) support for headless terminal execution

```

## Command-Line Interface (CLI)

Command-line flags and invocation syntax for `asmcm`.

### Flags & Options

```markdown
# Help

> -h, --help

Display command-line arguments and exit.

# Version

> -v, --version

Display the current ASMCM version and exit.

# Compiler Version

> -V, --accversion

Display the underlying AssemblyCraftCompiler (ACC) core version and exit.

# Terminal Mode

> -t, --terminal

Run directly in headless terminal mode without starting the graphical user interface.

```

### Terminal Execution Commands

```markdown
# Compile Source Code

> asmcm -t \<file.asmc\> [output.asmcx]

Compiles `.asmc` source code into a `.asmcx` byte-compiled binary file in terminal mode.

# Run Compiled Binary

> asmcm -t \<binary.asmcx\>

Executes an `.asmcx` binary file directly inside the CLI Virtual Machine.

```

### Graphical Application Invocation

```markdown
# Open Blank Editor

> asmcm

Launches a new ASMCM Code Editor instance.

# Edit Source File

> asmcm \<file.asmc\>

Opens the specified source file in the Code Editor.

# Launch VM directly with Binary

> asmcm \<binary.asmcx\>

Launches the Bare-Metal Virtual Machine Emulator window directly with the compiled binary loaded.

```

## IDE & Code Editor

Features of the ASMCM graphical editor.

### Interface & Controls

```markdown
The code editor provides custom tooling optimized for low-level development:

# Unsaved Changes Tracking

The title bar automatically appends an asterisk (`*`) to the filename whenever changes are made (e.g., `ASMC Editor - main.asmc*`). The asterisk clears upon saving or undoing changes back to the saved state.

# Dual File Format Loading

Using `File -> Open` allows opening both `.asmc` and `.asmcx` files:
* `.asmc`: Loaded into the text editor for modification.
* `.asmcx`: Directly opens a Virtual Machine emulator window to execute the binary.

# Editor Preferences

Customizable via `Settings -> Preferences`:
* Monospaced Font Family Selection
* Font Point Size (Range: 6 - 72)
* Custom Tab Indentation width (1 - 16 spaces)
* Word Wrap toggle
* Line Numbers gutter toggle

```

### Run & Compile Workflows

```markdown
# Run Software (F5)

> F5

Compiles the active editor source code directly into a hidden temporary binary file in the system temp directory and immediately launches the Virtual Machine emulator window.

# Compile Software (Ctrl+B)

> Ctrl+B

Opens a save file dialog to compile the current editor text into a standalone `.asmcx` executable binary.

```

## Bare-Metal VM Emulator

Features of the hardware emulator and inspection interface.

### Display & Peripherals

```markdown
The Virtual Machine emulator window mimics bare-metal x86-style hardware:

* **Hardware Screen Monitor**: Renders 80x25 VGA Text Mode (Mode 0) or 320x200 256-Color Graphics Mode (Mode 1) in real time.
* **Direct Input Hook**: Pressing keys while focused on the display canvas pushes raw ASCII keycodes directly into the hardware keyboard buffer (`0xFF000`).

```

### CPU & Register State Inspector

```markdown
The register table displays real-time CPU states updated every execution cycle:

* `rax` - `r15`: All 16 general-purpose 64-bit registers displayed in Hex (`0x00000000`) and Decimal.
* `IP`: Current Instruction Pointer offset in RAM code space.
* `ZF`: Zero Flag state (`True`/`False`).
* `SF`: Sign Flag state (`True`/`False`).

```

### Control Toolbar

```markdown
# Run

> Run

Starts continuous cycle execution timer (50 cycles per 10ms tick).

# Pause

> Pause

Pauses instruction execution while retaining current RAM and CPU register state.

# Step

> Step

Executes a single instruction cycle and updates the display and register inspector.

# Reset

> Reset

Resets the CPU state, reloads the binary from disk, clears RAM, and re-initializes VGA hardware.

```

## Keyboard Shortcuts

Reference table of standard keybindings available in ASMCM.

### Editor Shortcuts

```markdown
# New Window

> Ctrl+N

Open a new editor window.

# Open File

> Ctrl+O

Open `.asmc` source or `.asmcx` binary file.

# Save File

> Ctrl+S

Save current document to disk.

# Save As

> Ctrl+Shift+S

Save current document with a new filename.

# Run Software

> F5

Compile to temporary file and execute in VM emulator.

# Compile Software

> Ctrl+B

Compile active source code to a designated `.asmcx` binary.

# Exit

> Ctrl+Q

Close active window.

# Zoom In / Out / Reset

> Ctrl+ / Ctrl- / Ctrl+0

Adjust text font scale in the editor viewport.

```