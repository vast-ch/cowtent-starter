# Changelog

## v0.21.0 - 2026-12-31

- **Bella's stories:** a few hints that she's a vegan and a feminist
  (#MooToo): her About me, her walk up to the alp and her races.

## v0.20.0 - 2026-12-31

- **Manual:** the Help folder is the Manual (`/manual`), first in the
  menu; Adventures, My races and About me show how things work.
- **Bella's races:** five she has run, around Interlaken and
  Grindelwald, with their times, places and starts, so Year by year,
  Stats, Pace vs gradient and Map have something to show.
- **My races:** a scatter graph, Pace vs gradient (`as: scatter-graph`),
  and a map of where each race starts (`as: map`).
- **Manual (05 Views):** every list of My races, the colours of a
  race's facts, and a list's name in `languages/en.yaml`.

## v0.19.0 - 2026-12-31

- **`as: bar-graph`** in My races' stats, as cowtent calls a bar graph
  now.
- **Help (05 Views):** a scatter graph of your races, pace against
  gradient (`as: scatter-graph`).

## v0.18.0 - 2026-12-31

With cowtent-core v0.34.0:

- **The folders of `posts/` are your blog's menu:** `01 - Help`,
  `02 - Adventures`, `03 - My races` and `04 - About me`, each a link
  under Explore, a post its page at `/<folder>/<post>`. There are no
  `pages/`, no `site/menu.yaml` and no `views/`.
- **A folder's `view.yaml`** says how its posts show. Adventures' is a
  copy of cowtent's own, its settings commented out; My races writes
  its lists out, Year by year and Stats. 05 Views says how a
  `view.yaml` in `posts/` or in a post's folder works, and how to show
  your races on a map.
- **`site/facts.yaml`** is what each key of a post is, and
  **`site/files.yaml`** which files are a post's map, gallery and cover,
  both copies of cowtent's to change. 02 Writing your blog says so.
- A race's Top is the percent of the finishers you were in, with its
  category top and the DNF rate.

## v0.17.0 - 2026-12-30

With cowtent-core v0.33.0:

- **Search:** 02 Writing your blog says how readers search your posts,
  a typo forgiven.
- **Adventures a page at a time:** the home's view has `per-page: 12`,
  and 05 Views says how to change it.
- **Every post has one page, `/post/<post>`:** the views are in two
  folders, `views/lists/` (`index.yaml` the home's, `races-all.yaml`,
  `races-statistics.yaml`) and `views/posts/` (`index.yaml`, every post's
  page); a title in a list opens its post. 05 Views and 02 Writing your
  blog say so.
- **Show the source:** 04 Advanced topics says the button is at a post's
  end. `views/posts/index.yaml`: the date the first fact, the points the
  map's.

## v0.16.0 - 2026-12-30

With cowtent-core v0.32.0:

- **An excerpt is plain text:** 02 Writing your blog says so, and 03
  Advanced topics has its link to the views article back in its story.

## v0.15.0 - 2026-12-30

With cowtent-core v0.31.0:

- **A post's excerpt is its first paragraph:** the posts' opening
  sentences moved into their `excerpt:`, and 02 Writing your blog and the
  editor's form say so.

## v0.14.0 - 2026-12-30

With cowtent-core v0.30.0:

- **A post's maps are its `routes/` folder,** none in its text: 02
  Writing your blog says so.
- **Every post has an `excerpt:`,** a sentence or two: the editor's form
  has it, 02 Writing your blog says where it shows, the RSS feed among
  them (each post's title, excerpt, cover and link).
- **02 Writing your blog** says the map's 3D is the mountain button
  under its zoom.

## v0.13.0 - 2026-12-29

With cowtent-core v0.27.0:

- **A post's cover is in its `gallery/` folder,** `gallery/cover - …`,
  shown in the gallery where it was taken: Bella's alp post, 02 Writing
  your blog and 01 Getting started say so. The views `adventure`, `race`
  and `adventures` with `cover:` and `gallery:`, the same as
  cowtent-core's.
- **A post's routes are in its `routes/` folder:** Bella's alp post's is
  `routes/route.gpx`. 02 Writing your blog says so, with several routes
  named like the photos (`routes/01 - Up to the hut.gpx`), their names
  under the map with the links to download them.
- **No moving time:** a post's time is its `duration`, in the editor's
  form, 02 Writing your blog and Bella's alp post.
- The views `adventure` and `race` with `map:`, the same as
  cowtent-core's. 05 Views without a race's own `race.gpx`.

## v0.12.0 - 2026-12-29

With cowtent-core v0.26.0:

- **Pages wire a view's fields to pages:** `links:` in the pages
  `index` and `races-all` (`title: ../race/index.md`), the same as
  cowtent-core's.
- **A post's links to read more are `references:`:** in the view
  `race`, the race table of 05 Views and Bella's alp post.
- **05 Views,** shorter: `links:`, and every line a view block can
  change, under "Changing a view on its page". A block can't change
  `as:`, the view's own.
- **02 Writing your blog:** any part of a settings file as a file of its
  own, in one sentence.

## v0.11.0 - 2026-12-29

With cowtent-core v0.25.0:

- **Bella's settings in `site/`:** `site/index.yaml`, the menu in
  `site/menu.yaml`, the sidebar photo `site/cover - Bella looking
  straight into the camera.jpg` (the alt text in its name, like a
  post's cover) and the icon `site/favicon.svg`.
- **Copies of cowtent-core's views and pages,** to look at and change:
  the views `adventures`, `adventure`, `races-all`, `races-statistics`
  and `race`, and the pages `index` (the home), `adventure`,
  `races-all`, `races-statistics` and `race`. Deleting one changes
  nothing: core's is there.
- **Addresses:** an adventure's page is `/adventure/<post>`, a race's
  `/race/<post>`.
- **Bella's menu** has "My races" as a heading over "Year by year" and
  "Stats". Her name is plain text.
- **02 Writing your blog:** the `site/` files, the menu, a part of a
  settings file in a file of its own (`site/menu.yaml` is `menu:` of
  `site/index.yaml`), and a file called `index` as the way in to its
  folder, `pages/index/index.md` to the whole blog. `pnpm optimise`
  sends the originals to the Trash and reads an iPhone's HEIC on a Mac.
- **05 Views:** pages showing views and `link:`, the fields a view
  shows (`columns:`) and filters by (`filter:`), a field of your own in
  `site/data.yaml`, the words under `data:`, the menu's headings.
- **04 Advanced topics:** widths are `xs`, `sm`, `md`, `lg`, `xl` and
  `full`, `md` without `width:`. The races pages are `full`.

## v0.10.0 - 2026-12-29

- With cowtent-core v0.24.0, the home is the view called `index`: no
  `pages/adventures` and no `home:` in site.yaml, the menu links it with
  `page: index`. 05 Views says how to change it.
- A race's name in the races tables opens its page among the races,
  `/races/<post>`, with its race numbers, and a `race.gpx` next to the
  post is the course there. 05 Views says so.

## v0.9.0 - 2026-12-29

- With cowtent-core v0.23.0, a post's front matter is flat: its facts
  sit at the top under the title, date and tags, no `facts:` or
  `race:` block. Bella's posts and the editor's form are written so; a
  race is a post tagged `race`.
- 05 Tables is 05 Views: `views/<name>.yaml`, ```` ```view ```` blocks
  with `view:` and `layout:`, and words under `views:` in the language
  files.

## v0.8.0 - 2026-12-28

- Photos and routes get smaller by themselves on every save, with
  cowtent-core v0.22.0's `cowtent optimise`: AVIF covering 1600×1200
  with GPS and capture time, GPX tracks at most 1500 points. A
  pre-commit hook does the new files (`pnpm install` sets it up), the
  **Smaller photos and routes** button at the bottom of the editor and
  `pnpm optimise` every file. 02 Writing your blog says so.

## v0.7.3 - 2026-12-27

- With cowtent-core v0.21.0, the photos are AVIF only: Bella's blog
  is smaller again (8.7 MB → 7.4 MB built).

## v0.7.2 - 2026-12-27

- With cowtent-core v0.20.0, the photos are WebP only: Bella's blog
  is smaller to host and quicker to build.

## v0.7.1 - 2026-12-27

- 05 Tables goes from easy to advanced: your Adventures page first,
  then your races, picking your own rows, words, and your own kind of
  table with a short example.
- 02 Writing your blog lists `home`, `menu` and `colours` in the
  settings, as `site.yaml` has them.

## v0.7.0 - 2026-12-27

- Tables of posts, with the next cowtent-core: a new how-to, 05 Tables,
  has both kinds of tables: the ones you write in a post (moved from 04
  Advanced topics) and the ones your posts make, like every race you ran
  or signed up for, each a post with a `race:` block. Bella has a My
  races page in her menu, with a race she's signed up for (`listed:
  false`, so not on her Adventures page yet) and her races year by year.
- The `years` view is bar charts now, of races, kilometres and metres
  a year (`as: graph`); 05 Tables tells how to have it as a table.
- Bella's alp post is "Example: Up to the alp for the summer", so it
  reads as the example it is next to the how-tos.
- An Adventures page, the list of her posts with a Filter, is first in
  her menu and what her blog's address opens (`home: adventures` in
  `site.yaml`), 5xl wide for the cards.
- Country, region, grade and fun scale are facts now, not tag groups
  (`country/norway`): the posts and the form say so, and 02 Writing
  your blog tells how they become filters. A filter is in the address,
  to bookmark or send.
- 01 Getting started has the short version: what you'll do most, at a
  glance, and a whole post.
- The form has no Featured, which did nothing.

## v0.6.0 - 2026-12-27

- Wider pages, with cowtent-core v0.18.0: `width:` at the top of a post or
  page (`4xl` … `7xl`, or `full`) makes it wider, for a page of wide
  tables. 04 Advanced topics tells how.

## v0.5.0 - 2026-12-06

- Show the source, with cowtent-core v0.17.0: `show-source: true` in
  site.yaml puts a button on every post that opens its Markdown next to
  the post, scrolled together. On for Bella's blog; 04 Advanced topics
  tells how.

## v0.4.0 - 2026-12-06

- Tables your readers can sort and filter, with cowtent-core v0.16.0: a
  new how-to, 04 Advanced topics, shows how (`<!-- sort filter -->` on
  the line above a table), and type `table` in a post for the editor to
  write one. Bella's alp post has one, the herd that walked up.

## v0.3.1 - 2026-12-03

- 01 Getting started starts with the shortest way to a blog: the big
  Start your own blog button of the README, the editor and the blog side
  by side, change a few words of a sample post, done. Putting it online
  on GitHub Pages follows under its own heading.

## v0.3.0 - 2026-11-26

- Your blog's editor in the browser, on GitHub Codespaces: one link, and
  the editor opens with your blog running in a tab next to it. Nothing to
  install, and no commits: it saves as you type and puts your changes
  online a couple of minutes later (GitDoc). The first save makes your
  own copy of the blog on GitHub.
- Posts as cards, and a form for what's between the `---` lines: title,
  date, Published, tags to pick from, featured and the facts, each with a
  line on what it's for (Front Matter CMS). A new post starts as a draft,
  with a few hints. Rename or merge a tag in all posts at once.
- Buttons for bold, italic, headings, links and photos, and snippets:
  type `photo`, `map`, `link`, `good` or `bad` and pick it from the list.
- The README and the how-tos start from the editor's link; the steps on
  the GitHub website are gone. Bella's posts say `published: true`.

## v0.2.16 - 2026-11-26

- cowtent-core v0.15.1, whose checks pass on this blog again.
- The how-tos: the map is OpenStreetMap, anywhere in the world, and a
  trip can have a route a day (`01 - route.gpx`, `02 - route.gpx`, …).

## v0.2.15 - 2026-11-26

- cowtent-core v0.15.0: the maps are OpenStreetMap, worldwide, in 3D too;
  a post can have several routes (`01 - route.gpx`, `02 - route.gpx`, …),
  each in its colour on one map and one altitude profile; the gallery is
  in rows, in its order.

## v0.2.14 - 2026-11-26

- cowtent-core v0.14.0: each theme's seven colours, and your own in
  `colours:` in site.yaml. The blog's `colour:` is gone: Bella now wears
  the theme's colours.

## v0.2.13 - 2026-11-26

- cowtent-core v0.13.3: a tick every 5 km on the altitude profile, and the
  photos' pins on the map no longer grow under the mouse.

## v0.2.12 - 2026-11-26

- cowtent-core v0.13.2: the photos on the altitude profile are pins, like
  on the map, their tip on the relief where each was taken.

## v0.2.11 - 2026-11-25

- cowtent-core v0.13.1: the arrows of a full-screen photo show on a
  phone too.

## v0.2.10 - 2026-11-25

- cowtent-core v0.13.0: a post's title rises into the mountains at the
  top as you scroll, and the altitude profile is wider.

## v0.2.9 - 2026-11-25

- **02 Writing your blog** tells of the altitude profile under the map
  and the walk along the route.
- cowtent-core v0.12.0

## v0.2.8 - 2026-11-25

- cowtent-core v0.11.1: a link to the map or a photo opens it again, and
  the map in 3D shows the terrain from the first click.

## v0.2.7 - 2026-11-25

- **02 Writing your blog** tells of the 3D button, the enlarge button at
  the map's top right, and the photos on pins.
- cowtent-core v0.11.0

## v0.2.6 - 2026-11-25

- **The cover is the gallery's first photo**, and on the map with GPS.
  02 Writing your blog says so.
- cowtent-core v0.9.0

## v0.2.5 - 2026-11-25

- **02 Writing your blog** says where the route's download link is now
  (the facts), that the map opens big, and that a photo opened full
  screen can be shown on the map.
- cowtent-core v0.8.0

## v0.2.4 - 2026-11-24

- **The map is `route.gpx`**: a post's route named exactly that is on the
  map above the gallery by itself, with nothing to write. 02 Writing your
  blog says so, and how to put another route in the story. Bella's post
  doesn't embed hers any more.
- cowtent-core v0.7.0

## v0.2.3 - 2026-11-23

- **Bella's photos are on her map**: her gallery's photos have GPS along
  her route, so her post shows the photos on the map by themselves.

## v0.2.2 - 2026-11-23

- **Places and photos on the map** in 02 Writing your blog: a point's
  `latitude` and `longitude` and where to find them, and the gallery's
  photos with GPS on the map by themselves. Bella's points are on her map.
- cowtent-core v0.6.1

## v0.2.1 - 2026-11-23

- **Cloudflare, Vercel and Render** in 03 Your own web address and other
  hosts: the few settings to type in once, the blog's address and your
  own domain on each
- `engines` in `package.json`, for hosts that take Node's version from
  there (Vercel)

## v0.2.0 - 2026-11-23

- **The guide in three parts**: 01 Getting started (from zero to your
  blog on GitHub Pages, nothing else), 02 Writing your blog (settings,
  posts, the cover photo, photos in the story, the gallery, links,
  checklists, maps, tags, filters) and 03 Your own web address and other
  hosts (a custom domain on GitHub Pages, Netlify)
- **Ready for Netlify**: `netlify.toml` is only the build command and the
  folder, everything else comes with cowtent-core's build, and the blog
  takes its address from Netlify
- Every build gets the newest cowtent-core, also where the host keeps
  `node_modules` between builds (`pnpm update cowtent-core` in the build
  script); pnpm and Node versions in `package.json` and `.node-version`

## v0.1.1 - 2026-11-23

- **Covers and galleries by file name**: the photo on top of a post or
  page is the one named `cover - <what's in it>.jpg` next to it, instead
  of `image:` in the front matter, and gallery photos are numbered with
  ` - `: `01 - Through town on the way up.jpg`

## v0.1.0 - 2026-11-23

The first version of Bella's Cowtent, the sample blog to fork.

- **site.yaml** with every setting explained, the `alps` theme and the
  theme switcher on
- **How to make this blog your own**: getting started on GitHub, the
  settings, writing a post, checklists, maps, tags, filters and your own
  web address
- **Up to the alp for the summer**: a post with everything a post can
  have: facts, a checklist, the GPX route on the map and a gallery
- An **About me** page, the cover photo, English words and tag names in
  `languages/en.yaml`
- Published to GitHub Pages on every commit, and every Monday, with the
  latest cowtent-core
