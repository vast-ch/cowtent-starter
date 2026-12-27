---
title: "04 Advanced topics"
date: 2026-11-20
published: true
tags:
  - howto
---

What you can do once your blog runs and your first posts are written: more than a blog needs, there when a post or your readers ask for it.

## Tables

A table can let your readers sort it and filter it. Write `<!-- sort filter -->` on the line above it: nobody sees that line, not in the editor's preview, not on GitHub. A click on a column's name then sorts by it, and dates, numbers like `CHF 1,249` or `3.5 km`, and words each sort the right way. The **Filter** button above the table lets your readers click the values they want, in every column where values repeat, like ✅ and ❌:

```markdown title="posts/2025-06-01-my-first-trip/index.md"
<!-- sort filter -->
| Pass        | Skiing | Sledging | Price     |
|-------------|--------|----------|-----------|
| Season pass | ✅     | ❓¹      | CHF 1,249 |
| Winter pass | ❌     | ✅       | CHF 449   |
| Day pass    | ✅     | ❓¹      | CHF 79    |
| Locals      | ✅     | ❓¹      | CHF 570   |

¹ Not confirmed.
```

Only sorting? Write `<!-- sort -->`. Only the filter? `<!-- filter -->`. A table without the line stays as it is. A footnote mark after a value, like the ¹ above, doesn't make it a different value. Write the same thing the same way in every row, and the filter works best.

Type `table` in a post and pick **Sortable table** from the list: the editor writes the line and a table to fill in. [Bella's alp post](../2025-06-01-up-to-the-alp/index.md) has one, her herd: try the Filter button there.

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

