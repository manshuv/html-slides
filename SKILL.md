---
name: html-slides
description: Build presentation decks in plain HTML, CSS, and JavaScript instead of PowerPoint, in any brand. Use when asked to create, edit, restyle, rebrand, or share a slide deck, talk, or single slide as HTML, or to turn an outline or PowerPoint content into HTML slides. Covers brand theming, the scaled 1920x1080 canvas, layouts, navigation, animation, sharing, hosting, and a pre-delivery checklist.
---

# HTML Slides

Decks are plain HTML files that open in any browser. No build step, no
framework, no CDN, no install. Every slide works on its own.

Files in this skill:

- `references/brand-theming.md`: turn any brand into theme tokens
- `references/components.md`: layouts, type scale, cards, nav, animation
- `templates/multi-file/`: index page, title slide, content slide
- `templates/single-file/deck.html`: a whole deck in one file

## Workflow

1. **Brand first.** Look for `brand.md` in the deck folder or project
   root. If it is missing, follow `references/brand-theming.md` to build
   one from the user's brand guide, website, or PowerPoint template, or
   ask for the values. Confirm them before building. No brand given? Use
   the template defaults and say so.
2. **Story before styling.** Agree on a slide list first: one line per
   slide, one idea per slide. Don't design until the list is approved.
3. **Pick a format** (see Formats). Multi-file is the default.
4. **Scaffold.** Copy the templates into a new deck folder and paste the
   brand's theme block over the one in each file.
5. **Build one slide at a time**, starting from the closest template and
   the patterns in `references/components.md`. For a terminal walkthrough,
   use the animated terminal recipe below. For a newspaper headline,
   use the newspaper clipping recipe.
6. **Update navigation** whenever slides are added, removed, or moved.
7. **Verify in a real browser** (see Verify), then run the Checklist.

## Animated terminal slide

Use this for a simulated command-line or coding-agent demo that runs
inside the deck. Start from the `#terminal` slide in the workshop's
`index.html`. It includes the layout, styling, and replay logic.

1. **Keep the explanation on the left.** Use a short heading, a sentence
   explaining what to watch, and a **Replay demo** button. Put the terminal
   on the right, with a desktop-style title bar, window dots, a working
   directory, and a dark monospace console. Use the deck's theme tokens
   for the frame, accent, and text. Reserve space for the longest output
   so the window and controls stay in place during playback.
2. **Play the simulated session in order.** Reveal the prompt character by
   character beside a cursor. Pause briefly as if the presenter pressed
   Enter, then show a spinner and cycle through two or three short status
   messages. Stop the spinner and show a specific result. In the workshop,
   “Make a presentation for me.” becomes “Outlining five slides…”,
   “Applying the Hermès theme…”, “Writing index.html…”, and a final
   confirmation that five slides are ready. Substitute the user's actual
   prompt, steps, and result. Keep the demo self-contained with inline
   CSS and JavaScript.
3. **Tie playback to the slide.** Start on entry, including when a direct
   link opens the slide. Cancel pending timers on exit and before replay.
   Reset the cursor, prompt, spinner, and result when starting again.
   With reduced motion enabled, show the completed transcript immediately.
   Keep keyboard navigation available throughout.
4. **Verify the complete sequence in a browser.** Open the slide directly,
   watch the prompt, spinner, and result, then replay and navigate away
   mid-run. Return and check that playback starts cleanly. Make sure the
   longest line and presentation controls fit at laptop size.

## Newspaper headline slide

