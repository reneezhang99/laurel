# Laurel

Quiet yellow paper, the system font and hairlines.

Laurel is a small design system and [Claude skill](https://docs.claude.com/en/docs/claude-code/skills) for making apps feel clean, warm and considered. Soft colours, tidy typography, simple icons and just enough personality. It grew out of cubby, a studio for making video essays, and is named after Laurel Schwulst, whose website inspired the sidebar.

![Laurel components on #FFFFF1 paper](preview.png)

## What it looks like

- **Paper:** a soft, barely-yellow `#FFFFF1` background, with a stronger `#FEFEBA` saved for one special surface.
- **One typeface, one weight:** the system font (San Francisco on Mac, as on laurelschwulst.com) at 400 everywhere. Hierarchy comes from size and four warm olive greys (`#373727`, `#565646`, `#8C8C7E`, `#B9B9AA`).
- **Lines, not boxes:** space first, then a single hairline.
- **Phosphor icons** in the regular weight. Every icon is a control.
- **Fast, soft motion:** popovers open in 0.16s and layouts settle in 0.3s.

## Use it with Claude

Install the skill, then ask Claude for "a Laurel app", or "use Laurel" when you start something new.

**Claude Code:** run this inside Claude Code:

```
/plugin install laurel --marketplace reneezhang99/laurel
```

Or, for any agent that reads skills:

```sh
npx skills add reneezhang99/laurel
```

**Claude apps:** download [`laurel-skill.zip`](https://github.com/reneezhang99/laurel/releases/latest/download/laurel-skill.zip) and upload it under Settings → Capabilities → Skills.

## Use it in your own code

Link the two stylesheets and put `class="laurel"` on your app root:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/reneezhang99/laurel@v1.0.0/laurel/tokens.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/reneezhang99/laurel@v1.0.0/laurel/laurel.css">

<body class="laurel" style="background: var(--paper)">
  <button class="btn btn--solid">Save chapter</button>
</body>
```

Then build from the classes (`btn`, `ibtn`, `chip`, `field`, `menu`/`mi`, `toast`, `toolbar`, `sidebar`/`chapters`/`sublist`, `window`, `window--mac`). Copy their markup from [`laurel/example.html`](laurel/example.html).

## What's inside

| File | |
| --- | --- |
| [`laurel/SKILL.md`](laurel/SKILL.md) | The skill: how Claude should apply Laurel |
| [`laurel/guide.md`](laurel/guide.md) | The style guide: principles, colour, type, spacing, motion, icons, voice |
| [`laurel/components.md`](laurel/components.md) | Each component's parts and rules |
| [`laurel/tokens.css`](laurel/tokens.css) | CSS variables and `.t-*` type classes |
| [`laurel/laurel.css`](laurel/laurel.css) | Component classes |
| [`laurel/tokens.json`](laurel/tokens.json) | Tokens as data, each with a usage note |
| [`laurel/example.html`](laurel/example.html) | Every component on one page |
| [`laurel/icons/`](laurel/icons) | 45 Phosphor icons that use `currentColor` |

## Notes

- The font stack is `-apple-system`, then Helvetica Neue, Helvetica and Arial, the same as laurelschwulst.com. No font files are included.
- There is only a light theme.
- The `--muted` and `--faint` greys are deliberately low contrast. Keep them for small metadata and inactive items.

## License

MIT. The icons are from [Phosphor Icons](https://phosphoricons.com) (MIT, © Phosphor Icons).
