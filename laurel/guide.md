# Laurel

Quiet yellow paper, the system font and hairlines. Laurel is the look of cubby, Renee's video-essay studio, written down so any new app can start with it. It is named after the designer Laurel Schwulst, whose site the sidebar is modelled on.

## Principles

1. **Quiet by default.** Chrome sits back in `faint` and `muted` and comes forward to `ink` only when it is current or hovered. If nothing is happening, almost nothing should be visible.
2. **One typeface, one weight.** The system font at 400 for everything: titles, buttons, labels. Hierarchy comes from size and colour, never from bold, italics or capitals. No serifs in the interface.
3. **Paper, not glass.** Grounds are warm and slightly yellow (`paper`, `lemon`, `surface`). Pure white is reserved for things you type into.
4. **Lines instead of boxes.** Group things with spacing and, when you must, one hairline (`line`, `line-2`). Borders are inset shadows, so they never move layout.
5. **No decoration.** No symbols, asterisks, emoji, taglines or badges. The only branding is the product's name, once, at the top.
6. **Fast and soft motion.** Things ease out quickly and settle. Nothing over 0.6s except a deliberate entrance.

## Colour

| Role | Token | Notes |
| --- | --- | --- |
| Main background | `paper` #fffff1 | Every page, canvas and document. |
| Stronger yellow | `lemon` #fefeba | One special surface at a time: a gate or sign-in page, a highlighted sidebar. |
| App frame, text on ink | `surface` #f5f5f0 | |
| Floating cards | `panel` #fcfcf9, `panel-glass` | Menus; frosted toolbars. |
| Text | `ink` #373727 → `ink-2` #565646 → `muted` #8c8c7e → `faint` #b9b9aa | Four steps of one warm olive-grey. |
| Hairlines and fills | `line`, `line-2`, `hover`, `active` | All `ink` at low alpha, so they tint with any ground. |
| Destructive | `danger` #9a4a32 | A rust, used only for delete and errors. |

Colour in content (sticky notes `note-*`, folders `folder-*`) is bright and flat. Colour in chrome is never more than the greys above. The macOS tokens (`mac-*`, `shutter`) exist only for the Photo Booth window.

**Contrast:** `ink` (12:1) and `ink-2` (7.4:1) pass on every ground. `muted` is 3.4:1 on paper: use it only for 11-13px metadata and hints. `faint` is 2:1 on purpose, for inactive items that must brighten on hover. Never set a sentence someone needs to read in either.

## Type

Family `sans`: `-apple-system, BlinkMacSystemFont, 'Helvetica Neue', Helvetica, Arial, sans-serif`, weight 400 only. This is the same stack laurelschwulst.com uses. On Mac and iOS it shows San Francisco, with Helvetica Neue as the fallback. There are no files to load.

| Style | Size / line | Use |
| --- | --- | --- |
| `chapter` | 20 / 1.2 | Sidebar titles, section heads |
| `title` | 15 / 1.35 | Brand word, project name |
| `body` | 15 / 1.4 | Running text |
| `menu` | 13.5 | Menu rows, present button |
| `control` | 13 / 1.4 | Buttons, chips, toasts |
| `caption` | 12.5 | Quiet buttons, sub-lists |
| `label` | 11.5 | Menu headings, hints (sentence case) |
| `meta` | 11 | Times and counts, tabular numbers |

No letter-spacing and no font smoothing: let the system font render as it is. Wrap long titles with `text-wrap: pretty`.

## Spacing, radius, depth

Spacing is tight: 2px between toolbar buttons, 6-10px inside menus, 24px sidebar gutter, 32px above a list. Radii step 6 / 7 / 9 / 12 / 14: 7 for rows, 9 for buttons, 12 for anything that floats. Shadows are a 1px `ink` ring plus a long, soft, low drop (`shadow`, `shadow-lg`, `shadow-window`).

## Motion

| Name | Curve | Use |
| --- | --- | --- |
| `--ease` | cubic-bezier(0.2, 0.7, 0.2, 1) | Popovers (0.16s), toasts (0.22s) |
| `--snap` | cubic-bezier(0.32, 0.72, 0, 1) | Windows moving or resizing between layouts (0.3s) |
| `--ease-io` | cubic-bezier(0.65, 0, 0.35, 1) | Panels sliding the canvas aside (0.45s) |

Hover colour changes take 0.12-0.18s. Presses scale to 0.94-0.97. Entrances may overshoot (the camera window grows from 18% with `cubic-bezier(0.2, 1.35, 0.4, 1)`); exits never do and are faster. Respect `prefers-reduced-motion`.

## Iconography

Icons are [Phosphor](https://phosphoricons.com), **regular** weight, 16px in icon buttons (18px in the toolbar, 14-15px beside text), coloured `ink-2` through `currentColor`. The `icons/` folder holds the 45 cubby uses, as 256×256 SVGs filled `currentColor`. In code, prefer the `@phosphor-icons/react` package with the same names. Never add icons as decoration. An icon is always a control, and the control always has a tooltip.

## Voice

Lowercase and friendly where the person is writing (project and chapter names, "hi, what's the password :)"); sentence case for controls ("Save chapter", "Update chapter"). Say exactly what happens. Toasts are one past-tense sentence ("Photo added to the canvas."). Confirmations name the thing and how to undo it.

## Using Laurel in a new app

1. Load `tokens.css` and `laurel.css`.
2. Put `class="laurel"` on the app root and set its background to `var(--paper)`.
3. Build with the classes in Components (`btn`, `ibtn`, `menu`/`mi`, `toast`, `toolbar`, `sidebar`/`chapters`/`sublist`, `window`, `window--mac`). Anything new: compose it from the tokens and keep to the principles above.

