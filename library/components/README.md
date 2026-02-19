# Components

Each component lives in its own folder containing everything it needs — SCSS, JS, and Liquid files. Nothing here is compiled until you copy a component into `active/`.

## Install Process

1. Copy the component folder from `library/components/[component-name]/` to `active/`
2. In `active/styles.scss`, add:
   ```scss
   @import '[component-name]/[component-name]';
   ```
3. If the component has a JS file, add to `active/script.js`:
   ```js
   import './[component-name]/[component-name].js';
   ```
4. Copy Liquid files to your theme:
   - Files marked `install → sections/` go to your theme's `sections/` folder
   - Files marked `install → snippets/` go to your theme's `snippets/` folder

Check the individual component README for any dependencies before installing.

## Creating a New Component

1. Create a new folder: `library/components/[component-name]/`
2. Add your files using this naming convention:
   - `[component-name].liquid` (repeat for each Liquid file if there are multiple)
   - `_[component-name].scss`
   - `_[component-name].js` (if needed)
3. Add a `README.md` — use any existing component README as a template
4. Add a row for the component in `library/README.md`
