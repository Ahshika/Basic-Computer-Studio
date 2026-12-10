# Basic Computer Studio — User Guide

## Installation

Run `BasicComputerStudio-Setup.exe`. By default it installs for the current user (no administrator
rights) into `%LOCALAPPDATA%\Programs\Basic Computer Studio`, adds a Start Menu entry, optionally a
desktop shortcut and a `.bcp` file association. The .NET runtime is included; nothing else is needed and
the application works offline. Uninstall from Windows Settings → Apps or the Start Menu entry.

## First start

The start page offers New Project, Open Project, Open Folder, Open File and recent projects.
Settings are stored in `%APPDATA%\BasicComputerStudio\settings.json`, logs in
`%LOCALAPPDATA%\BasicComputerStudio\Logs` (Tools → Open Logs Folder).

## Creating a project

File → New Project, choose a template, a name and a location (any folder on any drive):

| Template | Contents |
|---|---|
| Educational Basic Computer | 16-bit accumulator computer + Main, Arithmetic, Memory, Branching, Echo programs + tests |
| Minimal Assembly Program | the same computer with one small program |
| Empty Computer | a minimal 8-bit computer to extend |
| Custom Instruction Computer | register machine with regions, 2-word instructions, CALL/RET, custom MAC |
| Multi-Computer Project | both computers, each with its own program |
| Empty Project | standard folders only |

## The workflow

1. **Design the computer** in the `.bc` file (see `COMPUTER_DEFINITION_LANGUAGE.md`).
2. **Build Computer** (Ctrl+Shift+B). Errors appear in the Error List; double-click to jump to the line.
   Success writes `Output/<name>.bcm.json`, an instruction reference and a manifest, and loads the computer.
3. **Write a program** (`.asm`). Completion (Ctrl+Space or while typing) lists the computer's instructions,
   directives, registers and your labels; hover an instruction to see its behavior.
4. **Build Program** (Ctrl+B) assembles the active `.asm` file (or the main program). The Output panel shows
   the listing: machine code, symbol table and memory layout. `Output/<name>.bcx` and `.lst` are written.
5. **Run** (F5) assembles if needed and runs. While paused, F5 continues.
6. **Debug:** Step Into (F11), Step Over (F10, runs a whole `call` instruction), Step Back (Shift+F11),
   Pause (F6), Stop (Shift+F5), Reset (Ctrl+Shift+F5). Toggle breakpoints with F9 or a click in the margin;
   add conditions in the Breakpoints panel (e.g. `AC == 5`).

## Panels

* **Registers** — every register of *your* computer: hex, decimal, signed, binary, previous value; changed
  rows highlighted; filter, sort, group, pin; edit the Hex cell while paused.
* **Memory** — hex/decimal/signed/binary/ASCII, 4/8/16 words per row, byte view (word sizes multiple of 8),
  non-zero rows only, go to address or label, find value, changed words highlighted, PC outlined,
  tooltip with region, disassembly and last writer; double-click to edit while paused.
* **Visualization** — CPU, control unit (stage, signals), registers, ALU, memory, bus and devices drawn from
  the model; highlights what the last instruction read and wrote.
* **Watch** — expressions such as `M[RESULT]`, `AC + 1`, `R[2] == 0`.
* **Breakpoints** — enable/disable, conditions, hit counts, bound address.
* **Output**, **Error List** (filter errors/warnings/messages), **Debug Console** (type `help`),
  **History** (most recent first; details show micro-operations), **Timeline** (state, stages, signals,
  upcoming and previous instructions), **I/O** (type input, see output), **Tests** (results and history).

## Speed and limits

The toolbar slider sets 1 … 10,000 instructions/second or Max. Each run stops after the execution limit
(Settings → Simulation, default 1,000,000); press Run to continue.

## Files and folders

The Project Explorer shows the real folder. Right-click for New File/Folder, Rename (F2), Delete
(Recycle Bin, with confirmation), Cut/Copy/Paste, Copy Path, Reveal in File Explorer, Properties,
Use as Computer, Set as Main Program. Drag items to move them; drop files from Windows Explorer to copy them in.
Open Folder works on any folder; nothing is written into it unless you save or create a project there.
Files changed by other programs are reloaded (or you are asked, if you have unsaved changes).

