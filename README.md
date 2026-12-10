# maz-design

A Claude skill holding my design system and UX rules. It is generic: spacing, type, corners, colour principles, motion, haptics, feedback, UX laws and a test checklist. Products keep their own brand rules separately, and those override this skill.

- `SKILL.md`: how Claude uses it, precedence, and how new lessons are added.
- `core/`: the rules, one topic per file.
- `templates/PROJECT-RULES.md`: starting point for a project's own design rules.
- `docs/PROJECT-BRIEF.md`: what this project is for and how it grows.

## Install

```bash
git clone git@github.com:mazghul/maz-design.git ~/Work/Skills/maz-design
ln -s ~/Work/Skills/maz-design ~/.claude/skills/maz-design
```

Claude Code then loads it as the `maz-design` skill in every project.

## Grow it

Send Claude a video, reel or note and say "add this to maz-design". It writes the rule, saves the source, commits and pushes.
