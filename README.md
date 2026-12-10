# Agent Skills

A repository of agent skills (`SKILL.md` format) that work with [Claude Code](https://claude.com/claude-code) and [Gemini CLI](https://github.com/google/gemini-cli), designed with cross-framework compatibility in mind.

## Design Philosophy

To ensure skills developed here can be easily ported to other agentic frameworks (e.g., LangChain, AutoGPT, CrewAI, or MCP servers), we adhere to the following standards:

1.  **Semantic Clarity:** Use clear, unambiguous names for skills and their intended actions.
2.  **Structured Metadata:** Every skill should include a metadata block (YAML or JSON) defining its purpose, inputs, and outputs.
3.  **Decoupled Logic:** Separate the *instruction* (the prompt) from the *implementation* (tools or shell commands).
4.  **Idempotency:** Where possible, skills should be designed to be safe to run multiple times.

## Directory Structure

```text
.
├── skills/               # One folder per skill (SKILL.md format, shared by Claude Code and Gemini CLI)
│   ├── example-skill/
│   │   ├── SKILL.md      # The skill definition (YAML front matter + instructions)
│   │   ├── README.md     # Documentation and cross-framework mapping
│   │   └── tools/        # Supporting scripts/tools
└── specs/                # General specifications (OpenAPI, MCP, etc.)
```

## Skills

| Skill | Purpose |
|---|---|
| `report-analysis` | Run an analysis end to end and write it up (script, figures, report, read-aloud summary, methods guide) |
| `experimental-design-validator` | Red-team an experiment or model design (leakage, confounders, power, baselines) |
| `first-principles-architect` | Design systems from first principles and physical constraints |
| `python-code-reviewer` | Rigorous Python code review |
| `socratic-teacher` | Socratic teaching with interval testing |

## Using the skills

Keep one clone and symlink each skill into the folder your tool reads. Edits made through a symlink change this repo directly, so commit and push from here.

```bash
git clone https://github.com/andrewbeaton123/agent-skills ~/agent-skills

# Claude Code, every project (user-level):
mkdir -p ~/.claude/skills
for s in ~/agent-skills/skills/*/; do ln -sfn "${s%/}" ~/.claude/skills/"$(basename "$s")"; done

# Claude Code, one project only: link into <project>/.claude/skills/ instead.
# Gemini CLI: link into ~/.gemini/skills/ (or your configured skills folder).
```

Claude Code expects `<skills folder>/<name>/SKILL.md`, so link the individual skill folders, not the repo's `skills/` folder itself (that would nest one level too deep). Run `git pull` here to update every link at once. After adding a new skill folder, re-run the loop to link it.

## Contributing

When adding a new skill:
1. Create a new folder in `skills/`.
2. Include a `SKILL.md` with `name` and `description` front matter.
3. Include a `README.md` that explains how to adapt the skill for other frameworks.
