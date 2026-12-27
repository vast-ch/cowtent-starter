---
title: "04 Advanced topics"
date: 2026-11-20
published: true
tags:
  - howto
---

What you can do once your blog runs and your first posts are written: more than a blog needs, there when a post or your readers ask for it. Tables have [an article of their own](../2026-11-19-tables/index.md).

## Wider pages

A post or page is as wide as a line that's easy to read. A page of wide tables wants more room: write `width:` at its top, and it gets wider in every theme, the sidebar staying where it is.

```markdown title="pages/my-races/index.md"
---
title: My races
width: full
---
```

`full` takes all the room there is. In between are `4xl`, `5xl`, `6xl` and `7xl`, each a bit wider than the one before (they're the sizes of Tailwind CSS, the styling cowtent is made with). Without the line, a page stays as it is.

## Show the source

Curious how a post is written? With one line in `site.yaml`, every post gets a **Show the source** button under its tags. It opens the post's Markdown, exactly as you wrote it, next to the post it makes, and the two scroll together: scroll the Markdown and the post follows, and the other way round. Handy for readers who want to start a blog of their own, and for you, to see which line makes what.

```yaml title="site.yaml"
show-source: true
```

Bella's blog has it on: open [her alp post](../2025-06-01-up-to-the-alp/index.md) and press **Show the source**. Don't want it? Delete the line, or write `false`. Without it, your blog has no button, and your Markdown isn't put online either.

