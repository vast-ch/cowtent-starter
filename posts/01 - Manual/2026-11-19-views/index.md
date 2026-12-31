---
title: "05 Views"
excerpt: "Two kinds of tables: ones you write in a post, row by row, and views, which write themselves from a folder of your posts, like your list of adventures or every race you ran. Your readers can sort and filter both."
date: 2026-11-19
published: true
tags:
  - howto
---
## Tables you write

A table can let your readers sort it and filter it. Write `<!-- sort filter -->` on the line above it: nobody sees that line, not in the editor's preview, not on GitHub. A click on a column's name then sorts by it, and dates, numbers like `CHF 1,249` or `3.5 km`, and words each sort the right way. The **Filter** button above the table lets your readers click the values they want, in every column where values repeat, like ✅ and ❌:

```markdown title="posts/02 - Adventures/2025-06-01-my-first-trip/index.md"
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

Type `table` in a post and pick **Sortable table** from the list: the editor writes the line and a table to fill in. [Bella's alp post](../../02%20-%20Adventures/2025-06-01-up-to-the-alp/index.md) has one, her herd: try the Filter button there.

## Views of your posts

The table above is written by hand, in one post. A view writes itself: every post of a folder is a row, shown as a table, bar charts or a list of cards. A new post is a new row, with nothing else to change.

You already have one: Adventures.

### Your adventures

Every folder in `posts` shows its posts the way its `view.yaml` says, and what it doesn't say is cowtent's own view. A `view.yaml` right in `posts` is every folder's, and one in a post's own folder changes only that post's page (its `post:`). `02 - Adventures/view.yaml` is a copy of that view with every setting commented out (a `#` in front), as they're the defaults: take the `#` away from one and change it, and it's yours. Right now Adventures is cowtent's own: every post as a card, newest first, with a **Filter** made from your posts' tags and facts (see [Filters](../2026-11-22-writing-your-blog/index.md#filters)). What's picked is in the page's address, so you can bookmark it or send it.

A card opens its post's page, at the folder's address and the post's: `/adventures/2025-06-01-up-to-the-alp` is Bella's alp post. How a post's page looks, its facts on top, its map and its photos, is the `post:` part of the view.

### Your races

For races, give them a folder of their own, like `03 - My races`, a post each, its numbers at the top, under the title, like any post's:

```markdown title="posts/03 - My races/2025-09-27-my-race/index.md"
---
title: The Alpabzug dash
date: 2025-09-27
tags:
  - downhill
location: Grindelwald
distance: 7.5
ascent: 120
duration: "1:12:40"
rating: 5
---

Every September the herd walks down from the alp...
```

The folder's `view.yaml` says to show them as races: [`posts/03 - My races/view.yaml`](/my-races) has the lists written out, to copy and change. Each list is a link under My races in the menu:

- **[Year by year](/my-races)** is a table of every race, a tab for each year, newest first. Its **Filter** picks a tag, a rating, or a range like `< 20 km`, worked out from your own races. A race's name opens its post. The numbers are coloured from green (the lowest) to red (the highest), and a race's facts at the top of its post have the same colours.
- **[Stats](/my-races/stats)** draws bar charts: your races, kilometres and metres, a bar a year.
- **[Pace vs gradient](/my-races/pace-vs-gradient)** is a dot for each race: how steep across, how fast up.
- **[Map](/my-races/map)** pins each race where it starts.

Bella has run five races and signed up for one. Try the tabs, the Filter button and a click on **Distance**.

A list's name in the menu is its name in words: `pace-vs-gradient` is "Pace vs gradient". For other words, put them in `languages/en.yaml`:

```yaml title="languages/en.yaml"
lists:
  pace-vs-gradient:
    title: How fast, how steep
```

#### Everything a race can have

Write only what you know: a race you signed up for has no time yet.

| Key | What it is |
|---|---|
| `date` | The day of the race, the post's date |
| `location` | Where it is |
| `distance` | In km |
| `ascent` | In m |
| `duration` | Your time, `"h:mm:ss"` (with the quotes) |
| `tags` | What kind of race: `trail-running`, `ultra`, `skyrace`... |
| `rating` | 1 to 5 stars |
| `price` | `CHF 35`, `EUR 60`... |
| `winner` | The winner's time |
| `position`, `starters`, `finishers` | Where you came, of how many, and how many finished |
| `category-position`, `category-starters`, `category-finishers` | The same in your category |
| `references` | Links to read more, each a name and its address: `Results: https://…` |

