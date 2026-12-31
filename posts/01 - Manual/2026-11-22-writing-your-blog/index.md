---
title: "02 Writing your blog"
excerpt: "Everything on your blog is a file you change in your blog's editor (01 Getting started shows how to open it): click it, change it, and that's it."
date: 2026-11-22
published: true
tags:
  - howto
---
The editor saves as you type and puts your changes online by itself a couple of minutes later, while the preview of your blog in the other tab shows them straight away. This is everything you can write, from your blog's name to a post with its photos, map and tags. Your blog isn't online yet? Start with [01 Getting started](../2026-11-23-getting-started/index.md).

## What's in your blog

```
site/index.yaml                    title, colours, language, theme
site/facts.yaml                    optional, what each key of a post is (05 Views)
site/files.yaml                    optional, which files are a post's map, gallery, cover
site/cover - ….jpg                 your photo in the sidebar: "cover - Me.jpg"
site/favicon.svg                   optional, the icon in the browser tab
languages/en.yaml                  tag names, and any word to reword
posts/02 - Adventures/             a link under "Explore": Adventures
posts/02 - Adventures/<name>/index.md
                                   a post, its photos next to it
posts/02 - Adventures/<name>/gallery/
                                   the photos at the end: "01 - The view.jpg",
                                   the photo on top too: "cover - The view.jpg"
posts/02 - Adventures/<name>/routes/
                                   the routes on a map above them
posts/view.yaml                    optional, how every folder's posts show
posts/03 - My races/view.yaml      optional, how a folder's posts show
posts/04 - About me/index.md       a page of its own, About me
```

**The folders in `posts` are the links under "Explore"** in the sidebar. The number at the start of a folder's name puts them in order, and the rest is the link's name: `02 - Adventures` is Adventures. A folder holds posts, one folder each, or, with its own `index.md`, is a page, like About me. Your blog's address opens the first one: right now the Manual, these articles. Done with them? Delete the `01 - Manual` folder, and Adventures is your home. A new folder, like `05 - Gear`, is a new link with nothing else to change.

A file called `index` is the way in to whatever it's in: `site/index.yaml` is your site's settings, `posts/02 - Adventures/<name>/index.md` the text of a post, its photos next to it.

## Your blog's settings

The file **`site/index.yaml`** holds the settings of the whole blog. Each line is a name, a colon and a value, like `title: My trips`, and the file explains every line above it:

