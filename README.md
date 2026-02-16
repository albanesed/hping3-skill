# hping3-skill

A Claude Code skill for hping3 — packet crafting, port scanning, firewall testing,
and network analysis.

## Install

Copy the `hping3/` directory into your Claude Code skills folder:

```bash
cp -r hping3/ ~/.claude/skills/
```

Or if you're using a skills directory in your project:

```bash
cp -r hping3/ .claude/skills/
```

## What's included

- `SKILL.md` — main skill file with flag reference, recipes, and usage patterns
- `references/evasion-techniques.md` — fragmentation, TTL tricks, source spoofing
- `references/firewall-testing-scenarios.md` — scenario-based firewall audit workflows

## Trigger conditions

The skill activates when you ask Claude about:
- hping3 usage (packet crafting, scanning, traceroute)
- firewall testing or auditing
- TCP flag manipulation or raw packet crafting
- network evasion techniques in authorized lab environments

> Always operate on authorized targets only.
