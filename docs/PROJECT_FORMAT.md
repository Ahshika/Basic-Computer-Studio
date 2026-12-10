# Project File Format (.bcp), formatVersion 1

JSON, comments and trailing commas tolerated when reading. Paths are relative to the project folder
with `/` separators (absolute paths are stored only for files outside the folder).

```json
{
  "formatVersion": 1,
  "name": "MyProject",
  "version": "1.0.0",
  "description": "optional",
  "computers": [ { "name": "BasicComputer", "path": "Computer/BasicComputer.bc" } ],
  "activeComputer": "BasicComputer",
  "programs": [ { "path": "Programs/Main.asm", "computer": null } ],
  "mainProgram": "Programs/Main.asm",
  "libraryDirectories": ["Libraries"],
  "testDirectories": ["Tests"],
  "outputDirectory": "Output",
  "build": { "treatWarningsAsErrors": false, "saveBeforeBuild": true },
  "debug": { "historyLimit": 10000, "breakOnFault": true },
  "simulation": { "instructionsPerSecond": 20, "maxInstructions": 1000000 },
  "breakpoints": [ { "file": "Programs/Main.asm", "line": 5, "condition": "AC == 1", "enabled": true } ],
  "watches": ["M[C]"]
}
```

* `programs[].computer` — target computer in multi-computer projects (null = active computer).
* `outputDirectory` must be inside the project folder (validated: PRJ4006).
* Project validation codes: PRJ4001 duplicate computer names, PRJ4002 missing definition, PRJ4003 missing
  program, PRJ4004 unknown target computer, PRJ4005 unknown active computer, PRJ4006 output outside
  project, PRJ4007 invalid limits, PRJ4008 missing folder.
* IDE state that is not part of the project definition is kept in `.bcstudio/` (open tabs, test history).
* Saves are atomic (temporary file, then replace).
