# Active

This folder contains only the files actively compiled and used in the current theme. If a file is here, it is in use. If it is not in use, it should not be here.

## Compilation (Prepros)

Prepros watches two entry points in this folder:

| Source        | Output             |
| ------------- | ------------------ |
| `styles.scss` | `assets/style.css` |
| `script.js`   | `assets/script.js` |

## Folder Contents

- `styles.scss` — SCSS entry point; imports base and any active components
- `script.js` — JS entry point; imports base and any active components
- `scss/` — theme-specific SCSS that does not belong to a component (e.g. page-level overrides)
- `js/` — theme-specific js that does not belong to a component (e.g. page-level overrides)
- `components/` — active components

## Adding a Component from the Library

1. Copy the component folder from `library/components/[component-name]/` into this `active/components/` folder
2. In `styles.scss`, add: `@import './componets/[component-name]/[component-name]';`
3. If the component has a JS file, add to `script.js`: `import '.components/[component-name]/[component-name].js';`
4. Copy the component's Liquid file(s) to the correct folder in your theme — check the component's README for where each file goes
