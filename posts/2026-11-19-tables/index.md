---
title: "05 Tables"
date: 2026-11-19
published: true
tags:
  - howto
---

Two kinds of tables: ones you write in a post, row by row, and ones that write themselves from your posts, like your list of adventures or every race you ran. Your readers can sort and filter both.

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

The table above is written by hand, in one post. A table of posts writes itself: every post is a row, and a `table` block on a page shows them. A new post is a new row, with nothing else to change.

You already have one: your Adventures page.

### Your adventures

`pages/adventures/index.md` is just a title and a `table` block:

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

`template: adventures` takes every post, and `view: all` shows them as the theme's list of cards, newest first. Its **Filter** is made from your posts' tags and `facts:` (see [Filters](../2026-11-22-writing-your-blog/index.md#filters) in 02 Writing your blog). What's picked is in the page's address, so you can bookmark it or send it.

Your blog's address opens this page because `site.yaml` says `home: adventures`. Put another page's name there to open that one instead.

### Your races

For races, give each race a post with a `race:` block at its top, next to the title and tags:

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
---

Every September the herd walks down from the alp...
```

Then a page shows them all:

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

- `view: all` is a table of every race, with a tab for each year, opening on this year's. Its **Filter** picks a type, a rating, or a range like `< 20 km` or `> 50 km`, worked out from your own races.
- `view: years` draws bar charts: your races, kilometres and metres, a bar a year.

`width: full` gives the page all the room there is, as a table with many columns needs. Add the page to `menu:` in `site.yaml` to have it in the sidebar:

```yaml title="site.yaml"
menu:
  - label: My races
    page: races
```

[Bella's races](../../pages/races/index.md) has one. Try the tabs, the Filter button and a click on **Distance**.

#### Everything a race can have

Write only what you know: a race you signed up for has no time yet.

| Key | What it is |
|---|---|
| `date` | The day of the race |
| `location` | Where it is |
| `distance` | In km |
| `ascent` | In m |
| `time` | Your time, `"h:mm:ss"` (with the quotes) |
| `type` | Your own words: Trail, Ultra, Sky race... |
| `rating` | 1 to 5 stars |
| `price` | `CHF 35`, `EUR 60`... |
| `winner` | The winner's time |
| `position`, `starters`, `finishers` | Where you came, of how many, and how many finished |
| `category-position`, `category-starters` | The same in your category |

The table works out the rest by itself: the gradient, the pace, the top percent you were in, the year. A typo, like `postion:`, stops the preview and says which post and which key, so no number goes missing unnoticed.

#### A race you haven't run yet

Write `listed: false` at its top. The race has its page and is in the races table, but not on your Adventures page or in the feed yet:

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

When you've run it, add your time and delete `listed: false`.

### Picking your own rows

A `table` block can say more than a view. Each line is optional:

````markdown
```table
template: races
where: { type: [Uphill, Trail] }   # only these rows
sort: -date                        # newest first
columns: [title, date, distance, time]
```
````

Two more change how it's shown:

- `group: year` makes one row a year, its numbers added up.
- `as: graph` draws it as bar charts, `as: list` as the cards of your Adventures page, `as: table` as a table.

The `years` view is `group: year` with `as: graph`.

### Words

Column names are words of your blog, like every other. Change them in `languages/en.yaml`:

```yaml title="languages/en.yaml"
tables:
  races:
    columns:
      ascent: Altitude gain
```

### Your own table

Hikes, gear, summits: a blog can have its own kind of table in `tables/<name>.yaml`. It says which posts are rows, which columns they have, and its views:

```yaml title="tables/hikes.yaml"
from: hike            # every post with a hike: block

columns:
  title:
    type: title
  date:
    type: date
  hut:
    type: text
    filter: true      # a choice in the Filter
  distance:
    unit: km
    total: sum        # added up at the bottom

views:
  all:
    sort: -date
```

A post with `hike: { date: 2025-08-02, hut: Glecksteinhütte, distance: 14 }` is then a row, and `template: hikes` shows it. [The races table of cowtent](https://github.com/vast-ch/cowtent-core/blob/main/tables/races.yaml) has every setting, each explained, and [cowtent's README](https://github.com/vast-ch/cowtent-core#tables-of-posts) has the whole story.