The table works out the rest by itself: the gradient, the pace, your top (the top percent of the finishers you were in) your category top, the DNF rate (the starters that didn't finish), the year. Every key also shows in the table of facts at the top of the race's post, with the gradient and the pace after them, and your position and the finishers in one fact, like **Top: 18 % (34 of 190)**. A wrong value, like `position: third`, stops the preview and says which post and which key. A key of your own, like `weather: Sunny`, is simply one more row of facts.

#### A race you haven't run yet

Write `listed: false` at its top. The race has its page and is in the races table, but not in the feed or the search yet:

```markdown title="posts/03 - My races/2027-07-10-the-bussalp-uphill/index.md"
---
title: The Bussalp uphill
date: 2027-07-10
listed: false
distance: 9
ascent: 1050
price: CHF 35
---
```

When you've run it, add your time and delete `listed: false`.

#### Your races on a map

A list can be a map, a pin for each race where it starts, with the same tabs and Filter as the table. Bella's **Map** is this list in the folder's `view.yaml`:

```yaml title="posts/03 - My races/view.yaml"
  map:
    width: full
    as: map
    tabs: -year
    pins:
      - points[0]
    colour: distance
```

`points` are the places of a race in its front matter, each with its `latitude` and `longitude`, like `- { name: Start, altitude: 1034, latitude: 46.6242, longitude: 8.0414 }`; `points[0]` pins only the first. `colour: distance` colours the pins by distance, as the table colours its Distance column. A click on a pin opens the race.

#### Pace against gradient

A list can also be a scatter graph, a dot for each race, with the same tabs and Filter as the table. Bella's **Pace vs gradient** is this list:

```yaml title="posts/03 - My races/view.yaml"
  pace-vs-gradient:
    width: full
    as: scatter-graph
    tabs: -year
    x: gradient
    y: -pace
    size: distance
    colour: year
```

`x:` is how far across a dot is, `y:` how far up; the `-` in `-pace` turns its axis the other way round, the fastest at the top, so the top right is a steep race run fast. `size:` makes the longer races bigger. `colour: year` gives each year a colour, named under the graph; a field like `distance` colours the dots as the table colours its column instead. A click on a dot opens the race.

### A view of your own

A view has two parts: `post:`, how a post's page looks, and `lists:`, the ways of showing the folder's posts, each a link in the menu by its name. What it doesn't say is cowtent's own view. Hikes, say, with their huts:

```yaml title="posts/05 - Hikes/view.yaml"
lists:
  all:
    as: table         # a table, not cards
    sort: -date       # newest first
    columns: [title, date, hut, distance, ascent]
    filter: [hut, distance]
```

- `as:` is `list` (cards, like Adventures), `table`, `map`, `bar-graph` (bar charts, with `group: year`, a bar a year) or `scatter-graph` (a dot a post, above).
- `filter:` is what the **Filter** button offers besides the tags, which every list has. A field needn't be a column to be in it.
- `where:` picks only some of the folder's posts: `where: { tags: [uphill, trail-running] }`.
- `group: year` makes a row a year, its numbers added up.
- `per-page: 12` shows cards 12 at a time, with page numbers under them. The page is in the address, `?page=2`, so a link to it opens that page.
- `width: full` gives the list all the room there is.
- With one list, the folder's name is its link in the menu; with more, each list is a link under it, by its name in words or its words in `languages/en.yaml` (above).

What each field is, like `distance` in km, is the same in every view: cowtent knows the ones a trip or a race has. A field of your own, like `hut`, goes into `site/facts.yaml`:

```yaml title="site/facts.yaml"
hut:
  type: text          # words, not a number
```

How a field's value reads is its `format:`, words in your language file with `{a}` for the value. A format can read more fields, `{b}`, `{c}` and so on: that's how races show where you came, "Top: 18 % (34 of 190)", with no Position and Finishers facts of their own:

```yaml title="site/facts.yaml"
top:
  compute: position / finishers * 100
  format: top(top, position, finishers)
```

```yaml title="languages/en.yaml"
formats:
  top: "{a, number, ::precision-integer} % ({b} of {c})"
```

`::precision-integer` makes it a whole number; `{a, number, ::.0}` would show one digit after the point, like 27.1.

When a race has no finishers, its top can't be worked out, so it simply isn't shown.

A hike with `hut: Glecksteinhütte` and `distance: 14` is then a row. To show only some facts on a hike's page, in their order, give the view its own `post:` with `facts: [hut, distance, ascent]`, after copying the rest of `post:` from `views/index.yaml`.

### Words

The names of the columns, the Filter and the facts are words of your blog, like every other. Change them in `languages/en.yaml`:

```yaml title="languages/en.yaml"
facts:
  ascent: Altitude gain
```

That's every view's. Only one list's goes under `lists:` and its name: `lists: year-by-year: facts: ascent: Climb`, and `lists: stats: title: Graphs` renames the Stats link.

[cowtent's fields](https://github.com/vast-ch/cowtent-core/blob/main/site/facts.yaml) has every setting a field can have, each explained, and [cowtent's README](https://github.com/vast-ch/cowtent-core#folders-and-views) has the whole story.
