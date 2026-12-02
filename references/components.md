# Components

Every pattern here uses theme tokens only. The full working CSS is in the
templates; this file explains what each piece is for and how to use it.

## Canvas

Every slide is a fixed 1920x1080 canvas, centered and scaled to fit the
window by a few lines of JS. Design in px against that canvas.

```css
html, body { height: 100%; overflow: hidden; background: var(--bg); }

.slide-container {
    position: absolute; left: 50%; top: 50%;
    width: 1920px; height: 1080px;
    transform: translate(-50%, -50%) scale(var(--scale, 1));
    display: flex; flex-direction: column;
    padding: 64px 100px 72px;
    overflow: hidden;
}
```

```js
function fit() {
    const s = Math.min(innerWidth / 1920, innerHeight / 1080);
    document.documentElement.style.setProperty('--scale', s);
}
addEventListener('resize', fit);
fit();
```

Background: one radial glow plus a faint dot grid. The grid sits on
`::before` with `pointer-events: none`; content sits above it with
`position: relative; z-index: 1`. Title slides can add a second glow.

## Layout, top to bottom

1. `.eyebrow`: deck context, all caps, letter spaced.
   `Deck Name &nbsp;|&nbsp; Section &nbsp;|&nbsp; 2026`
2. `.main-content`: `flex: 1`, content centered vertically.
3. `.bottom-bar`: prev button (or author card on the title slide),
   footer text, slide number, next button.

Plus `.slide-dots`, fixed to the right edge, vertically centered.

## Type scale

| Element                 | Size  | Weight | Notes                    |
| ----------------------- | ----- | ------ | ------------------------ |
| Title slide headline    | 108px | 800    | line-height 1.05         |
| Statement headline      | 96px  | 800    | line-height 1.05         |
| Content slide heading   | 56px  | 800    | when cards fill the rest |
| Card title              | 40px  | 800    |                          |
| Subtitle                | 26px  | 400    | muted, line-height 1.5   |
| Card body               | 20px  | 400    | muted, line-height 1.6   |
| Pill                    | 17px  | 400    |                          |
| Eyebrow                 | 15px  | 700    | caps, letter-spacing 3px |
| Card label              | 13px  | 700    | caps, letter-spacing 2px |
| Footer text             | 12px  | 400    | muted, opacity 0.5       |

## Two-tone headline

The base headline color is `--text`. Wrap the first part in `.accent`.

```html
<!-- Right: accent first -->
<h1><span class="accent">AI at</span> every stage</h1>

<!-- Wrong: flips the order -->
<h1>AI at <span class="accent">every stage</span></h1>
```

Statement slides use two short lines: a punchy phrase in the accent,
then a complementary line in the text color.

## Title slide

Headline in two lines (each animates in separately), a muted subtitle,
a short accent divider, and an author card in the bottom bar in place of
the Prev button. See `templates/multi-file/slide_01_title.html`.

## Cards (2 or 3 columns)

Each card has a colored top border, an all caps label, a title, and
short body text. A large faint number in the corner is decoration.

```html
<div class="cards">
    <div class="card" data-num="01">
        <div class="card-label">01 &mdash; Label</div>
        <div class="card-title">Card title</div>
        <div class="card-text">One or two lines of support.</div>
    </div>
    <div class="card c2" data-num="02">...</div>
    <div class="card c3" data-num="03">...</div>
</div>
```

The color comes from one local variable, so a card's border, label,
and watermark always match:

```css
.card    { --c: var(--accent); border-top: 3px solid var(--c); }
.card.c2 { --c: var(--accent-2); }
.card.c3 { --c: var(--accent-3); }
.card::before {
    content: attr(data-num);
    color: color-mix(in srgb, var(--c) 6%, transparent);
}
```

## Pills, tooltips, and a legend

Pills list tools, products, or features inside a card. They're top
aligned, not bold, and lift on hover. When pill color means a category,
add a legend under the cards.

```html
<div class="pills">
    <div class="pill" data-tip="Built in">Tool A</div>
    <div class="pill c2" data-tip="Partner">Tool B</div>
</div>

<div class="legend">
    <div class="legend-item"><i class="legend-dot"></i>Built in</div>
    <div class="legend-item"><i class="legend-dot c2"></i>Partner</div>
</div>
```

