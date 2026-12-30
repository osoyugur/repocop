# repocop

A Claude Code skill that inspects a newly cloned git repository for information-theft setups, injected traps and security risks, then writes a report. It is told never to run, install or change anything in the repository it checks.

## Install

```sh
git clone https://github.com/osoyugur/repocop.git
mkdir -p ~/.claude/skills/inspect
cp repocop/skills/inspect/SKILL.md ~/.claude/skills/inspect/SKILL.md
```

Restart Claude Code if `/inspect` doesn't show up.

## Use

Clone the repository you want to check, but don't open it in Claude Code yet. Start Claude Code in another trusted folder and run:

```
/inspect ~/projects/<repo-name>
```

## What it looks for

- Claude and agent settings: hooks, permissions, MCP servers, skills, `CLAUDE.md`
- Scripts those settings call, plus install scripts, git hooks, CI and Docker files
- Credential and account theft, uploads, mailing and webhooks
- Open ports, tunnels and remote access
- System, firewall and startup changes
- Hidden or obfuscated code, and instructions aimed at AI agents

## Limits

These are instructions that Claude follows, not a sandbox. A clean report means nothing was found in what was checked; it doesn't prove a repository is safe.

## License

[MIT](LICENSE)
