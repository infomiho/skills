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

Open the file directly in the browser, no server.

## Rules

1. Writing
  - Write for a full stack dev who is new to the topic
  - Define every term a slide uses
  - Plain words, no jargon
  - Laconic sentences, no walls of text
  - Build from first principles, one step at a time
  - Leave out session context

2. Visual style
  - Visuals (diagrams, illustrations) carry the idea
  - Consistent components
  - Rounded corners on every box, use the `--radius` tokens
  - Pastel fills (`--color-blue`, `--color-peach`...) with ink text to tell parts apart
  - `ok`, `warn` and `bad` colors only for meaning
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
