# ssh-mcp-skill

A Claude Code skill (`remote-ops`) that encodes a thick SOP for using the
[`ssh-mcp-server`](https://github.com/MountainShan/ssh-mcp-server) tools.

The skill is the "use" layer; the MCP server is the "do" layer.

## What's inside

```
.
├── SKILL.md                # main entrypoint, always loaded by Claude
├── workflows/
│   ├── deploy.md           # deploy artifact + restart service
│   ├── logs.md             # find errors, tail with stop conditions
│   ├── service.md          # systemctl status / restart
│   ├── disk-check.md       # df, du, find big files
│   └── debug-cpu.md        # ps + /proc inspection without PTY
└── references/
    ├── tool-cheatsheet.md  # full schema for all 12 mcp__ssh__* tools
    └── high-risk-list.md   # confirm_high_risk patterns + flow
```

## Install

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/MountainShan/ssh-mcp-skill ~/.claude/skills/ssh-mcp-skill
```

Claude Code identifies the skill by the `name:` field in `SKILL.md`'s
frontmatter (`remote-ops`), not by the directory name — so you can clone
into any directory under `~/.claude/skills/`.

You also need the MCP server installed and registered:

```bash
git clone https://github.com/MountainShan/ssh-mcp-server
cd ssh-mcp-server
uv tool install --from . ssh-mcp-server
claude mcp add --scope user ssh ssh-mcp-server
```

## Triggers

The skill activates when the user:

- mentions a host by IP or alias
- uses verbs like "ssh into", "run on X", "check the log on X", "deploy to X"
- asks for diagnostics on a remote machine

## License

MIT
