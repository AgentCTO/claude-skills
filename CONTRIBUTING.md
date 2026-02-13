# Contributing to ClaudeSkills

New skills, improvements to existing ones, and bug fixes are all welcome.

For complete authoring guidance, see [The Complete Guide to Building Skills for Claude](https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf) and the [official skills documentation](https://docs.anthropic.com/en/docs/claude-code/skills).

## Adding a New Skill

### Skill structure

```
skills/
└── your-skill-name/
    ├── SKILL.md              # Required: skill definition (exact case)
    ├── scripts/              # Optional: executable helpers
    │   └── my_script.py
    ├── references/           # Optional: reference docs loaded into context
    │   └── guide.md
    └── assets/               # Optional: templates, icons (not loaded into context)
```

Do **not** include a `README.md` inside the skill folder. All documentation belongs in `SKILL.md` or `references/`.

Use [templates/SKILL_TEMPLATE.md](templates/SKILL_TEMPLATE.md) as a starting point.

### Naming rules

- **Kebab-case only**: `brand-scout`, `code-reviewer`, `api-designer`
- **No spaces, underscores, or capitals**: `notion-project-setup` not `Notion_Project_Setup`
- **Folder name must match** the `name` field in SKILL.md frontmatter
- **Reserved names**: Do not use `claude` or `anthropic` in skill names (reserved by Anthropic)
- The `name` field becomes the `/slash-command` in Claude Code
- File must be named exactly `SKILL.md` (case-sensitive -- not `skill.md` or `SKILL.MD`)

### SKILL.md requirements

Every skill needs a `SKILL.md` with YAML frontmatter:

```yaml
---
name: your-skill-name
description: >
  What this skill does. Handles [specific tasks].
  Use when user says "trigger phrase 1", "trigger phrase 2",
  or "trigger phrase 3".
license: MIT
---
```

**Description rules** (per [Anthropic's guide](https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf)):
- Must include both **what** the skill does and **when** to use it
- Include specific trigger phrases users might say
- Maximum 1024 characters
- No XML angle brackets (`<` or `>`) -- frontmatter appears in Claude's system prompt
- Mention relevant file types if applicable

Good description:
```yaml
description: >
  End-to-end brand naming workflow. Handles name generation,
  scoring, domain checking, and social handle scouting.
  Use when user says "find a brand name", "check if this domain
  is available", or "brainstorm names for my project".
```

Bad descriptions:
```yaml
# Too vague
description: Helps with projects.

# Missing triggers
description: Creates sophisticated multi-page documentation systems.

# Too technical, no user triggers
description: Implements hierarchical entity relationships.
```

**Optional frontmatter fields:**
- `license` -- License identifier (e.g. `MIT`, `Apache-2.0`)
- `compatibility` -- Environment requirements (1-500 chars)
- `metadata` -- Custom key-value pairs (`author`, `version`, `mcp-server`)

See the [frontmatter reference](https://docs.anthropic.com/en/docs/claude-code/skills#frontmatter-reference) for Claude Code-specific fields like `allowed-tools`, `context`, `agent`, and `disable-model-invocation`.

### Body structure

Follow Anthropic's recommended structure:

1. **Overview** -- 1-2 sentence summary
2. **Steps** -- Clear, actionable instructions
3. **Examples** -- Concrete user scenarios with expected actions and results
4. **Troubleshooting** -- Common errors, causes, and solutions

Use [templates/SKILL_TEMPLATE.md](templates/SKILL_TEMPLATE.md) as a starting point for the body.

### Scripts

- Use only the standard library when possible
- If external dependencies are needed, document them in the script's docstring
- Include a shebang (`#!/usr/bin/env python3`) and usage examples in the docstring
- Show expected output when referencing scripts in SKILL.md
- Scripts are executed via bash -- only their output reaches Claude's context

### References

- Loaded into Claude's context when the skill links to them
- Keep individual files under 500 lines
- Link to them with clear context: `Consult references/api-guide.md for rate limiting patterns`
- Supported formats: Markdown, XML, plain text

### How context loading works

| Directory | Loaded into context? | How Claude uses it |
|-----------|---------------------|---------------------|
| `scripts/` | No (executed) | Claude runs scripts via bash; only output enters context |
| `references/` | Yes (when linked) | Claude reads these for supplementary knowledge |
| `assets/` | No | Static files used by scripts or output |

Skills use a three-level progressive disclosure system:

1. **Frontmatter** (always loaded): Appears in Claude's system prompt. ~30-50 tokens. This is Claude's entire awareness of the skill until it decides to load it.
2. **SKILL.md body** (loaded on match): Claude reads the full instructions when it determines the skill is relevant to the current task.
3. **References** (loaded on demand): Claude reads linked reference files only when the instructions direct it to.

Bad descriptions mean invisible skills -- if Claude can't determine relevance from the frontmatter alone, the skill never gets loaded.

## Submitting Changes

1. Fork the repository
2. Create a feature branch: `git checkout -b add-skill-name`
3. Test locally by symlinking into `~/.claude/skills/`
4. Submit a pull request

### PR checklist

**Structure:**
- [ ] Folder named in kebab-case
- [ ] `SKILL.md` exists with exact case
- [ ] Folder name matches the `name` field in frontmatter
- [ ] No `README.md` inside the skill folder

**Frontmatter:**
- [ ] `name` and `description` fields present
- [ ] `description` includes both WHAT and WHEN (trigger phrases)
- [ ] `description` is under 1024 characters
- [ ] No XML angle brackets (`<` `>`) in frontmatter
- [ ] Skill name does not contain `claude` or `anthropic`

**Content:**
- [ ] Instructions are specific and actionable
- [ ] Examples of user requests and expected outcomes included
- [ ] Error handling / troubleshooting covered
- [ ] Scripts include docstrings with usage examples
- [ ] Scripts use standard library only, or document dependencies
- [ ] References linked with clear context
- [ ] No secrets, API keys, or personal data

**Testing:**
- [ ] Tested triggering on obvious matching requests
- [ ] Tested triggering on paraphrased requests
- [ ] Verified skill does not trigger on unrelated topics

### Commit messages

Use clear, descriptive commit messages:
- `add: brand-scout skill for domain and handle scouting`
- `fix: improve syllable counting in score_names.py`
- `docs: clarify installation steps`

## Questions?

Open an issue to discuss a new skill idea, ask about the skill format, or get help structuring a skill.
