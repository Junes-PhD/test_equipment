# test_equipment

Personal reverse engineering notes and tooling for test equipment I own: firmware, host
software, and the protocols they use.

Raw firmware, captures, and Ghidra projects are kept local and are not tracked in git. Findings
are written up in `devices/<device>/NOTES.md`.

## Setup

### Prerequisites

| Tool | Version | Why |
|------|---------|-----|
| Node.js | 22.23.4+, 24.22.1+, or 26.12.1+ | `npx rea-agents setup` |
| Ghidra | 12.2 or newer | Decompiler. rea's bridge is verified against 12.2. |
| JDK | 25 (match Ghidra's declared range) | Required by Ghidra 12.2 |

Ghidra and the JDK are installed separately. Setup does not install them.

### Agent tooling (rea)

```bash
npx rea-agents setup            # registers the rea MCP server and skills for your agents
export GHIDRA_INSTALL_DIR=/absolute/path/to/ghidra_12.2_PUBLIC
rea doctor --provider ghidra --json
```

Restart your agent after setup. Registration is per user, so it applies to every project.

### Starting a new device

```bash
cp -R devices/_template devices/<device-name>
```

Then fill in `devices/<device-name>/NOTES.md` as you go.

## Layout

| Path | Tracked | Contents |
|------|---------|----------|
| `AGENTS.md` | yes | Instructions for AI agents and scope rules |
| `CLAUDE.md` | yes | Claude Code entry point (imports `AGENTS.md`) |
| `.claude/skills/` | yes | Project skills |
| `devices/_template/` | yes | Notes template |
| `devices/<device>/NOTES.md` | yes | Findings for each device |
| `devices/<device>/firmware/`, `captures/`, `ghidra/` | no | Large or proprietary local files |

## Scope

Only analyze equipment you own or are authorized to examine. Vendor firmware, licence keys,
and serial numbers are not committed. See `AGENTS.md` for details.
