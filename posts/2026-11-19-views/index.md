---
title: "05 Views"
date: 2026-11-19
published: true
tags:
  - howto
---

Two kinds of tables: ones you write in a post, row by row, and views, which write themselves from your posts, like your list of adventures or every race you ran. Your readers can sort and filter both.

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

Your blog's address opens the page `pages/index/index.md`, which shows the view called `adventures`: every post as the theme's list of cards, newest first. Its **Filter** is made from your posts' tags and facts (see [Filters](../2026-11-22-writing-your-blog/index.md#filters) in 02 Writing your blog). What's picked is in the page's address, so you can bookmark it or send it. In `site/menu.yaml`, `page: index` links to it.

````markdown title="pages/index/index.md"
```view
view: adventures
links:
  title: ../adventure/index.md
```
````

`links:` says which page each field opens, written as a link to the page's file, the way posts link to each other. Here a card's title opens `pages/adventure/index.md`, at `/adventure/` and the post's folder name, like `/adventure/2025-06-01-up-to-the-alp`. That page shows the view called `adventure`, one post with its table of facts at the top. The page says how a post looks; the end of the address says which post.

These are all files of your blog, copies of cowtent's to play with: the pages can have text of their own and a `width:`, the views (`views/adventures.yaml`, `views/adventure.yaml`) say which posts and facts there are (see [Your own view](#your-own-view)). Delete one and cowtent's own is used again. The title on top of the home is a word of your blog: `pages: index: title: My trips` in `languages/en.yaml`.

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
links:
  title: ../race/index.md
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

- The view `races-all` is a table of every race, newest first, with a tab for each year, the newest first, opening on this year's. Its **Filter** picks a type, a rating, or a range like `< 20 km` or `> 50 km`, worked out from your own races. `links: title: ../race/index.md` makes each race's name open its page.
- The view `races-statistics` draws bar charts: your races, kilometres and metres, a bar a year.

`width: full` gives a page all the room there is, as a table with many columns or a row of graphs needs. Add the pages to `site/menu.yaml` to have them in the sidebar. An entry with `items:` instead of `page:` is a heading over the links under it, and no link itself:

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

The table works out the rest by itself: the gradient, the pace, the top percent you were in, the year. Every key also shows in the table of facts at the top of the race's post. A wrong value, like `position: third`, stops the preview and says which post and which key. A key of your own, like `weather: Sunny`, is simply one more row of facts.

#### Each race's own page

A race's name in the table opens its race page, `pages/race/index.md`, like `/race/2025-09-27-my-race`: the whole post, with the race's numbers on top (the view `race`), like your position, the top percent you were in and the winner's time. Have the official course as a GPX file too? Drag it into the race's folder named `race.gpx`, next to your own `route.gpx`: the race page shows the course, the adventure page your own track.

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

### Picking your own rows

A `view` block can change how its view shows on its page. Each line is optional:

````markdown
```view
view: races-all
links:                             # which page each column opens:
  title: ../race/index.md          #   a race's name its race page,
  location: ../adventure/index.md  #   its place the whole story
where: { type: [Uphill, Trail] }   # only these rows
sort: -date                        # newest first
columns: [title, date, distance, time]  # these columns
filter: [distance]                 # only this in the Filter
```
````

Two more change how it's shown:

- `group: year` makes one row a year, its numbers added up.
- `as: graph` draws it as bar charts, `as: list` as the cards of your Adventures page, `as: table` as a table.

The view `races-statistics` is `group: year` with `as: graph`.

### Words

The names of the columns, the Filter and the facts are words of your blog, like every other. Change them in `languages/en.yaml`:

```yaml title="languages/en.yaml"
data:
  ascent: Altitude gain
```

That's every view's. Only one view's goes under its name: `views: races-all: data: ascent: Climb`.

### Your own view

Hikes, gear, summits: a blog can have its own view in `views/<name>.yaml`. It says which posts are rows, how it shows them, which of their fields are its columns, and which are in its Filter:

```yaml title="views/hikes.yaml"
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

A post tagged `hike` with `hut: Glecksteinhütte` and `distance: 14` is then a row, and `view: hikes` shows it. Want a page for each hike? Make a second view, `views/hike.yaml`, with `as: detail` and the facts it shows, and a page `pages/hike/index.md` with its block, `view: hike`: each hike then has its page at `/hike/<post>`, and `links: title: ../hike/index.md` in the table's block links there. [cowtent's fields](https://github.com/vast-ch/cowtent-core/blob/main/site/data.yaml) has every setting a field can have, each explained, and [cowtent's README](https://github.com/vast-ch/cowtent-core#pages-and-views-of-posts) has the whole story.
