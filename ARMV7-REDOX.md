# Redox ARMv7 Ion porting notes

This document tracks the work needed to build and run Ion as the Redox shell on
ARMv7-A / AArch32, initially targeting the Cortex-A7 / Allwinner H3 Orange Pi
One.

## Existing build configuration

The current `Makefile` sets `--target x86_64-unknown-redox` whenever
`REDOX=1`. This prevents the Redox build path from selecting the ARMv7 target.
The target must become configurable rather than being inferred from a fixed
x86_64 value.

## Porting and validation checklist

- Allow the Redox target triple to be selected explicitly by the build
  invocation or build configuration.
- Build Ion and all workspace members for the Redox ARMv7 target, reviewing
  dependencies and build scripts for AArch32 assumptions.
- Verify the Redox-specific user and terminal integration with the ARMv7
  runtime and syscall ABI.
- Test interactive input, terminal modes, job control, process execution,
  pipelines, shell startup files, and command lookup under QEMU Cortex-A7.
- Confirm the package recipe installs the ARMv7 binary as the configured
  default shell, then test login and interactive sessions on the target.

## Status

**Ion's Redox ARMv7 build is not yet validated.** This document identifies the
current fixed-target build setting and the required follow-up; it does not
claim that Ion already runs on AArch32.
