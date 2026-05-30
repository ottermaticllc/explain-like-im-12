# explain-like-im-12

A [Claude Code](https://claude.com/claude-code) skill that switches Claude into **analogy mode** — it stops summarizing a concept and starts transplanting a mental model from a domain you already understand (kitchens, mail, money, traffic, gardens).

It fires whenever you signal confusion, ask for plain English, say "treat me like I'm 12," ask "what does X mean," or run the `/explain-like-im-12` slash command. It will also kick in on its own when a response would otherwise be packed with jargon.

## What makes it different from "explain it simply"

- **Maps relationships, not just objects** — a real analogy walks through 3+ correspondences, not one decorative comparison.
- **Names where the analogy breaks** — every analogy has a horizon where it stops working; the skill says so before you catch it. That's the trust move.
- **Uses named characters and concrete objects** — "Alice's browser asks Bob's server" beats "client requests host."
- **Avoids jargon-laundering** — it won't swap one obscure term for another.

## Install

Clone or copy the two files into your Claude Code config:

```bash
# The skill
mkdir -p ~/.claude/skills/explain-like-im-12
cp SKILL.md ~/.claude/skills/explain-like-im-12/SKILL.md

# The slash command (optional but recommended)
cp commands/explain-like-im-12.md ~/.claude/commands/explain-like-im-12.md
```

## Usage

- Just talk to Claude and ask it to explain something simply — the skill auto-triggers.
- Or invoke it explicitly:

```
/explain-like-im-12 how does TLS actually work
/explain-like-im-12          # explains the last technical thing discussed
```

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | The skill definition and behavioral rules. |
| `commands/explain-like-im-12.md` | A slash command that force-invokes the skill on a given topic. |

## License

MIT
