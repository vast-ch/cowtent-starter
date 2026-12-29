---
title: "04 Advanced topics"
date: 2026-11-20
published: true
tags:
  - howto
---

What you can do once your blog runs and your first posts are written: more than a blog needs, there when a post or your readers ask for it. Views have [an article of their own](../2026-11-19-views/index.md).

## Narrower pages

A post or page takes all the room there is beside the sidebar, as a page of wide tables wants. For text you'd rather read in lines that aren't too long, write `width:` at its top, and it gets narrower in every theme:

```markdown title="posts/2025-09-27-my-race/index.md"
---
title: The Alpabzug dash
width: 3xl
---
```

`3xl` is a line that's easy to read. `4xl`, `5xl`, `6xl` and `7xl` are each a bit wider than the one before (they're the sizes of Tailwind CSS, the styling cowtent is made with); `full`, all the room, is what a page has without the line. Your home page, `pages/index/index.md`, is `5xl`, as wide as its cards want.

## Show the source

Curious how a post is written? With one line in `site.yaml`, every post gets a **Show the source** button under its tags. It opens the post's Markdown, exactly as you wrote it, next to the post it makes, and the two scroll together: scroll the Markdown and the post follows, and the other way round. Handy for readers who want to start a blog of their own, and for you, to see which line makes what.

```yaml title="site.yaml"
show-source: true
```

Bella's blog has it on: open [her alp post](../2025-06-01-up-to-the-alp/index.md) and press **Show the source**. Don't want it? Delete the line, or write `false`. Without it, your blog has no button, and your Markdown isn't put online either.

