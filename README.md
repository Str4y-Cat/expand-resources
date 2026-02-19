# Resources

This folder is the starting point for all Expand theme projects. It contains the foundational SCSS and JS compiled into the theme, and a library of reusable components that can be pulled in on a per-project basis.

## Folder Structure

```
resources/
├── active/     ← compiled by Prepros; only files in use in this theme live here
├── base/       ← foundational SCSS always included in every project
└── library/    ← available components and utilities; nothing here is compiled
```

## Quick Start (New Project)

1. Copy this `resources/` folder into your theme project root
2. Open Prepros and add two compile tasks:
   - `active/styles.scss` → `assets/style.css`
   - `active/script.js` → `assets/script.js`
3. Open `base/scss/_vars.scss` and update with the project's brand variables
4. Browse `library/components/` for components you need and follow the install steps in each component's README

## Adding a Component

View the `[install process](./library/components/README.md)`

## Contributing a New Component

Built something reusable on a project? Add it to the library so the whole team benefits.
See `[component creation convention](library/components/README.md)`
