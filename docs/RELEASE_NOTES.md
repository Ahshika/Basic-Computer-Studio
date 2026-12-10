# Release notes — Basic Computer Studio 1.1.0 (2026-11-30)

## Added
* **Hardware tab (schematic and waveforms).** BuiltIn mode: the Mano Basic Computer in VHDL runs your assembly
  program; Custom mode: your own VHDL / Verilog / SystemVerilog design, optionally with a program loaded into its
  memory. Clock, reset, memory and stop signal are detected (and editable); inputs are changed from the waveform
  without editing the HDL.
* The built-in computer is made of blocks (memory, common bus, AR, PC, DR, AC, IR, TR, OUTR, INPR, SC, ALU, opcode
  and timing decoders, control unit). Double-click a block to see inside it; ▲ Up returns.
* Readable schematics: one comparator per case for `with … select`, constants next to the pins they feed,
  multiplexer select lines on the bottom edge.
* GHDL 6.1.0, Yosys 0.71 and Icarus Verilog 14 are installed with the IDE (`tools\`, see THIRD_PARTY_NOTICES.md).

## Fixed
* **Security:** the bundled .NET runtime is now 10.0.15 (1.0.0 shipped 10.0.8 with 37 known CVEs).
* Upgrading no longer leaves an old versioned runtime file behind; uninstall removes the empty `.bcp` registry key.

## Known issues
* The top-level schematic uses an automatic layout: feedback wires run below the drawing, and the sheet is not
  arranged like Mano's Fig. 5-4.
* Simulating an HDL design runs its code (like running a program); simulate only designs you trust.
* The installer is about 93 MB because it contains the HDL tools.

# Release notes — Basic Computer Studio 1.0.0 (2026-11-29)

## Included
* Computer Definition Language with registers, register sets, flags, memory regions with permissions, initial
  data, devices, multi-word instruction formats, custom fetch cycles, routines, stages, cycle counts and a safe
  behavior language; compiler with 70+ coded diagnostics.
* Architecture-aware two-pass assembler: labels, EQU, ORG/END/ENTRY, DEC/HEX/BIN/OCT/WORD/RES/STRING(Z), INCLUDE,
  expressions, modifiers, register/signed/relative operands; listing and symbol table.
* BCX executable format with validation and fingerprints; BCM computer model artifact; build manifests.
* Execution engine: run, pause, stop, reset, step, step over, step back, breakpoints (conditional), watches,
  execution history, timeline, input/output devices with input waiting, faults with rollback, speed control,
  execution limits.
* IDE: project system (6 templates, multi-computer projects, export/import), explorer over any folder,
  AvalonEdit editor with highlighting from the built computer, completion, folding, squiggles, find/replace,
  registers, memory, visualization, error list, debug console, integrated tests, Dark/Light themes,
  configurable shortcuts, settings, logging.
* Installer with Start Menu shortcuts, optional desktop icon and `.bcp` association, uninstaller.

## Known issues
* **Security:** the installer bundles .NET runtime 10.0.8, which has known vulnerabilities fixed in 10.0.13.
  Fixed in 1.1.0, which bundles .NET 10.0.15.
* Panels can be resized and hidden but not undocked into floating windows.
* User interface in English only.
* Not code-signed; Windows SmartScreen may warn when running the installer.
