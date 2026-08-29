# Toolkit

Reusable agent skills.

## Structure

```text
skills/
  <skill-name>/
    SKILL.md
README.md
```

## Included skills

- `validated-planning`: writes a plan to `docs/plans/`, validates it with `reviewer`, consults `oracle`, resolves unclear points with `scout`, restructures the work into gated incremental phases, and requires final reviewer revalidation after implementation.
