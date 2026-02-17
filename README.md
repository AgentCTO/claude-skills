# ClaudeSkills

![ClaudeSkills](agentcto-claude-skills.jpg)

An open-source collection of skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview).

Skills are self-contained folders with a `SKILL.md` file that extend what Claude can do. Claude loads them automatically when relevant, or you invoke them directly with `/skill-name`. Each skill can include helper scripts, reference documents, and assets alongside its instructions.

This repo follows the [Agent Skills open standard](https://github.com/agentskills/agentskills) maintained by Anthropic.

## Available Skills

| Skill | Description |
|-------|-------------|
| [brand-scout](skills/brand-scout/) | Scouts and secures your brand's digital presence -- domain names, social media handles, and branding direction. Includes scripts for name scoring, domain checking, and handle availability. |
| [jest-test](skills/jest-test/) | Writes, reviews, and improves Jest tests following best practices for TypeScript and JavaScript. Covers matchers, async testing, mocking strategies, data-driven tests, and anti-pattern detection. |
| [llms-txt](skills/llms-txt/) | Generates, validates, and optimizes llms.txt files that make websites and documentation LLM-friendly. Handles companion files (llms-full.txt, llms-small.txt) and strategic advice on implementation patterns. |
| [incremental-writes](skills/incremental-writes/) | Decomposes large file writes into multiple targeted edits to avoid token overflows and opaque diffs. Enforces skeleton-first creation and StrReplace-only edits for existing files. |
| [type-craft](skills/type-craft/) | Builds mathematically-grounded CSS typography and layout systems. Generates type scales, spacing tokens, font pairings, and accessible color schemes as production-ready custom properties. |

## Installation

Clone the repo and symlink skills into your personal skills directory (`~/.claude/skills/`):

```bash
git clone https://github.com/AgentCTO/claude-skills.git
cd ClaudeSkills

# Install a single skill
ln -s "$(pwd)/skills/brand-scout" ~/.claude/skills/brand-scout

# Or install all skills
for skill in skills/*/; do
  ln -s "$(pwd)/$skill" ~/.claude/skills/"$(basename "$skill")"
done
```

Symlinked skills stay in sync with the repo -- `git pull` updates them automatically.

Skills can also live at the project level (`.claude/skills/`) or be installed as plugins. See Anthropic's [skill locations documentation](https://docs.anthropic.com/en/docs/claude-code/skills#where-skills-live) for details on where skills can live and how priority works across levels.

Verify a symlink resolves correctly:

```bash
ls -la ~/.claude/skills/brand-scout/SKILL.md
```

To uninstall a skill, remove the symlink:

```bash
rm ~/.claude/skills/brand-scout
```

Most skills use only Python's standard library. When a skill requires external packages, it will be noted in the script's docstring.

## Contributing

New skills, improvements to existing ones, and bug fixes are all welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines and the [skill template](templates/SKILL_TEMPLATE.md) as a starting point.

## Resources

- [Extend Claude with skills](https://docs.anthropic.com/en/docs/claude-code/skills) -- Official Claude Code skills documentation
- [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) -- How skills work across the Claude platform
- [The Complete Guide to Building Skills for Claude (PDF)](https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf) -- Anthropic's comprehensive authoring guide
- [anthropics/skills](https://github.com/anthropics/skills) -- Anthropic's official example skills repository

## License

MIT License. See [LICENSE](LICENSE) for details.
