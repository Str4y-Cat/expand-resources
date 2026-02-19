# Utilities

Utilities are standalone scripts or stylesheets that don't belong to a specific component. They are typically page-specific enhancements or integrations with no associated Liquid template.

## Available Utilities

| File | Description |
|------|-------------|
| `checkout.js` | Checkout page enhancements |

## Components vs. Utilities

| | Component | Utility |
|-|-----------|---------|
| Has a Liquid file | Yes | No |
| Reusable across themes | Yes | Sometimes |
| Has SCSS | Often | Rarely |
| Has JS | Sometimes | Usually |

If something has a Liquid file, it is a component. If it is a standalone script or stylesheet with no template, it belongs here.

## Adding a Utility

1. Drop the file into `library/utilities/`
2. Add a row to the table above and to the table in `library/README.md`
3. To use it in a project, copy the file to `active/` and import it in `script.js`
