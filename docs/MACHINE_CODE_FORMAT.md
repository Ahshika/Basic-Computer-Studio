# File Formats: BCX programs, BCM computer models, build manifests

All formats are UTF-8 JSON, versioned, and validated before use. They are independent of the UI.

## BCX — executable program (`Output/<program>.bcx`), version 1

```json
{
  "format": "BCX", "version": 1, "toolVersion": "1.0.0",
  "computerName": "Educational Basic Computer",
  "computerFingerprint": "<sha-256 of the computer model>",
  "wordBits": 16, "addressBits": 12,
  "entryPoint": 256,
  "sourceFile": "C:\\...\\Programs\\Main.asm",
  "builtAtUtc": "2026-11-29T10:00:00Z",
  "segments": [ { "start": 256, "words": [8452, 4357, 12550, 28673, 83, 65513, 0] } ],
  "symbols":  [ { "name": "START", "value": 256, "kind": "label", "file": "...", "line": 4 } ],
  "lines":    [ { "address": 256, "wordCount": 1, "file": "...", "line": 4, "isInstruction": true } ]
}
```

* `segments` — runs of consecutive words (memory image). Words are unsigned and fit `wordBits`.
* `symbols` — labels and constants (debug metadata for watches, breakpoints, disassembly).
* `lines` — address → source line map (debug metadata for breakpoints and the execution arrow).

**Loader validation** (`ProgramLoader`, codes BCX20xx): file ≤ 64 MB; valid JSON; format "BCX";
supported version; word/address bits equal the computer's; fingerprint equals the computer's
(otherwise "rebuild"); every segment inside memory; total ≤ memory; every word fits; no address
written twice; entry point inside memory. The program is data only — loading never runs host code.

## BCM — computer model (`Output/<computer>.bcm.json`), version 1

Contains name, description, word/address bits, memory size, registers (width, initial value, role,
read-only, set), register sets, constants, regions (start, end, access), devices, formats (fields with
bit positions), the fetch behavior, and every instruction (syntax, format, words, cycles, category,
decode mask/value, fixed fields, operands, modifiers, behavior as text), plus initial memory data.

**Fingerprint:** SHA-256 of this JSON with an empty fingerprint and no timestamp. Any change to the
architecture or behavior changes the fingerprint, so stale programs are detected.

## Build manifest (`Output/<computer>.manifest.json`)

`format: "BCS-MANIFEST"`, version, tool version, kind, fingerprint, build time and, for each artifact,
its file name, size in bytes and SHA-256.

## Other artifacts

* `<computer>.instructions.md` — instruction-set reference table.
* `<program>.lst` — listing: address, words, line, source; symbol table; memory layout; entry point.

## Project file (`.bcp`)

See `PROJECT_FORMAT.md`.
