# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A collection of slide decks for courses and workshops. There is no build system, app, or
tests — the "source" is the slide content itself. Each course or workshop lives in its own
folder.

> The repo is new and currently empty. The conventions below define how it should grow.
> Update this file as real structure lands.

## Folder layout

One folder per course/workshop. Inside each, keep the deck source and its assets together:

```
brand/                          # shared business knowledge (see below)
  biz.md                        # business guide — identity, voice, messaging
  palettes.md                   # brand color palettes (exact hex values)
<course-or-workshop-name>/
  slides.md                     # the deck source (one deck per folder)
  images/                       # generated/used images for that deck
```

Use kebab-case for folder names (e.g. `intro-to-llms`, `secure-coding-workshop`).

## brand/ — read this before making decks

`brand/` holds the business knowledge every deck must follow: identity, voice/tone,
messaging, colors, and imagery style. Before writing slide copy or generating images, read
`brand/biz.md` and `brand/palettes.md` and stay consistent with them. Add more brand files
here as needed (logos, typography, templates).

## Slides must be Google Slides ready

The deliverable is always something that drops cleanly into Google Slides:

- **All slide copy is in Hebrew, RTL** (the brand audience is Hebrew-speaking women). Set
  decks/templates to RTL layout. UI labels, dummy text, and titles default to Hebrew.
- Write decks in **Markdown**, one slide per section, separated by a `---` rule.
- Each slide = a single `#`/`##` title line followed by short bullets. Keep bullets terse —
  speaker detail belongs in presenter notes, not on the slide.
- Put speaker notes under a clearly marked `Notes:` block at the end of each slide so they
  can be pasted into the Google Slides notes pane.
- One idea per slide. Prefer more slides over dense ones.
- Reference images by relative path (`images/...`) so they're easy to upload alongside.

When a deck is finished, the Markdown is meant to be imported/pasted into Google Slides, so
avoid Markdown features that don't survive the move (complex tables, footnotes, raw HTML).

## Images: generate with Codex

When a slide needs a photo or illustration, **generate it with Codex** (the `codex:rescue`
agent / `codex` plugin) rather than sourcing stock images. Workflow:

1. Decide the exact image the slide needs and write a clear visual prompt.
2. Hand the prompt to Codex to generate the image.
3. Save the result in that deck's `images/` folder and reference it from the slide.

Match image aspect ratio to the slide (16:9 landscape) unless the slide calls for something
else.
