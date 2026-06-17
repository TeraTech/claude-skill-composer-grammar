# composer-grammar

A Claude Code skill that ports FromSoftware's *Elden Ring* messaging technique to
**any** domain: a small constrained grammar (SUBJECT × STATE × typed SLOT) that
composes a huge, always-grammatical range of messages, while emitting structured
tokens for logging / ML training labels.

Instead of free text (no structure) or a flat list of canned phrases (finite,
screen-cluttering), users compose from a tiny grammar where **grammaticality lives
in the template, not the author**. Every tap yields two outputs: human-readable
prose *and* a decomposed token like `wind:out_of:sw`.

## What it does

Given a **domain** and **use case**, the skill produces a complete composer design:

1. Vocabulary — SUBJECTS, per-subject STATES (templates with `{slot}` placeholders),
   shared typed SLOT word-lists.
2. A token scheme for structured / training output.
3. Optional conjunctions if chaining adds value.
4. A worked example — 5–8 sample composed messages showing the range.
5. Ready-to-use TypeScript (`SlotKind`, `CompState`, `CompSubject`, `SLOT_OPTIONS`,
   `COMPOSER`, `fillTemplate()`, `addPhrase()`) and the progressive-disclosure UI pattern.
6. Guidance to keep vocab provisional and refine it with a domain expert.

## Install

Drop the folder into your Claude Code skills directory:

- **All projects (user-level):** `~/.claude/skills/composer-grammar/`
- **One project:** `<project>/.claude/skills/composer-grammar/`

```bash
git clone <this-repo> ~/.claude/skills/composer-grammar
```

## Trigger phrases

"design a message composer", "build a phrase grammar for X", "Elden Ring messaging
for Y", "structured input without free text", "let users describe X fast on a phone",
"canned phrases are cluttering the screen", "I need both readable prose AND structured
labels".

See [SKILL.md](SKILL.md) for the full technique, algorithm, data-structure template,
and a fully worked example.
