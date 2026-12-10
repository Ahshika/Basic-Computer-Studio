# Assembly Language (.asm)

Programs are written in an assembly language whose **instructions come from the selected computer**.
The directives, labels and expressions below are common to every computer.

## Line format

```
[label:] [MNEMONIC operand, operand ... [MODIFIER ...]]   ; comment
[label,] ...                                              ; Mano-style label
NAME EQU expression                                       ; constant
```

* Comments start with `;` or `//`.
* Mnemonics, directives and labels are **case-insensitive**.
* Labels may not use instruction, directive or register-set names.
* Modifiers are words declared by the instruction, e.g. `LDA PTR I` (indirect).

## Numbers and expressions

`42`, `-7`, `0x1F`, `0b1010`, `0o17`, `'A'`; operators as in the definition language; `$` is the
address of the current line. Labels, `EQU` constants and the computer's `const` values may be used.

## Directives

| Directive | Effect |
|---|---|
| `ORG addr` | continue assembling at `addr` (must use only symbols defined earlier) |
| `END [entry]` | end of source; optional entry point. Code after END is ignored (warning) |
| `ENTRY label` | set the entry point |
| `NAME EQU v` / `NAME CONST v` | constant (must use only earlier symbols) |
| `DEC v, ...` / `WORD` / `DATA` | store values (−2^(w−1) … 2^w−1) |
| `HEX FFE9, 1A` | store hexadecimal digits (no `0x` needed) |
| `BIN 1010` / `OCT 17` | binary / octal digits |
| `RES n` / `SPACE n` | reserve n zero words |
| `STRING "text"` / `STRINGZ "text"` | one character per word (Z adds a 0 word) |
| `INCLUDE "file.asm"` | insert a file (relative to this file, then project library folders) |

**Entry point:** `END`/`ENTRY` operand if present, otherwise the address of the first instruction.

## Operand checking

| Operand kind | Accepted values |
|---|---|
| address | 0 … memory size − 1 and fits the field (ASM0306) |
| unsigned | 0 … 2^bits − 1 (ASM0307) |
| signed | −2^(bits−1) … 2^(bits−1) − 1 (ASM0307) |
| relative | target within signed field range of the next instruction (ASM0308) |
| register | a register of the declared set (ASM0305) |

## Assembler pipeline

1. Load source and `INCLUDE` files (depth 16, no cycles, inside the project folder).
2. Lex and parse each line.
3. **Pass 1:** assign addresses, collect labels and constants, size every statement.
4. **Pass 2:** evaluate operands, check ranges, encode instructions with the computer's formats,
   detect overlapping addresses, build the listing and line table.
5. Produce a `.bcx` program and `.lst` listing (machine code, symbol table, memory layout).

## Diagnostics

| Code | Meaning |
|---|---|
| ASM0301 | undefined symbol |
| ASM0310 | unknown instruction (with "did you mean" suggestion) |
| ASM0302 | wrong number of operands |
| ASM0303 | unknown modifier |
| ASM0305–0308 | invalid operand / out of range / branch too far |
| ASM0207 | program does not fit in memory |
| ASM0212 | duplicate symbol |
| ASM0213 | ORG outside memory |
| ASM0220 | two statements write the same address |
| ASM0222/0223 | value does not fit / invalid digits |

## Example (Educational Basic Computer)

```
        ORG 0x100
START:  LDA A       ; AC <- M[A]
        ADD B       ; AC <- AC + M[B]
        STA C       ; M[C] <- AC
        HLT
A:      DEC 83
B:      DEC -23
C:      DEC 0
        END START
```
