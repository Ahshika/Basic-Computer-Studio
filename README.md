# Basic Computer Studio

**A Windows desktop IDE for designing your own computer architecture and programming it.**

Define a computer (`.bc`), build it, write assembly programs for it (`.asm`), assemble them into machine code, then run, step, visualize and debug them on the computer you defined. You can also see the hardware itself: the Mano Basic Computer in VHDL drawn as a schematic, with simulated waveforms.

Offline, free, no accounts. Built for the Computer Organization course.

![Stepping through a program](screenshots/01-simulation-step.png)

## Download

**[Download BasicComputerStudio-Setup.exe (v1.2.0)](https://github.com/Ahshika/Basic-Computer-Studio/releases/download/v1.2.0/BasicComputerStudio-Setup.exe)** from the [Releases](https://github.com/Ahshika/Basic-Computer-Studio/releases) page.

- Windows 10 / 11, 64-bit
- Per-user install, no admin rights needed, .NET runtime included
- The installer is about 93 MB because it bundles the HDL tools (GHDL, Yosys, Icarus Verilog)
- Not code-signed yet, so Windows SmartScreen may show a warning: choose **More info → Run anyway**

## Features

- **Computer Definition Language (`.bc`)**: word and address size, memory, registers, memory regions, I/O devices, instruction formats, the fetch cycle and the behavior of every instruction. Nothing about a particular computer is hard-coded in the tool.
- **Two-pass assembler** whose instruction set comes from the computer you defined: labels, `EQU`, `ORG`/`END`, data directives, `INCLUDE`.
- **Simulator and debugger**: run, pause, step, step over, step back, breakpoints, registers, flags, memory view, timeline and I/O console.
- **Tests panel**: write `.bctest` files that check registers and memory after a program runs.
- **Hardware tab**: draw the schematic of the built-in Mano Basic Computer (or your own VHDL / Verilog / SystemVerilog design), double-click a block to open it, and simulate it with waveforms.
- **Templates**: Educational (accumulator machine), Custom (register machine with stack calls and a custom MAC instruction), Empty.
- Dark and light themes, error list, project explorer, `.bcp` file association.

## Screenshots

| | |
|---|---|
| ![Memory view](screenshots/02-memory-view.png) Memory view | ![Light theme](screenshots/03-light-theme.png) Light theme |
| ![Error list](screenshots/04-error-list.png) Error list with coded diagnostics | ![Custom computer](screenshots/05-custom-computer.png) Custom register machine |
| ![Schematic](screenshots/06-hardware-schematic.png) Hardware schematic | ![Waveforms](screenshots/07-hardware-waveforms.png) Simulated waveforms |
| ![Bus system block](screenshots/08-bus-system-block.png) Inside the common bus block | |

## Documentation

| | |
|---|---|
| [User guide](docs/USER_GUIDE.md) | workflow, panels, shortcuts, troubleshooting |
| [Computer definition language](docs/COMPUTER_DEFINITION_LANGUAGE.md) | `.bc` reference |
| [Assembly language](docs/ASSEMBLY_LANGUAGE.md) | `.asm` reference |
| [Machine code format](docs/MACHINE_CODE_FORMAT.md) · [Project format](docs/PROJECT_FORMAT.md) | file formats |
| [Release notes](docs/RELEASE_NOTES.md) | versions and known issues |
| [Third-party notices](docs/THIRD_PARTY_NOTICES.md) | bundled open-source tools and their licenses |

## Built with

C# · .NET 10 · WPF · AvalonEdit · GHDL · Yosys · Icarus Verilog · Inno Setup

Tested with xUnit (196 core tests passing) and FlaUI desktop UI automation (5 UI tests passing), plus a full install, upgrade and uninstall cycle.

## Source code

This repository is a showcase: it contains the documentation and screenshots, and the installer is on the Releases page. The source code is kept private.

---
Ahmed Hassan · [Portfolio](https://ahshika.github.io) · [GitHub](https://github.com/Ahshika)
