# MEMORY.md: fat95 (Apollo fork) working facts

Facts that change; rules are in CLAUDE.md, plans in ROADMAP.md. Started
2026-12-12 at the import into Apollo Projects; there was no CLAUDE.md,
AGENTS.md or old local Claude memory for this repository.

## State (2026-12-12)

- The fork has two Apollo commits on top of upstream's release 4.0
  (2026-09-11, which also added a 68080 binary):
  - 2026-09-15: Makefile builds on macOS (portable sed/stat/rmdir,
    ApolloCrossDev by default);
  - 2026-09-16: ROM resident priority raised above the boot-time drivers
    that depend on it.
- Neither was offered upstream (no PRs by WDrijver on pulchart/fat95).
- Upstream `master` is **90 commits ahead** (latest 2026-12-11: WinUAE
  integration tests in CI).
- sagasd.device verified with fat95 4.0/4.1 (ETD_UPDATE, 2.44).
