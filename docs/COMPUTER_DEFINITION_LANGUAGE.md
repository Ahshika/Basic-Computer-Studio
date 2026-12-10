# Computer Definition Language (.bc)

A `.bc` file describes a complete computer: word and address size, memory, registers, memory
regions, I/O devices, instruction formats, the fetch cycle and every instruction's behavior.
**Build Computer** compiles it into a *computer model* that the assembler and simulator use.
Nothing about any particular computer is built into the tool.

## 1. File structure

```
computer "Name" {
    member;
    member;
    ...
}
```

* Comments: `// line` and `/* block */`.
* Declaration keywords are case-insensitive; names (registers, fields, constants) are case-sensitive.
* Behavior keywords (`let`, `if`, `else`, `halt`, …) are lower case.
* `include "relative/path.bc";` inserts another file's members (no `computer` header in included files).
  Includes are resolved relative to the including file, must stay inside the project folder,
  may be nested 16 deep and may not be circular.

## 2. Numbers and expressions

Numbers: `42`, `0x2A`, `0b101010`, `0o52`, `1_000`, `'A'` (character code).
Operators (C precedence, highest first): unary `- ~ !`; `* / %`; `+ -`; `<< >>` (logical);
`< > <= >=`; `== !=`; `&`; `^`; `|`; `&&`; `||`. Comparisons yield 1 or 0. Values are 64-bit
internally and are masked to the destination width on assignment.

## 3. Settings

| Declaration | Meaning | Required |
|---|---|---|
| `word N;` | bits per memory word (1–32) | yes |
| `address N;` | bits per address (1–32) | yes |
| `memory N;` | number of words; default `2^address`; max 1,048,576 | no |
| `description "text";` | shown in Computer Information | no |
| `const NAME = expr;` | named constant (usable in settings, widths, behavior and assembly) | no |

Memory is **word-addressed**. Endianness does not apply to single words; multi-word instructions
are always stored with the opcode word first (lowest address).

## 4. Registers

```
register NAME : WIDTH [= INITIAL] [role ROLE] [readonly] [description "text"];
flag NAME [= INITIAL] [role ROLE] [description "text"];      // 1-bit register
regset R : 16 { R0, R1, R2, R3 };                             // indexable register set
```

Roles: `pc` (exactly one, required), `ir` (at most one; required when a custom `fetch` exists),
`accumulator`, `address`, `data`, `temp`, `status`, `general`, `io`, `custom`.
`readonly` registers cannot be assigned by behavior code. A register set can be indexed at run
time: `R[rd] = R[rs] + 1;` (an out-of-range index is a fault).

## 5. Memory regions and initial data

```
region code 0x0000 .. 0x0FFF rx;     // r = read, w = write, x = execute
region data 0x1000 .. 0x1FFF rw;
data 0x10 = 1, 2, 3;                 // initial memory contents
```

If **no** region is declared, all memory is readable, writable and executable. If any region is
declared, an access outside all regions is a fault (unmapped), and each access is checked against
the region's permissions (execute is checked at the address of each instruction). Regions may not overlap.

## 6. Devices

```
input  KBD     port 0 char;      // modes: number (default), char, hex
output DISPLAY port 1 char;
```

Behavior uses `in(KBD)`, `ready(KBD)` and `out(DISPLAY, value)`. If `in()` finds no input the
instruction is rolled back and the machine waits; typing input in the I/O panel resumes it.

## 7. Instruction formats

```
format MRI  { I : 1, opcode : 3, addr : 12 }         // fields from most to least significant bit
format LONG { op : 4, rd : 3, pad : 9, addr : 16 }   // 32 bits = two 16-bit words
```

The total width must be a multiple of the word size, up to 4 words.

## 8. Instructions

