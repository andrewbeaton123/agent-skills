# Report Analysis

A method-agnostic workflow that turns an analysis question (a relationship, a comparison, a hypothesis, a method or model to evaluate, or a teaching walk-through) into a reproducible, plain-language write-up: a numbered script, figures, tables, a conversational paper-style report, a text-to-speech summary, and an updated record of the statistical methods used.

Works the same whether the maths is descriptive, frequentist or Bayesian.

## Contents

```text
report-analysis/
├── SKILL.md                      # The workflow (frame, choose measures, script, charts, self-check, write-up, finish)
├── README.md                     # This file
└── templates/
    ├── report-template.md        # Skeleton for the paper-style report
    ├── read-aloud-template.txt   # Skeleton for the text-to-speech summary
    ├── methods-guide-entry.md    # Skeleton for adding a method to a methods guide
    └── quality-checklist.md      # Pre-delivery checklist
```

## Using it from Claude Code

Call it with `/report-analysis <question>`. To make it available in every project on a machine:

```bash
git clone https://github.com/andrewbeaton123/agent-skills ~/agent-skills
mkdir -p ~/.claude/skills
ln -s ~/agent-skills/skills/report-analysis ~/.claude/skills/report-analysis
```

`git pull` in `~/agent-skills` then updates it. To use it in one project only, copy the folder to `<project>/.claude/skills/`.

## Assumptions and portability

The workflow expects an agent that can read and write files, run shell commands (to execute analysis scripts) and look at images (to check charts). It reads the project's own `CLAUDE.md` or equivalent first, so project conventions (virtual environment, chart library, output folders) override the defaults in the skill. To port it to another framework, use `SKILL.md` as the workflow or system prompt, keep `templates/` alongside it, and adjust the step 0 defaults.

## Metadata
```json
{
  "name": "report-analysis",
  "type": "workflow",
  "domain": "Data analysis / statistics / reporting",
  "audience": "Analysts and data scientists",
  "inputs": ["a question to analyse or a method or claim to evaluate", "project data and conventions (optional)"],
  "outputs": ["numbered analysis script", "figures", "tables", "report.md", "read-aloud.txt", "methods-guide update"],
  "requires": ["file read/write", "shell", "image viewing"]
}
```
