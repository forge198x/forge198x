# Forge198x

The development workbench for the [198x family](https://github.com/forge198x) — an environment for writing, assembling, running, and debugging vintage code in one loop.

Forge198x is the integrator. It drives **[Asm198x](https://github.com/asm198x)** to assemble and **[Emu198x](https://github.com/emu198x)** to run and debug, so the edit → assemble → run → debug cycle lives in one place instead of scattered across a pile of per-machine tools.

## Status — deferred

This repository is a placeholder. Forge198x is gated on its two dependencies maturing first: Asm198x's toolchain and Emu198x's debug surface. Building the integrator before the things it integrates are stable would be building on sand, so the decision to pursue it is made and the work waits.

The intended shape is a **thin front-end** over interfaces those projects already expose — Emu198x's scriptable / MCP surface and Asm198x's CLI — most likely a VS Code extension or a TUI rather than a bespoke application. A guiding rule: anything a human can do in Forge198x, an agent can do through the same tool surface.

Fifth sibling of the 198x family, alongside Code198x, Emu198x, Asm198x, and Catalog198x.