```
instruction LDA {
    format MRI;
    opcode 2;                      // shorthand for: match opcode = 2;
    match other = 1;               // any number of fixed fields (must be in the first word)
    operand addr : address;        // operands in assembly order
    modifier I : I = 1;            // "LDA X I" sets field I to 1
    cycles 3;                      // default 1
    category transfer;             // free text; "call" enables Step Over
    description "AC <- M[addr]";
    execute { ... }
}
```

Operand kinds: `address` (must be inside memory), `unsigned`, `signed` (two's complement range),
`relative` (assembler stores *target − address of next instruction*), `register SETNAME`
(a register name of that set). `signed` and `relative` fields are sign-extended when read in behavior.

**Decoding.** Each instruction's fixed fields form a mask/value pattern on the first word. Patterns
with the same number of fixed bits must not overlap (error BCD0411); when one pattern is more
specific than another, the more specific one wins (info BCD0412). Words matching no pattern are
an *illegal instruction* fault at run time.

## 9. Fetch cycle

Without a `fetch` block the engine does `IR ← M[PC]; PC ← PC + 1` (1 cycle). A custom block replaces it:

```
fetch cycles 3 {
    stage "T0: AR <- PC";   AR = PC;
    stage "T1: IR <- M[AR]"; IR = M[AR]; PC = PC + 1;
    stage "T2: decode";     AR = bits(IR, 11, 0);
}
```

After the fetch block the engine decodes the value of the `ir` register. For multi-word
instructions it then reads the remaining words from `M[PC]`, incrementing `PC` for each.

## 10. Behavior statements

| Statement | Meaning |
|---|---|
| `REG = expr;` | assign a register (masked to its width) |
| `M[addr] = expr;` | write memory (bounds and region checks) |
| `R[index] = expr;` | write an element of a register set |
| `let x = expr;` / `x = expr;` | local variable (64-bit, block-scoped) |
| `if (cond) { } else { }` | conditional; `else if` allowed |
| `halt;` | stop the machine after this instruction (remaining statements skipped) |
| `stage "name";` | marks an execution stage (shown in timeline and visualization) |
| `out(DEVICE, expr);` | write to an output device |
| `tick [n];` | add cycles at run time (e.g. an extra cycle for indirect addressing) |
| `call routine;` | inline a `routine NAME { ... }` declared at computer level (no recursion) |
| `fault "message";` | raise a run-time fault |

Statements run **sequentially** (not as simultaneous register transfers). There are no loops,
so every instruction finishes in bounded time.

Readable names: registers, flags, fields of the instruction's format (read-only), `let` variables,
constants, `M[...]`, register-set elements. Fields are not available in the fetch block.

Functions: `in(dev)`, `ready(dev)`, `sext(v, bits)`, `bit(v, n)`, `bits(v, hi, lo)`, `abs(v)`,
`min(a, b)`, `max(a, b)`, `mask(n)`, `popcount(v)`.

## 11. Run-time faults

| Code | Cause |
|---|---|
| EXE3001 | memory address outside memory |
| EXE3002 | address in no declared region |
| EXE3003/3004/3005 | read / write / execute permission denied |
| EXE3006 | register-set index out of range |
| EXE3007 | division or remainder by zero |
| EXE3008 | `bits()` with high < low |
| EXE3009 | `tick` count out of range |
| EXE3010 | `fault` statement |
| EXE3011 | illegal instruction (no encoding matches) |
| EXE3099 | internal simulator error (reported, never crashes the IDE) |

On a fault the partially executed instruction is rolled back, so the state shown is the state
just before the faulting instruction.

## 12. Compile-time diagnostics

`BCD01xx` syntax, `BCD02xx` declarations, `BCD03xx` behavior/binding, `BCD04xx` encodings.
Every diagnostic has a code, severity, file, line, column and, where possible, a suggested fix.

## 13. Complete example

Create a new project in the app from the **Educational** template (accumulator machine) or the
**Custom** template (register machine with regions, two-word
instructions, stack calls and a custom MAC instruction).
