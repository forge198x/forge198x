# Studio198x

The development workbench for the 198x family — an environment for writing, assembling, building, running, and debugging vintage code in one loop.

Studio198x is the integrator. It drives **[Asm198x](https://github.com/asm198x)** to assemble, **[Build198x](https://github.com/build198x)** to convert/package assets where needed, and **[Emu198x](https://github.com/emu198x)** to run and debug, so the edit → assemble/build → run → debug cycle lives in one place instead of scattered across per-machine tools.

## Status — deferred

Studio198x is deferred. It is gated on Asm198x, Build198x, and Emu198x surfaces maturing, so this repo currently holds the future workbench implementation space.

The intended shape is a **thin front-end** over existing tool surfaces — Asm198x's CLI, Build198x's CLI, and Emu198x's scriptable/debug surfaces — most likely a VS Code extension or a TUI rather than a bespoke application. A guiding rule: anything a human can do in Studio198x, an agent can do through the same tool surface.

Studio198x is the future workbench sibling in the 198x family.