```css
.pill {
    --c: var(--accent);
    position: relative;
    display: inline-flex; align-items: center;
    padding: 9px 20px; border-radius: 24px;
    font-size: 17px; line-height: 1; white-space: nowrap;
    background: color-mix(in srgb, var(--c) 12%, transparent);
    border: 1px solid color-mix(in srgb, var(--c) 45%, transparent);
    transition: background .2s, border-color .2s, box-shadow .2s,
                transform .15s;
}
.pill:hover {
    background: color-mix(in srgb, var(--c) 28%, transparent);
    border-color: var(--c);
    box-shadow: 0 0 12px color-mix(in srgb, var(--c) 30%, transparent);
    transform: translateY(-2px);
}
.pill.c2, .legend-dot.c2 { --c: var(--accent-2); }
.pill.c3, .legend-dot.c3 { --c: var(--accent-3); }

.pill[data-tip]::after {
    content: attr(data-tip);
    position: absolute; bottom: calc(100% + 8px); left: 50%;
    transform: translateX(-50%) scale(.95);
    padding: 6px 14px; border-radius: 6px;
    background: var(--bg); border: 1px solid var(--c); color: var(--c);
    font-size: 13px; font-weight: 500; white-space: nowrap;
    pointer-events: none; opacity: 0; z-index: 100;
    transition: opacity .15s, transform .15s;
}
.pill[data-tip]:hover::after {
    opacity: 1; transform: translateX(-50%) scale(1);
}

.legend { display: flex; gap: 32px; margin-top: 16px; }
.legend-item {
    display: flex; align-items: center; gap: 8px;
    font-size: 13px; color: var(--text-muted);
}
.legend-dot {
    --c: var(--accent);
    width: 10px; height: 10px; border-radius: 50%; background: var(--c);
}
```

Tooltips get clipped inside a card with `overflow: hidden` (the
watermark cards). Put pills in cards without it, or drop the watermark.

## Navigation

- **Dots:** one per slide on the right edge. The active one is the
  accent color and slightly larger.
- **Bottom bar:** Prev, footer text, `02 / 06`, Next.
- **Keys:** right and left arrows, plus PageDown and PageUp, which is
  what most presentation clickers send.
- **Ends:** Prev on the first slide goes to `index.html`. Next on the
  last slide becomes "Start" and goes back to slide 1.

In multi-file decks the `.slide-dots` block is the single source of
truth, and the template script fills in the rest. In the single-file
deck, dots and numbers are generated from the `<section>` list.

## Animation

Elements start at `opacity: 0` and animate in once, staggered. Use the
utility classes and set the delay inline with `--d`:

```html
<div class="eyebrow a-fade" style="--d:.1s">...</div>
<div class="statement a-up" style="--d:.3s">...</div>
```

Standard delays:

| Element         | Class    | Delay        |
| --------------- | -------- | ------------ |
| Eyebrow         | `a-fade` | 0.1s         |
| Headline line 1 | `a-up`   | 0.25s        |
| Headline line 2 | `a-up`   | 0.4s         |
| Subtitle        | `a-fade` | 0.6s         |
| Cards           | `a-fade` | 0.7s         |
| Divider         | `a-fade` | 0.75s        |
| Author card     | `a-fade` | 0.9s         |
| Bottom bar      | `a-fade` | 1.0s to 1.1s |

Keep it to one entrance per element. Nothing loops or moves after the
slide settles unless it's a demo.

## Index page

A normal scrolling page, not a canvas: headline with an accent word, a
one line subtitle with the presenter's name, an optional Draft tag, an
all caps "Slides" label, a grid of cards (number + title), and the
footer. See `templates/multi-file/index.html`.

## Images and icons

- Keep images in the deck folder (`assets/`) and use relative paths.
- Prefer inline SVG for icons and diagrams. Use `fill="currentColor"` or
  `stroke="currentColor"` so they follow the theme.
- In single-file decks, inline every image as SVG or a data URI.

## Scripted demos

A scripted animation is more reliable on stage than a live tool. Fake
the typing and the output with a small async sequence:

```js
const wait = ms => new Promise(r => setTimeout(r, ms));

async function typeText(el, text, speed = 25) {
    for (const ch of text) {
        el.textContent += ch;
        await wait(speed + Math.random() * 15);
    }
}

async function runDemo() {
    await typeText(promptEl, 'create a story for the login page');
    await wait(400);
    outputEl.classList.add('visible');
    await wait(3500);
}
```
