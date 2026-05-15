# Codex Cloud Security Export Skill

A Hermes Agent skill for exporting ChatGPT Codex Cloud Security findings into a durable local Markdown/JSON report.

The skill focuses on:

- authenticated browser-context export via CDP when normal HTTP requests fail
- complete all-severity pagination, including `informational` findings
- avoiding filtered-UI count traps
- Markdown plus raw JSON output structure
- credential hygiene and private finding-data handling
- independent count/link verification before reporting completion

## Contents

- `skills/github/codex-cloud-security-export/SKILL.md` — the reusable skill.

## Install locally

Copy the skill directory into your Hermes skills tree:

```bash
mkdir -p ~/.hermes/skills/github
cp -R skills/github/codex-cloud-security-export ~/.hermes/skills/github/
```

Then start a new Hermes session so the skill loader can discover it.

## Security notes

This repository contains only a workflow/instruction skill. It does not contain exported findings, browser cookies, API keys, access tokens, session tokens, repository data, or user-specific paths.

The skill explicitly instructs agents not to print or persist credentials and not to publish generated vulnerability reports without explicit approval.

## License

MIT
