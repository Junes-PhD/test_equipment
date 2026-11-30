---
name: equipment-reverse-engineering
description: Use for reverse engineering test-equipment firmware or host software in this repo, including triage, Ghidra decompilation via rea, protocol documentation, and recording findings in devices/<device>/NOTES.md. Trigger on firmware, decompile, Ghidra, binary, protocol, or device analysis requests.
---

# Equipment reverse engineering

This repo documents reverse engineering of the owner's own test equipment. Follow the scope
rules in `AGENTS.md` before starting.

## 1. Set up the device directory

- If `devices/<device>/` does not exist, copy `devices/_template/` to it.
- Record in `NOTES.md`: device model, firmware version, where the image came from, and the
  SHA-256 of each file (`shasum -a 256 <file>`).
- Put raw files under `devices/<device>/firmware/` or `captures/`. Those paths are ignored by
  git.

## 2. Triage before decompiling

Run cheap checks first and write the results into `NOTES.md`:

- `file <image>` and `binwalk` if available, to identify container formats and architecture.
- `strings -n 8 <image> | less`, to find version strings, error messages, and protocol names.
- Entropy or section layout, to spot encrypted or compressed regions. Do not spend long on
  an encrypted region that has no decryption key.
- Note the CPU architecture, endianness, load address, and vector table if they can be seen.

## 3. Decompile with Ghidra (through rea)

- Confirm readiness: `rea doctor --provider ghidra --json`. If it fails, check
  `GHIDRA_INSTALL_DIR` and the JDK version before changing anything else.
- Use the `reverse-engineer-anything` skill and its rea MCP tools for import, analysis, and
  decompilation. Do not drive the Ghidra GUI manually when rea can do the step.
- Keep the Ghidra project in an ignored location (`devices/<device>/ghidra/`), not in git.
- Name functions and data only after the evidence supports the name. Note the original
  address and the reason for the name in `NOTES.md`.

## 4. Record findings

For each finding, add an entry to `NOTES.md` with:

- **Claim**: a single sentence.
- **Evidence**: address, offset, capture file, or the decompiled function name.
- **Status**: `confirmed`, `likely`, or `hypothesis`.
- **Open questions**: what would confirm or refute it.

Protocol details (command IDs, framing, checksums, timing) go in a table in `NOTES.md`. If a
decoder is written, keep it in `devices/<device>/scripts/` and reference it from the notes.

## 5. Keep the repo clean

- Do not `git add` anything under `firmware/`, `captures/`, `ghidra/`, or `decompiled/`.
- Before committing, run `git status --ignored` to confirm nothing large or proprietary is
  about to be tracked.
- Do not commit unless the owner asks.
