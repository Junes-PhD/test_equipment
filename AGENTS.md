# AGENTS.md

Guidance for AI agents (Claude Code, Codex, Cursor, and others) working in this repository.

## Purpose

Personal reverse engineering of test-equipment software, for work on **equipment the owner
owns**: understanding firmware and host software, documenting protocols, and maintaining or
interoperating with the owner's own devices.

## Scope and boundaries

- Analyze only equipment the owner owns or is authorized to examine. If that is unclear for a
  target, ask before proceeding.
- Do not commit or publish vendor firmware, vendor binaries, licence keys, serial numbers,
  or device credentials. These are kept out of git by `.gitignore`. Do not work around this
  by renaming files.
- Do not add tooling whose purpose is to defeat licence checks, DRM, or activation on
  software the owner has not legitimately obtained. Protocol documentation, interoperability
  notes, and the owner's own device maintenance are in scope.
- Findings go into `devices/<device>/NOTES.md` as text, with evidence, so they can be read
  without the binaries.

## Repository layout

```
devices/<device>/          one directory per device or firmware line
  NOTES.md                 tracked: findings, memory maps, protocols, open questions
  scripts/                 tracked: small helpers (protocol decoders, parsers)
  firmware/                ignored: raw dumps and vendor images
  captures/                ignored: logic, serial, USB, and RF captures
  ghidra/ (or *.gpr)       ignored: Ghidra project files
devices/_template/         copy this to start a new device
.claude/skills/            project skills (tracked)
docs/                      tracked: longer write-ups, diagrams, glossaries
```

Start a new device by copying `devices/_template/` to `devices/<device>/` and filling in
`NOTES.md` section by section as work progresses.

## Analysis tooling

- **rea** (`https://github.com/morluto/rea`) is the reverse-engineering agent this repo is set
  up for. It is registered at user level by `npx rea-agents setup`, not by files in this repo.
  Use its skill (`reverse-engineer-anything`) for native binary analysis.
- **Ghidra** is the decompiler. rea drives an existing Ghidra installation through
  `GHIDRA_INSTALL_DIR`. Check readiness with `rea doctor --provider ghidra --json`.
- Ghidra 12.2 or newer with JDK 25 is what rea's bridge is verified against.

## Working rules

1. **Evidence before claims.** When recording a finding, include the source (file SHA-256,
   address, offset, or capture file name) so it can be checked again.
2. **Mark uncertainty.** Use "confirmed", "likely", or "hypothesis" in NOTES.md. Do not present
   a guess as a fact.
3. **Keep artifacts local.** Raw firmware, captures, and Ghidra projects stay in the ignored
   directories. Write up what they show in NOTES.md.
4. **Small, reviewable changes.** Keep helper scripts short and put them in the device's
   `scripts/` directory.
5. **Ask before destructive actions.** Do not delete or overwrite dumps, captures, or Ghidra
   projects without confirmation. They may be the only copy of a device image.
6. **Git.** Do not commit or push unless the owner asks.
