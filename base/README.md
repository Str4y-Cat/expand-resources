# Base

These files are the foundation of every theme and are always included. They are not components — they provide the shared variables, typography rules, and global resets that everything else builds on.

## Files

| File | Purpose |
|------|---------|
| `scss/_vars.scss` | Brand colours, spacing scale, breakpoints, font stacks |
| `scss/_typography.scss` | Base heading and body type styles |
| `scss/_global.scss` | CSS reset and site-wide defaults |

## Convention

- Update `_vars.scss` first at the start of every new project — everything else references these values
- Do not add component-specific styles here; keep base lean and project-agnostic
- If a style truly applies site-wide and is not tied to a component, it belongs in `_global.scss`
