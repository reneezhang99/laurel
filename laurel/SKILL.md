---
name: laurel
description: Build interfaces in the Laurel style. It has soft #FFFFF1 paper backgrounds, the system font at one weight, four warm olive greys, hairlines instead of boxes, and Phosphor icons. Use it when someone asks for Laurel or "the Laurel look", or wants a quiet, papery, minimal interface for a new app, site, tool or page.
---

# Laurel

Laurel is a quiet interface style: pale yellow paper, the system font (San Francisco on Mac) at weight 400, warm greys and hairlines. It comes from cubby, a video-essay studio. Its sidebar is modelled on laurelschwulst.com.

## Files in this skill

| File | What it is |
| --- | --- |
| `tokens.css` | Every colour, font, spacing, radius and shadow as a CSS variable, plus `.t-*` type classes. |
| `laurel.css` | Component classes. Load it after `tokens.css`. |
| `tokens.json` | The same tokens as data, each with a usage note. |
| `guide.md` | The full style guide: principles, colour roles, type scale, motion, icons, voice. |
| `components.md` | What each component is for, its parts and its rules. |
| `example.html` | Every component on one page, with markup you can copy. |
| `icons/` | 45 Phosphor icons (regular weight) as SVGs that use `fill="currentColor"`. |

Before building anything, read `guide.md` once. Read `components.md` when you use a component.

## How to apply it

1. Copy `tokens.css` and `laurel.css` into the project, or inline them. Load both.
2. Put `class="laurel"` on the app root and give it `background: var(--paper)`.
3. Build from the component classes: `btn` (`--solid`, `--ghost`, `--present`, `--quiet`), `ibtn`, `chip`, `field`, `menu`/`mi`, `toast`, `toolbar`, `sidebar`/`chapters`/`sublist`, `window`, and `window--mac` (Photo Booth). Copy their markup from `example.html`.
4. Build anything new from the tokens alone. Never use a literal colour that isn't in `tokens.css`.
5. For icons, use `@phosphor-icons/react` with the regular weight, or inline an SVG from `icons/`. Size them at 16px in icon buttons, 18px in toolbars, and 14-15px next to text.

## Rules that make it Laurel

- **One typeface, one weight.** Use the system font stack (`--font-sans`, San Francisco first, then Helvetica Neue) at 400 everywhere, with no letter-spacing. Make hierarchy with size and colour only. Never use bold, italics, uppercase labels or serifs. The one exception is a window that imitates a real macOS app, which uses the system font at 600 for its title.
- **The background is `--paper` (#FFFFF1).** `--lemon` (#FEFEBA) is the stronger yellow. Use it for at most one special surface, such as a gate page or a highlighted sidebar. Pure white is only for inputs and chips.
- **Text runs through four greys:** `--ink`, then `--ink-2`, then `--muted`, then `--faint`. Inactive things sit in `--faint` and come up to `--ink` on hover or when current. `--muted` and `--faint` fail body-text contrast, so use them only for small metadata and inactive items.
- **Use lines, not boxes.** Group things with space first, then with one hairline (`--line`, `--line-2`). Draw outlines as inset box-shadows. Don't add cards around everything.
- **No decoration.** No emoji, asterisks, badges, taglines or gradients. The product name appears once, at the top.
- **Every icon is a control.** Each one has a `title` tooltip. Chrome icons can rest in `--faint`.
- **Motion is fast and soft.** Hovers take 0.12-0.18s. Popovers take 0.16s on `--ease`. Layout moves take 0.3s on `--snap`. Buttons press down to `scale(0.97)`. Entrances may overshoot, but exits never do. Honour `prefers-reduced-motion`.
- **Voice.** Names people write are lowercase ("chapter 1"). Controls use sentence case and start with a verb ("Save chapter"). Toasts are one sentence in the past tense ("Photo added to the canvas.").

## Checklist before you hand it over

- The page background is `--paper`, and there is at most one `--lemon` surface.
- Nothing is bold except a macOS-imitation window title.
- Every colour comes from a variable.
- Sentence-length text is in `--ink` or `--ink-2`.
- Every icon button has a `title`.
- There are no decorative symbols.