## Projects

Project → Project Settings: name, version, active computer, main program, program targets
(multi-computer), output/library/test folders, build/simulation options. Breakpoints, watches and open
tabs are remembered. File → Export Project creates a .zip (without build output); Import Project extracts
one safely into an empty folder.

## Tests

`.bctest` files in the project's test folders:

```
test "adds two numbers" {
    program "../Programs/Main.asm";   // or: source "LDA X\nHLT\nX, DEC 5\n";
    input KBD "abc";                  // optional input
    set AC = 5;  set M[0x10] = 3;     // optional initial state
    max 10000;                        // instruction limit
    expect halted;                    // or: expect fault;
    expect M[C] == 60;
    expect output DISPLAY == "OK";
}
```

Run with Ctrl+T. Results show expected vs. actual values; history is kept per project.

## Hardware tab (schematic and waveforms)

The **Hardware (Schematic & Waveforms)** tab next to **Code** runs real hardware descriptions. The HDL tools
(GHDL, Yosys, Icarus Verilog) are installed with the IDE in its `tools` folder; nothing else is needed.

**Modes**
* **BuiltIn** — the complete Mano Basic Computer written in VHDL. Write assembly as usual; **Simulate**
  assembles the active program (or the one chosen with **Program…**), loads it into the computer's memory
  (`u_memory.m`), sets PC to the program's entry point and runs until `S = 0` (HLT) or the cycle limit.
* **Custom** — your own design: **Add HDL Files…** (VHDL `.vhd/.vhdl`, Verilog `.v`, SystemVerilog `.sv`; one
  language per design). The top module is detected (or type it in **Top**). An assembly program is optional; it is
  loaded into the memory chosen in **Memory** (memories inside submodules are listed by path, e.g. `u_cpu.u_ram.m`).

**Signals** — **Detect Signals** suggests the clock, reset (and whether it is active high), memory and stop
signal from names and structure, and asks when more than one fits. All of them can be changed in the toolbar,
together with the number of **Cycles** and the **Stop when** value.

**Schematic** — **Draw Schematic** shows the top level. A design made of submodules shows them as blocks (name
above, type below); **double-click a block** to see inside it and **▲ Up** to go back. Drag to pan, use the mouse
wheel to zoom, **Fit** (or double-click empty space) to fit. After a simulation, wires show their value at the
cursor cycle.

**Waveforms** — inputs first, then outputs. **Double-click an input** at a cycle to change its value from that
cycle on; this changes the stimulus only, never your HDL code. Changes are saved in the project.

Errors in the HDL appear in the Error List with file and line. The tools' full output is in the Output panel.

## Keyboard shortcuts (defaults; change in Settings → Shortcuts)

| Keys | Command | Keys | Command |
|---|---|---|---|
| Ctrl+Shift+N | New Project | F5 | Run / Continue |
| Ctrl+N | New File | F6 | Pause |
| Ctrl+O | Open File | Shift+F5 | Stop |
| Ctrl+Shift+O | Open Folder | Ctrl+Shift+F5 | Reset |
| Ctrl+Alt+O | Open Project | F11 | Step Into |
| Ctrl+S | Save | F10 | Step Over |
| Ctrl+Shift+S | Save As | Shift+F11 | Step Back |
| Ctrl+Alt+S | Save All | F9 | Toggle Breakpoint |
| Ctrl+W | Close File | Ctrl+Shift+B | Build Computer |
| Ctrl+F / Ctrl+H | Find / Replace | Ctrl+B | Build Program |
| Ctrl+G | Go to Line | Ctrl+T | Run All Tests |

## Troubleshooting

| Problem | Solution |
|---|---|
| "built for a different version of computer" (BCX2009) | Build Computer, then Build Program again |
| Program runs forever | Pause (F6) or Stop; it also pauses at the execution limit |
| "Waiting for input on KBD" | Open the I/O panel, type, press Enter or Send |
| Unknown instruction | The program must use the selected computer's instructions (Computer → Instruction Set Reference) |
| Settings damaged | The IDE falls back to defaults and reports it in the status bar |
| Something failed unexpectedly | See Tools → Open Logs Folder |
