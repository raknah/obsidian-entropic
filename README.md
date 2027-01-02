# Entropic

A theme for [Obsidian](https://obsidian.md) that looks like paper, ink and a red pen. Light and dark.

**[See it in use](https://raknah.github.io/entropic/theme.html)**: five real notes in this theme, in light and dark, and how it looks on a phone.

![The same note in light and in dark](images/notes.jpg)

[What it does](#what-it-does) · [Install](#install) · [Highlights](#highlights) · [Change it](#change-it) · [Limits](#limits) · [Credits](#credits)

## What it does

![A note about the Hodgkin-Huxley model scrolls past, and one box is opened](images/notes.gif)

- **Each colour has one job.** Red marks what you can follow and where you are. Ink draws everything that only holds the page together, such as list numbers, folder lines and tables. Gold frames.
- **Paper.** A warm page with a fine grain. The grain can be turned down or off.
- **One left edge.** The icon and the text of a callout, and the text of a highlight, stand on the same line.
- **Callout titles you can read.** In light mode the words are a step darker than the callout's colour. The icon, fill and outline keep the exact colour.
- **Quiet properties.** Every kind of value stands on one grid with the same weight. Tags keep their pill. The buttons for editing show on the row you are on.
- **Links to notes you have not written yet** keep the colour of the text, with a quiet line under them. Point at any link and the accent runs along its line.
- **The end of a note.** With Obsidian's *Backlinks in document* on, the notes that lead here stand below as a plain index: the name on the left, the passage on the right.
- **Two palettes.** *Ink* is the theme's own. *Sienna* has dark blue words and burnt orange links. Choose under *Colour* in Style Settings.
- **Lists of links as a page of contents.** Headings that only link to other notes, such as the notes of a course, are set as one quiet list. *Plain lists of linked headings* in Style Settings turns this off.
- **On a phone** properties are plain rows without a frame, and rows in the side panels are tall enough for a finger. The size of the interface text has a slider of its own there. With [Theme Settings](https://github.com/raknah/obsidian-theme-settings), notes open with their properties folded to one line.

![Two notes on an iPhone, each in light and in dark: the title, the tags and one line that says Properties, then the text](images/phone.webp)

The pictures come from an iPhone simulator, where the buttons at the top and bottom of Obsidian are redrawn after the real ones.

- **Code and formulas.** A code palette for each mode, bold inline code, larger formulas.

![Formulas, a table and code, in light and in dark](images/code.jpg)

- **Canvas.** Cards have their own type: large headings, red bold, thick arrows, and gold frames around groups, which thin less than the cards do as you zoom out.

![A canvas, in light and in dark](images/canvas.jpg)

## Install

Needs Obsidian 1.13 or later.

1. In Obsidian, open *Settings > Appearance*. Beside *Themes*, press *Manage*.
2. Search for **Entropic** and press *Install and use*.

**By hand**: download `theme.css` and `manifest.json` from the [latest release](../../releases/latest) and put them in `<your vault>/.obsidian/themes/Entropic/`. The folder `.obsidian` may be hidden; in Finder on a Mac, press `Cmd+Shift+.` to see it. Choose **Entropic** in *Settings > Appearance > Themes*. If it is not in the list, restart Obsidian.

The theme brings no fonts. The pictures here use Obsidian's own. Note text is set light (weight 300), which suits a serif: choose one in *Settings > Appearance > Font*.

## Highlights

A callout for quotes from books and papers:

```markdown
> [!hl] `p 61` [[Natural selection]]
> I have called this principle, by which each slight variation,
> if useful, is preserved, by the term of Natural Selection.
```

The first line holds a page number and links to concepts. Both are optional. Because the link is inside the callout, the backlinks of the concept show the whole quote.

The line on the left shows how far you have got with it:

![The kinds of highlight, in light and in dark](images/highlights.jpg)

| Line | Meaning | How |
| --- | --- | --- |
| Grey | Not placed yet | `[!hl]` |
| Turquoise, red or green | Captured from a PDF | `[!hl\|idea]`, `[!hl\|important]` or `[!hl\|concept]` |
| Red | Linked to a concept | a `[[link]]` in the first line |
| Gold | In your spaced repetition | `#spaced` anywhere in it |

Gold comes before the others, and a type before a link. Leave an empty line above each highlight, or Obsidian joins it to the callout before it.

The [PDF++](https://github.com/RyotaUshio/obsidian-pdf-plus) plugin can write them for you, with this as a copy template:

```text
> [!hl{{color ? "|"+color : ""}}] `p {{pageLabel}}` {{linkWithDisplay}}
> {{text}}
```

Name its colours *Idea*, *Important* and *Concept*.

## Change it

The theme works alone. With the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin you get over a hundred controls: colours, sizes, spacing, callouts, highlights, tables, canvas. [Theme Settings](https://github.com/raknah/obsidian-theme-settings) shows the same controls as pages instead of one long list.

You can also edit `theme.css`. Every value has a name and a comment at the top of the file, and section 29 says how to add a palette of your own: ten colours for light, ten for dark. An update replaces the file.

## Limits

- Made and tested on a Mac, with Obsidian 1.16. On phones it is used on one iPhone. Not tested on Windows, Linux, Android or tablets.
- PDF export has not been checked.
- Heading 2 is centred in notes. *Left-align H2 headings* in Style Settings changes that.

If something looks wrong, please [open an issue](../../issues) with a picture.

## Related

- [Theme Settings](https://github.com/raknah/obsidian-theme-settings): a settings page for your theme.
- [Julia & MATLAB Live Highlight](https://github.com/raknah/obsidian-julia-matlab-live-highlight): full code colours while you edit, in this theme's palette.
- [Canvas Tools](https://github.com/raknah/obsidian-canvas-tools): styles, portals, find, cards that fit their text and more for the canvas.

## Credits

The underlined tabs follow [Minimal](https://github.com/kepano/obsidian-minimal) by Stephan Ango (MIT licence). The quotes in the pictures are from Charles Darwin, *On the Origin of Species* (1859).

## Licence

[MIT](LICENSE)
