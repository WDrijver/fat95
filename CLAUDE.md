# fat95 (Apollo fork) — project notes

This project is part of **Apollo Projects**: the central project
instructions (knowledge base first, lessons back to it, toolchain
ApolloCrossDev, the test devices, work style) apply here. This file holds
only what is specific to this fork.

Read at the start of every session: `ROADMAP.md` (status, open items,
decisions) and `MEMORY.md` (working facts). Upstream's docs are
`README.md` and `docs/` (`changes.md`, `dd.md`, `lsfsres.md`).

## What this project is

fat95, the FAT12/16/32 file system handler for AmigaOS, maintained by
Jaroslav Pulchart (68k assembly, `src/fat95.s`), with the `dd` and
`lsfsres` tools. This repository, **WDrijver/fat95** (public, a fork of
`pulchart/fat95`), carries Apollo changes: the macOS/ApolloCrossDev
build and the ROM resident priority. Default branch `master`. Submodule:
`extern/ptable`.

On the V4 fat95 mounts FAT cards for sagasd.device and partitions for
the scsi driver, and goes into ApolloOS ROMs. Contracts that bit before
are in sagasd.device's AGENTS.md (ETD_UPDATE and the FAT32 clean bit,
ACTION_DIE and partition.resource, DosEnvec rewriting).

## Target (exception, see ROADMAP)

Upstream ships builds for several 68k CPUs (including a 68080 binary)
and tests in WinUAE. The fork keeps upstream's targets; Apollo work is
tested on the V4.

## Rules

- **Upstream first.** fat95 is actively maintained upstream; a fix goes
  there as a pull request from a topic branch on upstream `master`,
  without this project's CLAUDE.md, MEMORY.md and ROADMAP.md, and only
  with Willem's OK. The fork carries only what upstream does not want.
- **68k assembly** in `src/` follows the knowledge base's 68080 coding
  guidelines for Apollo-only code paths; shared paths stay valid for
  upstream's CPUs.
- **Public repository:** no lab addresses, tokens or private tool names.
- **Licence:** LGPL-2.1 (`LICENSE`); keep the notices.
