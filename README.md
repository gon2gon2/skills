# skills

Agent skills.

## Installation

Install any skill with [`skills`](https://www.npmjs.com/package/skills):

```bash
npx skills add gon2gon2/skills                          # pick from the list
npx skills add gon2gon2/skills --skill rather-than-me   # one skill
```

Each group of skills below is also a plugin, and this repo is a plugin marketplace for Claude Code and Codex.

Claude Code:

```bash
claude plugin marketplace add gon2gon2/skills
claude plugin install dev-practices@gon2gon2-skills
```

Codex:

```bash
codex plugin marketplace add gon2gon2/skills
codex plugin add dev-practices@gon2gon2-skills
```

## Skills

### Dev practices (`dev-practices`)

- **[deterministic-sandwich](./plugins/dev-practices/skills/deterministic-sandwich/SKILL.md)** — Script – LLM – script. Make the LLM do less: every deterministic step lives in a script, and the LLM does exactly one natural-language judgment.
- **[comment-diet](./plugins/dev-practices/skills/comment-diet/SKILL.md)** — A setup wizard that bans code comments in a repo and keeps them out. It reads how the repo already works (languages, decision records, skill folders, CI runners, issue tracker) and installs a comment lint for TypeScript, JavaScript, Python, shell, SQL and `#`-style config files, a baseline of comment fingerprints that only shrinks, a pull-request check, and a repo-local `delete-comment` skill. That skill sorts each comment into tautology, stale, excuse or decision, moves decisions into a test, a type or a record, files issues for excuses, and strips comments only when the syntax tree stays the same. Needs Node 22 and git; Python and TypeScript only when the repo has those files.

### Orca workflows (`orca-workflows`)

Moved to [gon2gon2/orca-skills](https://github.com/gon2gon2/orca-skills), history included. Install it from there:

```bash
npx skills add gon2gon2/orca-skills
claude plugin marketplace add gon2gon2/orca-skills && claude plugin install orca-workflows@orca-skills
codex plugin marketplace add gon2gon2/orca-skills && codex plugin add orca-workflows@orca-skills
```

The `orca-workflows@gon2gon2-skills` entry still works for now: it installs the plugin from the new repo.