When asked for a newspaper headline or press-clipping slide, start from
the [workshop example](index.html#brief). Give the clipping the slide
to itself and draw its ink and paper colors from the deck theme.

- Set a thick dark rule above the masthead. Put the publication name on
  the left and the date on the right, aligned on their baselines. Add a
  thin rule underneath.
- Make the headline or quote the largest element. Use bold, left-aligned
  serif type with enough space for a natural two- or three-line wrap.
  Below another thin rule, set the article credit and a smaller byline.
  Use “Quote from” for a quotation and “Article headline” for a title.
  Preserve supplied attribution. Use fictional publications and bylines
  when the user asks for a mock clipping.
- For multiple stories, show one clipping at a time in a fixed area.
  Clicking or tapping the clipping advances to the next and wraps to the
  first. Use a native button with an accessible name and visible keyboard
  focus so Enter and Space work too. Keep slide navigation independent.
  For a single story, display the clipping without an advance control.
- Check the longest quote and both masthead fields at laptop size.
  Cycle through every panel, including the wrap back to the beginning.

## Raised process pills

For a workflow diagram, use an ordered list for each phase and give each
step a short verb phrase. In the [workshop process diagram](index.html#share),
each row reads left to right. Arrows sit in the gaps between pills, and
dashed outlines identify presenter-led steps.

- Use a light gray slide background and a slightly darker gray pill fill.
  Round the ends, add a subtle top-to-bottom gradient, and layer an inset
  highlight over a short bottom shadow to give the pill depth with CSS.
- On `:hover`, change just that pill to the theme accent (workshop orange)
  and darken its lower edge. Keep the label, size, and connectors steady.
  Make every step readable at rest so the diagram also works on touchscreens.

## Click-to-flip cards

For paired ideas such as before and after, make the entire card a native
`<button type="button">`. Give each card its own state. The
[workshop comparison slide](index.html#revision) has three cards that the
presenter can reveal in any order.

- Stack both faces in one grid cell sized for the longer text. Rotate the
  back face by 180 degrees, hide each face’s reverse side with
  `backface-visibility: hidden`, and use `transform-style: preserve-3d`
  on the rotating card.
- On the card’s native click event, toggle its `aria-pressed` state and
  use that state to rotate the card. Set `aria-hidden="true"` on the
  concealed face and `false` on the revealed face. A second activation
  returns that card to its front.
- Let the same button handle tap, Enter, and Space. Keep its focus ring
  visible and remove the transition for reduced motion. In the deck’s
  click-to-navigate handler, ignore events whose target is inside a button.
- Flip two cards, then turn just the first one back. Check that the second
  stays flipped, the slide stays put, and the deck’s arrow keys still work.

## Formats

Multi-file (default):

```text
deck-name/
  index.html             slide index, the entry point
  slide_01_title.html
  slide_02_problem.html
  slide_03_approach.html
  assets/                images, fonts (optional)
```

- Name slides `slide_NN_short_name.html`: zero padded, lowercase,
  underscores.
- Need a slide between 04 and 05? Name it `slide_04b_name.html` instead
  of renumbering every file.
- Why multi-file: small files are easy to edit one at a time, for people
  and for AI, and any slide can be linked to directly.

Single-file (`templates/single-file/deck.html`): every slide is a
`<section class="slide">` in one file. Use it when the deck has to be
emailed, or opened by someone without access to where it is hosted.
Navigation is generated from the sections, so nothing needs syncing.

## Rules that matter

These come from real decks. Breaking them is how decks break.

1. **Fixed 1920x1080 canvas, scaled by JS.** Design in px on a 1920x1080
   canvas and let the scaler in the templates fit it to any screen. Do
   not use the CSS only `scale(calc(min(100vw / 1920, 100vh / 1080)))`.
   It divides a length by a number, the result is a length, `scale()`
   only accepts a number, so the browser drops the rule. The slide then
   squeezes to the window width and the bottom gets cut off on laptops.
2. **Every color is a theme token.** Use `var(--accent)` and friends.
   For tints use `color-mix(in srgb, var(--accent) 12%, transparent)`.
   Never paste a brand hex or rgba into a component. That is what turns
   a rebrand into a find and replace across every file.
3. **The theme block is the only place a brand lives.** It sits between
   `/* THEME START */` and `/* THEME END */` in every file. To rebrand,
   swap that block.
4. **Self-contained.** Inline CSS and JS. No frameworks, bundlers, CDNs,
   or fonts loaded from the internet. Decks get presented on conference
   wifi and opened from email attachments. Local files next to the deck
   (images, a `.woff2` font) are fine for multi-file decks.
5. **The canvas hides overflow, silently.** `overflow: hidden` keeps the
   canvas clean, but text that doesn't fit is cut off with no error. Too
   much content shows up as a missing bottom bar. Always verify.
6. **Test with the fallback font.** If the brand font isn't installed on
   the presenting machine, the fallback renders, widths change, and lines
   break in new places. Ship the font file with the deck, or check every
   slide with the fallback font.
7. **Navigation lives in one block.** In multi-file decks the dot list
   (`.slide-dots`) is the table of contents. The template script derives
   prev and next, the active dot, the slide number, and the arrow keys
   from it. Keep that block identical in every slide.

## Content rules

- One idea per slide. The headline states the point.
- 3 to 5 bullets or cards at most, each 1 to 2 lines. If a line runs
  long, cut words. Don't shrink the font.
- Break headline lines at natural pauses: after a comma, before "and",
  where the thought completes.
- Two-tone headlines: the first part in the accent color, the rest in
  the text color, unless the brand says otherwise. Pick one order and
  never flip it within a deck.
- No placeholder text in anything that gets presented. For work in
  progress, show the Draft tag on the index page.

## Editing existing decks

- Don't rename, renumber, or delete slides without asking.
- Change one slide at a time and verify that slide.
- After adding or removing a slide, update the `.slide-dots` block in
  every slide and the cards in `index.html`, then click through the
  whole deck once.

## Verify

Open the deck in a browser at two window sizes: full screen at 1920x1080
and a laptop size such as 1440x900. The whole canvas, bottom bar
included, must be visible and letterboxed, never cropped.

Wait for the animations to finish (about 1.5s), then paste this into the
browser console. An empty array means nothing spills off the canvas.

```js
(() => {
  const c = document.querySelector('.slide.active .slide-container')
    || document.querySelector('.slide-container');
  const b = c.getBoundingClientRect();
  return [...c.querySelectorAll('*')].filter(e => {
    const r = e.getBoundingClientRect();
    return r.width && (r.bottom > b.bottom + 1 || r.right > b.right + 1);
  });
})()
```

If a headless browser such as Playwright is available, screenshot every
slide at both sizes and look at the images before calling the deck done.

## Publish command

When invoked as `/html-slides publish <deck-path>` or asked to publish and share a deck, use the named deck as the existing presentation. Accept a slide title or fragment as an optional deep-link target.

1. Resolve the deck entry file, its assets, and the destination GitHub repository from the request and Git remote. Check which files are already committed. Commit and push the requested changes, preserving unrelated work.
2. Check the repository’s Pages settings. Use the existing publishing branch, folder, or deployment workflow. For a new Pages site, select a branch and source folder containing the intended public files. If this would expose unrelated private material, use a dedicated publication folder or ask for the destination.
3. Wait for the deployment containing the deck to succeed. Resolve the site’s actual Pages URL (including a custom domain if configured) and append the entry file’s path relative to the published folder. For an index.html, the directory URL also works.
4. Open the resulting URL as a viewer. Verify that it renders the expected deck, that navigation works, and that a requested slide link opens at that slide after reload. For single-file decks use their actual hash convention; for multi-file decks use the slide file URL. Return the verified presentation link. Report any deployment or access blocker if the URL is unavailable.

## Sharing and hosting

- Locally: open `index.html` directly, or run `python3 -m http.server`
  in the deck folder and open `http://localhost:8000/`.
- Hosted: any static host works. On GitHub Pages, publish from the repo
  root and add an empty `.nojekyll` file so Jekyll leaves files alone.
- For someone outside your hosting: use the single-file format, with
  images inlined as SVG or data URIs.

## Checklist

### Brand

- [ ] Every color comes from a theme token, no stray hex values
- [ ] Brand font set, fallback font checked
- [ ] Two-tone headline order is the same on every slide
- [ ] Footer text comes from `brand.md`, year is not hardcoded
- [ ] Text has strong contrast against the background

### Layout

- [ ] Nothing cut off at 1920x1080 or at laptop size
- [ ] Bottom bar visible on every slide
- [ ] Sizes and spacing consistent from slide to slide

### Navigation

- [ ] Arrow keys, buttons, and dots work on every slide
- [ ] Slide numbers and totals are right
- [ ] Index lists every slide, in order

### Content

- [ ] One idea per slide, 3 to 5 points at most
- [ ] No placeholder or duplicate content
