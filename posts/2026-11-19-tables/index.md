---
title: "05 Tables"
date: 2026-11-19
published: true
tags:
  - howto
---

Two kinds of tables: one you write in a post, row by row, that your readers can sort and filter; and one that writes itself from your posts, like every race you ran, signed up for or said no to.

## Tables you write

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

## Tables of posts

The table above is written by hand, in one post. A table of posts writes itself: every post is a row, and a page puts them together. Your races, say: each race gets a post with a `race:` block at its top, and a **My races** page shows them all in one table that sorts, filters and adds up the rows shown. A new race is a new post, and the table has it.

### A race

Write its numbers in a `race:` block, next to the post's title and tags:

```markdown title="posts/2025-09-27-my-race/index.md"
---
title: The Alpabzug dash
date: 2025-09-27
tags:
  - race
race:
  date: 2025-09-27
  location: Grindelwald
  distance: 7.5
  ascent: 120
  time: "1:12:40"
  type: Downhill
  rating: 5
  price: CHF 0
  winner: "0:48:02"
  position: 14
  starters: 31
---

Every September the herd walks down from the alp...
```

Write only what you know: a race you signed up for has no time yet. These are the keys a race can have, each a column of the table:

| Key | What it is |
|---|---|
| `date` | The day of the race |
| `location` | Where it is |
| `distance` | In km |
| `ascent` | In m |
| `time` | Your time, `"h:mm:ss"` (with the quotes) |
| `type` | Your own words: Trail, Ultra, Sky race... |
| `rating` | How much you want it, 1 to 5 stars, like a post's `rating` fact |
| `price` | `CHF 35`, `EUR 60`... |
| `winner` | The winner's time |
| `position`, `starters`, `finishers` | Where you came, of how many, and how many finished |
| `category-position`, `category-starters` | The same in your category |

The table works out the rest by itself: the gradient, the pace, the top percent you were in, the year. A mistake, like `postion:`, stops the preview with the post and the key it doesn't know, so no number goes missing without you seeing it.

The `race:` block is for the table. The fact box at the top of the post still shows only the post's `facts:`, as in any post.

### A race you haven't run yet

A race you signed up for wants a page of its own, but not a place on your Adventures page yet. Write `listed: false` at its top: the post has its page and is in the table, but isn't on the front page, in the feed or in the tags.

```markdown title="posts/2027-07-10-the-bussalp-uphill/index.md"
---
title: The Bussalp uphill
date: 2027-07-10
listed: false
race:
  date: 2027-07-10
  distance: 9
  ascent: 1050
  price: CHF 35
---
```

When you've run it, write your time and delete `listed: false`: now it's a post like any other.

### The page with the table

A `table` block in a page shows the table. `template: races` says which posts, `view:` which rows and columns:

````markdown title="pages/races/index.md"
---
title: My races
width: full
---

## Every race

```table
template: races
view: all
```

## Year by year

```table
template: races
view: years
```
````

The views are:

- `all`: every race, a tab a year like the sheets of a spreadsheet, opening on this year's. Its **Filter** picks a type or a rating, and for distance, altitude gain, gradient and time a range, like `< 20 km` or `> 50 km`, the same as the sidebar's filters: up to five, from your races
- `years`: a bar chart for each of your races, kilometres and metres, a bar a year

`width: full` gives the page all the room there is, as tables of many columns want (see [Wider pages](../2026-11-20-advanced-topics/index.md#wider-pages) in 04 Advanced topics). Add the page to `menu:` in `site.yaml` and it's in the sidebar:

```yaml title="site.yaml"
menu:
  - label: About me
    page: about
  - label: My races
    page: races
```

[Bella's races](../../pages/races/index.md) has the race she's signed up for. Try the tabs, the Filter button and a click on **Distance**.

### Your adventures

The list of your posts is a table of posts too, drawn as the theme lists them. `pages/adventures/index.md` has it, with no `race:` block needed: the `adventures` table has every post, its title, date and tags, and the numbers in its `facts:`.

````markdown title="pages/adventures/index.md"
---
title: Adventures
width: 5xl
---

```table
template: adventures
view: all
```
````

Its **Filter** picks tags, a country, region and fun scale, a rating, and ranges of distance, altitude gain, gradient and time; what's picked is in the address, so a link opens it the same. Your blog's address opens this page: `home: adventures` in `site.yaml` says so, and another page's name there opens that one instead.

### Your own columns and words

The names of the columns are words of your blog, like every other: change them in `languages/en.yaml`.

```yaml title="languages/en.yaml"
tables:
  races:
    columns:
      ascent: Altitude gain
```

A block can pick its own rows and columns instead of a view's: `where: { type: [Uphill, Trail] }`, `sort: -date` (the newest first), `columns: [title, date, distance, time]`. `group: year` makes a row of each year, its numbers added up (or averaged, as a column's `total:` says) and its races counted if `races` is one of the columns, and `as: graph` draws that as a bar chart for each column, as the `years` view does (`as: table` keeps it a table). For more, a table of your hikes say, or other columns for your races, a blog can have its own `tables/<name>.yaml`: every setting is in [the races table of cowtent](https://github.com/vast-ch/cowtent-core/blob/main/tables/races.yaml), with what each one does above it, and [cowtent's README](https://github.com/vast-ch/cowtent-core#tables-of-posts) has the whole story.
