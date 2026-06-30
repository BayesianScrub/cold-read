# cold-read

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill for reviewing docs.

Check whether a document or doc set accurately communicates to someone with no prior context.

An author rereading their own doc can't test it — their context silently fills the gaps, so it always "reads fine" to the one person least able to judge. `cold-read` dispatches a fresh-context **cold-reader** subagent that reads *only* the files you name and explains them back; you then grade its answers to find exactly where the doc fails — the silent misreadings it believed, not just the spots where it knew it was lost.

Use it before anyone relies on a standalone doc (spec, runbook, onboarding guide, README, dispatch template), after a rewrite or terminology change, or whenever you suspect a doc only reads fine to its author.

## Install

Drop `SKILL.md` into a Claude Code skills directory — user-level (every project) or project-level (one repo).

User-level, with `curl`:

```bash
mkdir -p ~/.claude/skills/cold-read
curl -fsSL https://raw.githubusercontent.com/BayesianScrub/cold-read/main/skills/cold-read/SKILL.md \
  -o ~/.claude/skills/cold-read/SKILL.md
```

Or clone and copy:

```bash
git clone https://github.com/BayesianScrub/cold-read.git
mkdir -p ~/.claude/skills/cold-read
cp cold-read/skills/cold-read/SKILL.md ~/.claude/skills/cold-read/SKILL.md
```

For a single project instead, copy it to `<project>/.claude/skills/cold-read/SKILL.md`.

Restart Claude Code afterward — skills are captured at session start. Then invoke it with `/cold-read`, or just ask Claude to cold-read a document; the skill triggers on its description.

## License

[MIT](LICENSE) — do anything, no strings beyond keeping the notice.
