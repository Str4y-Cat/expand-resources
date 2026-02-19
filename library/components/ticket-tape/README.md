# Ticket Tape

A horizontally scrolling announcement banner, typically used at the top of the page for promotions or messaging.

## Files

| File | Install location |
|------|-----------------|
| `ticket-tape.liquid` | `snippets/ticket-tape.liquid` |
| `_ticket-tape.scss` | *(imported via `active/styles.scss`)* |
| `_ticket-tape.js` | *(imported via `active/script.js`)* |

## Dependencies

- `base/scss/_vars.scss` — uses colour and spacing variables

## Installation

1. Copy this folder to `active/`
2. In `active/styles.scss`, add:
   ```scss
   @import 'ticket-tape/ticket-tape';
   ```
3. In `active/script.js`, add:
   ```js
   import './ticket-tape/ticket-tape.js';
   ```
4. Copy `ticket-tape.liquid` to your theme's `snippets/` folder
5. Render it in your theme layout where needed:
   ```liquid
   {% render 'ticket-tape' %}
   ```