- `title` - the name of your blog
- `short-title` - optional, a shorter name shown under the icon when someone adds your blog to their phone's home screen
- `description` - one line about your blog, shown under its name
- `owner` - your name, shown as "by …"
- `colours` - optional, your own colours instead of the theme's, written like `"#b45309"`; the first is the colour of links and buttons. [htmlcolorcodes.com](https://htmlcolorcodes.com) helps you pick them.
- `email` - optional. With it, every post ends with a "Send me a comment" button.
- `language` - `en` for English or `de` for German: the language of everything around your posts, like "Explore", "The facts" and the dates
- `theme` - the look of your blog: `alps` (the one you're looking at), `basecamp` or `night`
- `theme-switcher` - with `true`, visitors can pick a theme themselves at the end of the sidebar. Try it on this blog!
- `home` - optional, the folder your blog's address opens instead of the first, by its name in small letters with dashes: `home: adventures`

Any part of a settings file can be a file of its own, named after it: `site/facts.yaml` is the `facts:` of `site/index.yaml`, and `languages/en/tags.yaml` could hold the `tags:` of `languages/en.yaml`.

The pictures and the About page are files too:

- **`site/cover - ….jpg`** - your photo, shown next to the blog's name. To change it, drag your own photo from your computer into the `site` folder in the file list on the left of the editor, named `cover - ` and what's in it, like `cover - Me on the summit.jpg`, and delete Bella's. Without one, the sidebar has no photo. A square photo works best.
- **`site/favicon.svg`** - optional, the little icon in the browser tab.
- **`posts/04 - About me/index.md`** - your About me page. Change the text, then drag your own photo into the same folder, named `cover - ` and what's in it, like `cover - Me on the summit.jpg`, and delete Bella's.

**Every word around your posts** can be changed too, in `languages/en.yaml` (or `de.yaml` for German). For example, to call the Region column and fact "Canton", add:

```yaml title="languages/en.yaml"
facts:
  region: Canton
```

The file says where to find the list of every word you can change.

## Writing your first post

Every post is its own folder inside a folder of `posts`, like `posts/02 - Adventures`. In it is a file called `index.md` with the text, and the photos sit right next to it.

1. On the far left of the editor, click **FM** (Front Matter): it shows your posts and pages as cards.
2. Click **Create content**, pick **Adventures** and type the post's title, like `My first trip`. The editor makes its folder, named after the date and the title (`2025-06-01-my-first-trip`), with a file called `index.md` in it, and opens it. The two folders' names are the post's address on the web: `/adventures/2025-06-01-my-first-trip`.
3. Write the post. The part between the two `---` lines at the top describes the post: its title, a sentence or two about it (`excerpt`), date, tags and so on. You don't need to write it yourself: the form on the left fills it in, and says what each part is for. Everything below the second `---` is the story:

```markdown title="posts/02 - Adventures/2025-06-01-my-first-trip/index.md"
---
title: My first trip
excerpt: Up the fjord by boat, down on foot.
date: 2025-06-01
tags:
  - hiking
---

The story. A blank line starts a new paragraph.

## A heading

**Bold**, *italic*, and [a link](https://example.com).
```

The buttons at the top of the editor make the selected words **bold** or *italic*, a heading, a list or a link. Type the first letters of `photo`, `map`, `link`, `heading`, `good` or `bad` in the story and the editor offers to write the rest; the <kbd>Tab</kbd> key jumps to the next part to fill in.

The excerpt is the first paragraph of the post, a bit larger than the story after it, so don't write it again in the story. It's also what people see before they open the post: on its card on the Adventures page, under its link when it's shared, and in your blog's RSS feed, with its title, its photo on top and the link to it. It's plain text: links and *italic* belong in the story.

4. When it's ready, switch on **Published** in the form.

The preview of your blog in the other tab shows your post every time you save. A couple of minutes after you switch on **Published**, it's on your blog.

### The photo on top

The big photo at the top of a post, also shown on its card on the Adventures page, is the photo in the post's `gallery` folder (see below) named `cover - ` and what's in it:

```
posts/2025-06-01-my-first-trip/gallery/cover - The fjord from the top.jpg
```

It's in the photo gallery too, where it was taken among the others.

Drag the photo from your computer onto the post's `gallery` folder in the file list on the left (the files icon, two sheets of paper, at the far left). To change a name, right-click the file and pick **Rename**. The words after `cover - ` are read out to people who can't see the photo. Photos straight from your phone are fine: when the editor saves them to GitHub, it makes them smaller first (AVIF, still sharp on a big screen, keeping only where and when they were taken) and changes their names in the story to match. On your own computer, `pnpm optimise` does the same, and sends the originals to the Trash, so you can put one back. An iPhone's HEIC photo it reads only on a Mac: anywhere else, send it from the phone as JPEG; in the editor, the **Smaller photos and routes** button at the bottom does it for every photo and route already there. The About page's photo is named the same way, but sits next to its text, in `pages/about`.

### Photos in the story

Drag a photo into the post's folder and put it in the story with a `!` (type `photo` and the editor writes it for you), its description in the square brackets and its name in the round ones:

```markdown title="posts/02 - Adventures/2025-06-01-my-first-trip/index.md"
![Lunch by the lake](./lunch.jpg)
```

### The photo gallery

The photos at the end of a post, in a grid that opens full screen when clicked, are the photos of a folder called `gallery` inside the post's folder, the photo on top among them. There's nothing to write for them:

1. On your computer, make a folder called `gallery` and put the photos in it.
2. Name each photo after what's in it, like `The view from the top.jpg`. The name is shown under the photo, and read out to people who can't see it.
3. To put them in order, start the names with a number and ` - `: `01 - The view from the top.jpg`, `02 - Lunch by the lake.jpg`. Photos without a number, like the photo on top, go where they were taken among the others (phones and cameras save when), else last.
4. Drag the whole `gallery` folder from your computer onto your post's folder in the editor's file list.

A photo's name can't have a `?` or `#` in it.

### Links to your other posts

Link to another post by its `index.md`, and the link takes your readers to that post:

```markdown title="posts/02 - Adventures/2025-06-01-my-first-trip/index.md"
Like on [Bella's trip to the alp](../../02%20-%20Adventures/2025-06-01-up-to-the-alp/index.md).
```

### Not finished yet?

A new post starts with **Published** switched off in the form (`published: false`): you see it in the preview, but it stays off your blog until you switch it on. That works for any post, to take it offline for a while.

[Bella's alp post](../../02%20-%20Adventures/2025-06-01-up-to-the-alp/index.md) shows everything else a post can have, like the table of facts. Open it in the editor and copy whatever you need.

## Checklists

A list in your story can show a little badge in front of each line instead of a dot: a green plus for what went well, a red minus for what didn't, a question mark, a star. Write the symbol in square brackets after the `-`, or type `good`, `bad`, `question` or `star` and let the editor write it:

```markdown title="posts/02 - Adventures/2025-06-01-my-first-trip/index.md"
## What I learned

- [+] **Started at sunrise**
  The ridge was ours alone until ten.
- [-] **Only one litre of water**
  No streams above the tree line.
- [?] Is the north ridge easier?
```

A bold first line works as the heading of the point, and the next line, starting with two spaces, as its text.

| You write | You get |
|---|---|
| `- [+]` | <span class="check-mark" data-check="plus" role="img" aria-label="Plus"></span> |
| `- [-]` | <span class="check-mark" data-check="minus" role="img" aria-label="Minus"></span> |
| `- [x]` | <span class="check-mark" data-check="done" role="img" aria-label="Done"></span> |
| `- [ ]` | <span class="check-mark" data-check="todo" role="img" aria-label="To do"></span> |
| `- [?]` | <span class="check-mark" data-check="question" role="img" aria-label="Question"></span> |
| `- [!]` | <span class="check-mark" data-check="important" role="img" aria-label="Important"></span> |
| `- [i]` | <span class="check-mark" data-check="information" role="img" aria-label="Information"></span> |
| `- [*]` | <span class="check-mark" data-check="star" role="img" aria-label="Star"></span> |

## Maps

Recorded your route with a watch or an app like Strava or Komoot? Most of them can save it as a **GPX file**. Make a folder `routes` in the post's folder and drag the file into it, named `route.gpx`. A watch's file of several MB is fine too: saving it makes it about 100 KB, keeping its shape, altitudes and times. There's nothing to write: your route appears on the map (OpenStreetMap, anywhere in the world) after the story, above the photo gallery, with a link under it to download the file.

```
posts/2025-06-01-my-first-trip/index.md
posts/2025-06-01-my-first-trip/routes/route.gpx
```

A trip of several days can have a route a day, numbered and named like the photos: `routes/01 - Up to the hut.gpx`, `routes/02 - Over the pass.gpx`. Each gets its own colour on the map and on the altitude profile, and its name under the map; a click on a day's stretch of the profile zooms in on it.

The button at the map's top right opens it big, and the mountain button under its zoom (**Show in 3D**) tilts it over the mountains; pressed again, the map lies flat. If the file has altitudes (most do), an **altitude profile** runs along the bottom of the map: point at it to see how far you are from the start and the end, how much you've climbed and how much is still to come, while a little walker shows the spot on the map. Press ▶ and the walker walks the whole route. The **Altitude** switch hides it.

Bella's post has one, have a look at [Example: Up to the alp for the summer](../../02%20-%20Adventures/2025-06-01-up-to-the-alp/index.md).

### Places on the map

The `points` of a post (see [Filters](#filters)) get a dot on the route's map when you give them a `latitude` and `longitude`. In the form they're under **Places on the way**. Hover a dot and it shows the point's name and altitude:

```yaml title="posts/02 - Adventures/2025-06-01-my-first-trip/index.md"
points:
  - name: The Bussalp
    altitude: 1790
    latitude: 46.65099
    longitude: 7.99203
```

To find them, right-click the place on [Google Maps](https://maps.google.com): the first line it shows, like `46.65099, 7.99203`, is the latitude and the longitude. On [map.geo.admin.ch](https://map.geo.admin.ch) they are the line next to **WGS 84**. A point without them is still in the table, just not on the map. A place you pass twice only needs them the first time.

### Photos on the map

There's nothing to write for these. Phones and many cameras save where a photo was taken inside the photo itself (its GPS, in the EXIF). Every photo in the post's `gallery` folder that has it appears on the route's map as a small photo on a pin, the pin's tip where it was taken, and a click on it opens it full screen. The other way round, a photo opened full screen has **Show on the map**.

Your photos don't show up on the map? The GPS was taken out on the way: some apps remove it when they export or resize a photo (Apple Photos: in the export, turn on **Include location information**). The photos on your blog never have it, only the ones you put in: the blog makes its own copies of them without it. Mind that the ones you put in are in your blog's repository, which anyone can see.

## Tags

Tags are short words you give your posts, like `hiking` or `winter`. They show on each post, and the **Filter** of your home page, Adventures, lists them all: click one and only the posts that have it are left. Click two, and you get the posts that have either. A tag on a post opens the page with it picked, and the address keeps what's picked: bookmark it, or send it.

In the form, pick a post's tags from the list of the ones you have, or type a new one and click **+**. To rename a tag in all your posts at once, or merge two, open **FM** → **Taxonomies**. Write a tag in lower case, with `-` instead of spaces: `trail-running`. It shows as **Trail Running**. To show it differently, give it a name in `languages/en.yaml`:

```yaml title="languages/en.yaml"
tags:
  trail-running: Trail running
  via-ferrata: Via ferrata
```

## Filters

Next to the tags, the **Filter** of your Adventures page has Country, Region, Grade, Fun scale, Rating, Ascent, Distance, Duration and Gradient. You don't write these yourself. They come from what you write at the top of a post, under its title, date and tags (in the form, everything from **Location** down). Everything there also appears as a table at the start of the post, in the order you wrote it:

```yaml title="posts/02 - Adventures/2025-06-01-my-first-trip/index.md"
title: My first trip
date: 2025-06-01
tags:
  - hike
country: Norway     # words: each one a choice in its filter
region: Lofoten     # a few: [Lofoten, Senja]
grade: T4
fun: Type 2         # the fun scale: Type 1, 2 or 3
rating: 4           # 1 to 5 stars
distance: 12.5      # km
ascent: 1070        # m
duration: "6:30"     # hours:minutes
Parking: By the church   # any word of your own is a row too
```

**Country**, **Region**, **Grade** and **Fun scale** offer what your posts say, each as written. **Rating** is simply the stars: a post with `rating: 4` is under ★★★★☆.

The other four sort every post into a range, like "less than 1500 m":

| Filter | Comes from | Bella's alp post |
|---|---|---|
| Ascent | `ascent` | 1,180 m → **< 1500 m** |
| Distance | `distance` | 11.2 km → **< 15 km** |
| Duration | `duration` | 6 h 30 → **< 10 h** |
| Gradient | `ascent` divided by `distance` | 1,180 m in 11.2 km = 10.5 % → **< 15 %** |

The ranges aren't fixed: they adapt to your posts. Say you have three posts with an ascent of 800 m, 1,180 m and 2,300 m. Ascent then shows:

- **< 1000 m** - the 800 m post
- **< 1500 m** - the 1,180 m post (everything from 1,000 to 1,500 m)
- **> 1500 m** - the 2,300 m post, and anything bigger

Write a fourth post with 1,800 m and a new range **< 2000 m** appears, while the last one becomes **> 2000 m**. Each range ends at a round number, and a filter never has more than 5 of them. A post without that number simply isn't in that filter.

## Search

Your readers can search all your posts: the **Search** button (on a phone, the magnifying glass at the top), or **Cmd+K** (**Ctrl+K**) or **/** on any page. It finds the posts with every word they type, in the title, the excerpt, the tags, everything at the top of the post (Country, Region...), the names of your points and the story. The start of a word is enough, and a typo is forgiven: `lomnd` finds Lomond. Each result shows where the words were found, marked, and opens the post. There's nothing to set up: your blog makes it when it's built.
