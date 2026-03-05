# Mossbot Skills

This repo holds OpenClaw/Codex **skills**: small, self-contained packages that teach the agent specific workflows or domain knowledge.

## Structure
```
skills/
  <skill-name>/
    SKILL.md
    scripts/      # optional
    references/   # optional
    assets/       # optional
```

## Quick start
1. Create a folder under `skills/` using lowercase + hyphens.
2. Add `SKILL.md` with YAML frontmatter (`name`, `description`).
3. Add any optional `scripts/`, `references/`, or `assets/`.

## Example
See `skills/sample-skill/` for a minimal template.
