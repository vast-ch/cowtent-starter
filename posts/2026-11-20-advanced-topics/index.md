---
title: "04 Advanced topics"
excerpt: "What you can do once your blog runs and your first posts are written: more than a blog needs, there when a post or your readers ask for it. Views have an article of their own."
date: 2026-11-20
published: true
tags:
  - howto
---

What you can do once your blog runs and your first posts are written: more than a blog needs, there when a post or your readers ask for it. Views have [an article of their own](../2026-11-19-views/index.md).

## Wider pages

A post or page is as wide as a line that's easy to read. A page of wide tables wants more room: write `width:` at its top, and it gets wider in every theme, the sidebar staying where it is.

```markdown title="pages/my-races/index.md"
---
title: My races
width: full
---
```

`full` takes all the room there is. The rest go from narrow to wide: `xs`, `sm`, `md`, `lg` and `xl`, the sizes the buttons and menus of cowtent come in. Without the line a page is `md`.

## Show the source

Curious how a post is written? With one line in `site/index.yaml`, every post gets a **Show the source** button under its tags. It opens the post's Markdown, exactly as you wrote it, next to the post it makes, and the two scroll together: scroll the Markdown and the post follows, and the other way round. Handy for readers who want to start a blog of their own, and for you, to see which line makes what.

```yaml title="site/index.yaml"
show-source: true
```

Bella's blog has it on: open [her alp post](../2025-06-01-up-to-the-alp/index.md) and press **Show the source**. Don't want it? Delete the line, or write `false`. Without it, your blog has no button, and your Markdown isn't put online either.

