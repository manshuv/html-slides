# html-slides

An agent skill for building presentations in plain HTML, CSS, and
JavaScript instead of PowerPoint, in any brand. It packages what we
learned building real decks this way: a scaled 1920x1080 canvas, theme
tokens, layouts, navigation, animation, and a checklist that catches the
usual mistakes.

## Open the workshop

[Present the five-slide workshop](https://manshuv.github.io/html-slides/) · [Jump to the terminal example](https://manshuv.github.io/html-slides/#terminal)

Use the arrows to advance. Copy the address of any slide to share it directly.

With the skill installed in Claude Code, publish your own deck with:

```text
/html-slides publish index.html to GitHub Pages and give me the presentation link.
```

The command uses the project’s GitHub repo and checks the live presentation after deployment.

## Try the single-slide example

![Hermès-inspired slide showing the prompt and three steps for making an HTML slide with AI](examples/hermes/preview.png)

After downloading the repo, open [the example slide](examples/hermes/slide.html) in a browser. To make your own version, install the skill and give your coding agent this prompt.

> Use the html-slides skill to teach a first-time presenter how to make one slide with AI. Show this prompt and three steps. Use Hermès-inspired orange, cream paper and serif type. Save one offline file called slide.html.

## Install

For Claude Code, in all your projects:

```bash
git clone https://github.com/manshuv/html-slides.git ~/.claude/skills/html-slides
```

For one project, shared with everyone who works in it:

```bash
git clone https://github.com/manshuv/html-slides.git .claude/skills/html-slides
```

Other AI coding tools: tell the agent to read `SKILL.md` from this repo
and follow it.

To update later: `git -C ~/.claude/skills/html-slides pull`

## Use

Ask in plain words. The skill loads when the request is about slides.

- "Make a 6 slide deck on our Q3 roadmap using the brand in
  template.potx"
- "Set up a brand.md from our brand guide PDF"
- "Add a slide after slide 3 comparing the two options"
- "Turn this deck into a single file I can email"

## What's inside

```text
SKILL.md                     workflow, rules, verify steps, checklist
references/
  brand-theming.md           turn any brand into theme tokens
  components.md              layouts, type scale, cards, nav, animation
templates/
  multi-file/                index page, title slide, content slide
  single-file/deck.html      a whole deck in one file
```

Open any template in a browser to see it. No install or build needed.
