# Laurel components

Every component is a set of CSS classes in `laurel.css`. Markup for each is in `example.html`.

## Button

Text buttons in four strengths: solid ink for the one action that matters, ghost for its alternative, present for the top-bar call to action, quiet for footers and toolbars.

**Classes:** `.btn` plus one of `.btn--solid`, `.btn--ghost`, `.btn--present`, `.btn--quiet`. Add `.is-open` to a quiet button whose popover is open.

**Use**
- At most one `btn--solid` in view. It is `ink` with `surface` text (11:1), height 32px, `radius-md`, 13px.
- `btn--ghost` draws its outline as an inset `line-2` shadow, never a border, so it never shifts layout.
- `btn--quiet` rests in `muted` and brightens to `ink-2` on `hover`. Use it for things you reach for occasionally (Save chapter, Background, Copy timestamps).
- Every button presses to `scale(0.97)` on `:active` in 0.12s.
- Icons sit before the label at 14-15px, Phosphor regular, gap 7-8px.

**Copy:** sentence case, the verb first, exactly what happens ("Save chapter", "Share a window or screen"). After the action, swap the label briefly ("Saved") instead of a toast when the button itself is the feedback.

**Consumer provides:** the `<button>` element, its label and an optional inline SVG icon with `class="icon"`.

## IconButton

A square, borderless button holding one 16px Phosphor icon: the main control of the Laurel interface.

**Classes:** `.ibtn` (34px, `radius-md`), `.ibtn--sm` (22px, `radius-xs`, for row menus), `.ibtn--faint` (icon in `faint`, for affordances that should nearly disappear, like "new chapter"), `.is-active` for a toggled state.

**Use**
- Icon colour is `ink-2`, going to `ink` on hover with a `hover` fill. Toggled: `active` fill.
- Always give it a `title` (the tooltip names the action and its shortcut: "Show chapters  S").
- Row-level menus (the "…" on a list row) stay at `opacity: 0` until the row is hovered, then fade in over 0.12s.
- In presentation mode, chrome icons hide entirely and reappear only when the pointer reaches their corner.

**Consumer provides:** the icon SVG (from the Icons group, `fill: currentColor`) and the `title`.

## Chip

A small white pill for picking one word or tag from a set.

**Classes:** `.chips` (the wrapping row, 4px gap) and `.chip`; `.is-strong` outlines it in `ink-2` to mark the less common or recommended option.

**Use:** `white` fill so it lifts off paper, `line-2` inset outline, `radius-pill`, 13px `ink`. Hover fills with `active`. Lowercase content.

## Menu

The popover list behind every "…" and every toolbar choice: a solid `panel` card with `shadow-lg`, 12px corners and 32px rows.

**Parts:** `.menu` (card, 6px padding, min 210px wide), `.mi` (row; first `<span>` is the label, optional `.mi__hint` on the right), `.mi__icon` (15px icon before the label, `ink-2`), `.menu__label` (11.5px `muted` group heading), `.divider` (`line` hairline).

**States:** hover `hover` fill; current choice `.is-active` (`active` fill, no checkmark); `:disabled` at 40% opacity with a hint saying why ("select first"); `.is-danger` in `danger` for destructive rows, always last, after a divider.

**Motion:** opens with `laurel-pop`, 0.16s `--ease`, from 97% scale and 2px down, origin toward its trigger. No close animation.

**Copy:** sentence case, verbs first. Hints are the keyboard shortcut or the count ("step 2"). Confirm destructive actions in words that name the thing and how to undo ("Delete “intro” and the 12 items on it? You can undo with ⌘Z.").

## Toast

A short ink-coloured note that confirms something just happened, centred near the bottom of the screen.

**Class:** `.toast`. Position it yourself: fixed, centred, 84px from the bottom (above the toolbar).

**Use:** `ink` fill, `surface` text, 13px, 11px corners, `shadow-lg`, max 440px. Fades up 6px in 0.22s and leaves after about 2.4s. One at a time; a new one replaces the old.

**Copy:** one plain sentence in past tense describing the result, with the user's own names in curly quotes. No "Success!", no emoji, no exclamation marks.

## Toolbar

A frosted floating bar of 38px icon buttons, centred at the bottom of a canvas.

**Parts:** `.toolbar` (`panel-glass` with an 18px backdrop blur, `radius-xl`, `shadow`, 5px padding, 2px gaps), `.ibtn` children, `.toolbar__sep` (a 1×18px `line-2` rule between groups).

**Use:** tools first, then insertables, then media. The current tool is `.is-active`. Icons 18px. Place it 18px from the bottom edge. The zoom control uses the same glass recipe at 28px buttons in the bottom-right corner.

## Sidebar

The left navigation, after laurelschwulst.com: big quiet titles on pale yellow paper, the current one in ink, the rest faded back.

**Parts:** `.sidebar` (`paper` ground, or `lemon` for a stronger sidebar; 24px left gutter), `.sidebar__head` (brand word + toggle), `.sidebar__brand` (15px, the only branding), `.chapters` list of `.chapter` items with a `.chapter__name` button (20px, `faint` → `ink` when hovered or `.is-active`, 0.18s), `.sublist` (the current chapter's items hanging off a single `line` hairline; `.is-active` row gets an `ink` tick on that hairline).

**Rules**
- No numbers, carets, counts or icons in the list. Order and the faint/ink contrast carry the structure.
- Only the current chapter shows its sub-items. Never fold them behind a "2 views" toggle.
- Names are lowercase, written by the person; defaults read "chapter 1", "chapter 2".
- The toggle icon is `faint`. While presenting it is invisible until the pointer reaches its corner.
- Footer actions are `btn--quiet`.

## Window

A small floating window with grey traffic-light dots, for anything that opens over the canvas: Finder, a browser, a sticky note.

**Parts:** `.window` (white, `radius-lg`, `shadow-window`), `.window__bar` (30px, `panel`, `line` bottom border), `.window__dots` (three 10px `line-2` dots; the first becomes the close button), `.window__title` (12px `muted`, centred), `.window__body`.

**Behaviour:** drag by the bar; resize from any edge (6px strips) or corner (14px squares). Layout changes animate transform, width and height in 0.3s `--snap`; dragging turns transitions off. A sticky note is a window painted in a `note-*` colour with 4px corners and a translucent bar.

For a window that copies a real macOS app, use `window--mac` (see PhotoBooth).

## PhotoBooth

A camera window that deliberately copies macOS Photo Booth: white title bar, coloured traffic lights, grey control bar, blue segmented control, red shutter.

**Parts:** `.window.window--mac` (system font, `mac-chrome` body), `.booth__view` (the video, `object-fit: cover`), `.booth__controls` (62px, three columns), `.booth__seg` (layout choices, the current one in `mac-select`), `.booth__shutter` (48px `shutter` disc), `.booth__effects` (96×24 grey button).

**Rules**
- This is the one place Laurel leaves Helvetica Neue and weight 400: the title is the system font at 600 so it reads as the real app.
- It keeps its frame while presenting. Never strip it to a bare video.
- It opens centred at about 56% of the screen width (max 760px, 16:9 video), growing from 18% scale with a slight overshoot: 0.55s `cubic-bezier(0.2, 1.35, 0.4, 1)`. It closes by shrinking back faster (0.24s, no overshoot).
- No photo strip under the video.
