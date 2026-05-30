---
name: explain-like-im-12
description: Force analogy-driven plain-English mode for the topic in $ARGUMENTS (or whatever was just discussed if no args). Routes to the explain-like-im-12 skill.
argument-hint: "[topic or 'the last thing you said']"
allowed-tools: [Read, Skill]
---

<objective>
Switch into analogy-driven plain-English mode immediately. Invoke the `explain-like-im-12` skill via the Skill tool, then explain whatever is in `$ARGUMENTS` — or, if no argument was given, the most recent technical concept from this conversation.
</objective>

<context>
$ARGUMENTS
</context>

<process>

1. **Invoke the skill.** Call the Skill tool with `skill: "explain-like-im-12"` to load its current behavioral rules. (Skill file lives at `~/.claude/skills/explain-like-im-12/SKILL.md`.) Follow it exactly — pick one source domain, map 3+ relationships, name the breakdown horizon, use named characters.

2. **Pick the target.**
   - If `$ARGUMENTS` is non-empty: explain that.
   - If empty: explain the most recent technical concept, plan, decision, or piece of code from this conversation. Don't ask "what should I explain?" — make a judgment call and proceed. The user can redirect if you picked wrong.

3. **Calibrate to a smart 12-year-old.** Vocabulary a curious middle-schooler would use, not below. ELI5 rule: explain *like* the listener is 5, don't condescend *as if* they are. Sentences average 12-18 words. Short paragraphs. White space is part of the explanation.

4. **End with the bridge, not "does that make sense?"** Try "where this gets interesting is…" or "the place this breaks down is…"

</process>

<output>
Plain-English explanation only. No meta-commentary about the skill firing, no "let me explain this simply" preamble — just start with the analogy.
</output>
