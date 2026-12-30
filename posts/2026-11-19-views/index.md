---
title: "05 Views"
excerpt: "Two kinds of tables: ones you write in a post, row by row, and views, which write themselves from your posts, like your list of adventures or every race you ran. Your readers can sort and filter both."
date: 2026-11-19
published: true
tags:
  - howto
---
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

## Views of your posts

The table above is written by hand, in one post. A view writes itself: every post is a row, and a `view` block on a page shows them, as a table, bar charts or a list of cards. A new post is a new row, with nothing else to change.

You already have one: your home page, Adventures.

### Your adventures

Your blog's address opens the page `pages/index/index.md`. Its `view` block names no view, so it shows `views/lists/index.yaml`: every post as a card, newest first, with a **Filter** made from your posts' tags and facts (see [Filters](../2026-11-22-writing-your-blog/index.md#filters)). What's picked is in the page's address, so you can bookmark it or send it.

````markdown title="pages/index/index.md"
```view
```
````

A card opens its post's page, the same for every post: `/post/2025-06-01-up-to-the-alp` is Bella's alp post. How a post's page looks, its facts on top, its map and its photos, is `views/posts/index.yaml`.

These pages and views are files of your blog, copies of cowtent's to change. Delete one and cowtent's own is used again.

### Your races

For races, give each race a post tagged `race`, its numbers at the top, under the title and tags, like any post's:

```markdown title="posts/2025-09-27-my-race/index.md"
---
title: The Alpabzug dash
date: 2025-09-27
tags:
  - race
location: Grindelwald
distance: 7.5
ascent: 120
duration: "1:12:40"
type: Downhill
rating: 5
---

Every September the herd walks down from the alp...
```

Then two pages show them all. Your blog has both, copies of cowtent's:

````markdown title="pages/races-all/index.md"
---
title: Races year by year
# The table wants all the room there is
width: full
---

```view
view: races-all
```
````

````markdown title="pages/races-statistics/index.md"
---
title: Race statistics
# The graphs want all the room there is
width: full
---

```view
view: races-statistics
```
````

- `races-all` is a table of every race, a tab for each year, newest first. Its **Filter** picks a type, a rating, or a range like `< 20 km`, worked out from your own races. A race's name opens its post.
- `races-statistics` draws bar charts: your races, kilometres and metres, a bar a year.

`width: full` gives a page all the room there is. In `site/menu.yaml`, an entry with `items:` instead of `page:` is a heading over the links under it:

```yaml title="site/menu.yaml"
- label: My races
  items:
    - label: Year by year
      page: races-all
    - label: Stats
      page: races-statistics
```

[Bella's races](../../pages/races-all/index.md) are there. Try the tabs, the Filter button and a click on **Distance**.

#### Everything a race can have

Write only what you know: a race you signed up for has no time yet.

| Key | What it is |
|---|---|
| `date` | The day of the race, the post's date |
| `location` | Where it is |
| `distance` | In km |
| `ascent` | In m |
| `duration` | Your time, `"h:mm:ss"` (with the quotes) |
| `type` | Your own words: Trail, Ultra, Sky race... |
| `rating` | 1 to 5 stars |
| `price` | `CHF 35`, `EUR 60`... |
| `winner` | The winner's time |
| `position`, `starters`, `finishers` | Where you came, of how many, and how many finished |
| `category-position`, `category-starters` | The same in your category |
| `references` | Links to read more, each a name and its address: `Results: https://…` |

The table works out the rest by itself: the gradient, the pace, the top percent you were in, the year. Every key also shows in the table of facts at the top of the race's post, with the gradient, the pace and the top percent after them. A wrong value, like `position: third`, stops the preview and says which post and which key. A key of your own, like `weather: Sunny`, is simply one more row of facts.

#### A race you haven't run yet

Write `listed: false` at its top. The race has its page and is in the races table, but not on your Adventures page or in the feed yet:

```markdown title="posts/2027-07-10-the-bussalp-uphill/index.md"
---
title: The Bussalp uphill
date: 2027-07-10
listed: false
tags:
  - race
distance: 9
ascent: 1050
price: CHF 35
---
```

When you've run it, add your time and delete `listed: false`.

### Changing a view on its page

A `view` block can change how its view shows on that page. Every line is optional; without `view:` it's `views/lists/index.yaml`:

````markdown
```view
view: races-all
where: { type: [Uphill, Trail] }   # only these rows
sort: -date                        # newest first
columns: [title, date, distance, time]  # these columns
filter: [distance]                 # only this in the Filter
group: year                        # a row a year, its numbers added up
```
````

A title opens its post. Whether it's a table, bar charts or cards is the view's own `as:`, in its file in `views/lists`.

Cards (`as: list`, like your home page's Adventures) can come a page at a time: `per-page: 12` shows 12, with page numbers under them to the next ones. The page is in the address, `?page=2`, so a link to it opens that page. Your home's view, `views/lists/index.yaml`, has `per-page: 12`; write `per-page: 6` in its `view` block for 6.

### Words

The names of the columns, the Filter and the facts are words of your blog, like every other. Change them in `languages/en.yaml`:

```yaml title="languages/en.yaml"
data:
  ascent: Altitude gain
```

That's every view's. Only one view's goes under its folder and name: `views: lists: races-all: data: ascent: Climb`. The title on top of your home page is `pages: index: title:`.

### Your own view

Hikes, gear, summits: a blog can have its own view in `views/lists/<name>.yaml`. It says which posts are rows, how it shows them, which of their fields are its columns, and which are in its Filter:

```yaml title="views/lists/hikes.yaml"
where:
  tags: hike          # every post tagged hike

as: table
sort: -date           # newest first

columns: [title, date, hut, distance, ascent]
filter: [hut, distance]
```

What each field is, like `distance` in km, is the same in every view: cowtent knows the ones a trip or a race has. A field of your own, like `hut`, goes into `site/data.yaml`:

```yaml title="site/data.yaml"
hut:
  type: text          # words, not a number
```

A post tagged `hike` with `hut: Glecksteinhütte` and `distance: 14` is then a row, and `view: hikes` shows it.

### A post's own page

Every post has one page, `/post/<post>`, drawn by `views/posts/index.yaml`: which files are its map, its photos and its cover, and its facts, every key at its top. A post can be drawn by another file there. Copy `views/posts/index.yaml` to `views/posts/hike.yaml` and add the facts a hike shows, in their order:

```yaml title="views/posts/hike.yaml"
facts: [hut, distance, ascent]
```

Then write `view: hike` at the top of each hike's post. [cowtent's fields](https://github.com/vast-ch/cowtent-core/blob/main/site/data.yaml) has every setting a field can have, each explained, and [cowtent's README](https://github.com/vast-ch/cowtent-core#pages-and-views-of-posts) has the whole story.
