---
name: picturebook
description: Explain using a HTML picture book slideshow, keep text to minimum.
disable-model-invocation: true
---

Explain using a HTML picture book slideshow, keep text to minimum

## Template

Copy [assets/template.html](assets/template.html) to a working file and build on it. Don't recreate what it gives you:

- Design tokens, slide layout, next/prev buttons, keyboard and `#N` navigation
- Solar icons: `<iconify-icon icon="solar:NAME-linear">`, add `class="big"` for a picture-sized one
- Syntax highlighting: `<pre><code data-lang="NAME">`
- One example slide per layout. Copy the ones you need, swap in your content, delete the rest

Layouts go inside `.picture`:

- `.flow`: parts connected by arrows, `data-link` labels an arrow
- `.compare`: parts side by side
- `.lanes`: who does what over time
- `.group`: parts that belong together
- `.node`: one part, with an icon, a label and a short note

They are a starting point. When the idea needs a different picture, draw it with the template's tokens.

Open the file directly in the browser, no server.

## Rules

1. Writing
  - Write for a full stack dev who is new to the topic
  - Define every term a slide uses
  - Plain words, no jargon
  - Laconic sentences, no walls of text
  - Titles state the takeaway
  - Build from first principles, one step at a time
  - Leave out session context

2. Visual style
  - Visuals (diagrams, illustrations) carry the idea
  - Consistent components
  - Color carries meaning: the same color means the same thing on every slide
  - No animations
  - No decorative fluff

3. Structure
  - One idea per slide
  - Small slides, as many as needed
  - Start with a high-level overview
  - Layout mirrors the shape of the content
    - Comparison: side by side
    - Sequence or story: steps in order
    - System: map of parts and their roles
    - Decision: options with what each one costs
