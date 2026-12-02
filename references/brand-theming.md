# Brand theming

A brand becomes eight tokens in one CSS block. Everything else is derived
from them, so changing brand never means touching a component.

## The tokens

- `--bg`: slide background. Usually the brand's darkest primary color,
  or white for a light deck.
- `--bg-glow`: the soft radial glow on the background. A slightly
  lighter shade of `--bg` (slightly darker for a light deck).
- `--text`: headlines and body. Highest contrast against `--bg`.
- `--text-muted`: eyebrows, subtitles, card body, footer.
- `--accent`: the brand's signature color. Headline accent, active dot,
  card borders, labels.
- `--accent-2`, `--accent-3`: second and third card or category colors.
- `--font`: the brand font first, then a safe fallback stack.

```css
/* THEME START: swap this block to rebrand */
:root {
    --bg:         #0E1726;
    --bg-glow:    #1B3A5C;
    --text:       #FFFFFF;
    --text-muted: #C3CCD8;
    --accent:     #5EEAD4;
    --accent-2:   #93C5FD;
    --accent-3:   #FCD34D;
    --font:       'Helvetica Neue', Arial, sans-serif;
}
/* THEME END */
```

The templates derive the rest from these. Don't edit the derived block:

```css
:root {
    --surface: color-mix(in srgb, var(--text) 4%, transparent);
    --line:    color-mix(in srgb, var(--accent) 22%, transparent);
    --tint:    color-mix(in srgb, var(--accent) 12%, transparent);
}
```

Need more than three category colors? Add `--accent-4` and up to the
theme block. Never inline a color in a component.

## Where the values come from

Try these in order and confirm the result with the user.

1. **`brand.md` already exists.** Use it. Don't ask again.
2. **A brand guide (PDF or web page).** Take hex codes, font names,
   footer or legal text, and any headline rules straight from it. Quote
   the values, don't eyeball them from a screenshot.
3. **A PowerPoint template (`.pptx` or `.potx`).** It's a zip file. The
   theme colors and fonts live in `ppt/theme/theme1.xml`:

   ```bash
   python3 - template.potx <<'EOF'
   import re, sys, zipfile
   xml = zipfile.ZipFile(sys.argv[1]).read(
       'ppt/theme/theme1.xml').decode('utf-8')
   slots = r'dk1|lt1|dk2|lt2|accent[1-6]'
   for name, body in re.findall(
           rf'<a:({slots})>(.*?)</a:\1>', xml, re.S):
       hexes = re.findall(r'(?:val|lastClr)="([0-9A-Fa-f]{6})"', body)
       print(f'{name:8} #{hexes[-1]}')
   fonts = re.findall(r'<a:latin typeface="([^"]*)"', xml)
   print('headings:', fonts[0], '| body:', fonts[1])
   EOF
   ```

   Map `accent1` to `--accent`, `accent2` and `accent3` to the others,
   the dark slot to `--bg`, and the light slot to `--text`. Don't trust
   the slot names: some templates put white in `dk1`. Look at the actual
   hex values to decide which one is dark.
4. **The brand's website.** Open dev tools, inspect `:root` for CSS
   custom properties, and read `font-family` from headings and body.
5. **Nothing.** Use the template defaults and tell the user.

## Write a brand.md

Save the result next to the deck, or at the project root to share it
across decks. The next deck reads it instead of asking again.

````markdown
# Brand: <name>

Source: <where these values came from>

## Theme block

```css
/* THEME START: swap this block to rebrand */
:root {
    --bg: #......;
    ...
}
/* THEME END */
```

## Headline treatment

Accent color first, then text color.

## Footer

(c) {year} <Company>. All rights reserved.
<Any confidentiality line, internal decks only>

## Fonts

Primary: <font>. Fallback: <stack>.
Installed on presenting machines: yes / no.
Font file shipped with decks: assets/fonts/<file>.woff2 (or none)

## Logo

assets/<logo file>, and which slides it appears on.
````

## Rules

- **Accent is for emphasis.** The first part of a two-tone headline,
  active states, card top borders, small labels. If everything is the
  accent color, nothing stands out.
- **Contrast.** Body text should be at least 4.5:1 against `--bg`.
  Projectors wash colors out, so aim higher than you think you need.
- **Light decks** work as is because the tokens are semantic: `--bg`
  white, `--text` near black, `--bg-glow` a faint shade of the
  background.
- **Fonts.**
  - Installed on every presenting machine:
    `--font: 'Brand Sans', 'Helvetica Neue', Arial, sans-serif;`
  - Not installed: ship it next to the deck and load it locally.

    ```css
    @font-face {
        font-family: 'Brand Sans';
        src: url('assets/fonts/brand-sans.woff2') format('woff2');
        font-weight: 100 900;
    }
    ```

  - Single-file decks: use a system font stack, or embed the font as a
    base64 data URI (it makes the file much bigger).
  - Check the font license allows embedding before you share a deck
    that carries the font file.
- **Footer year.** Write `<span data-year></span>` and let the template
  script fill it in. Never hardcode the year.
