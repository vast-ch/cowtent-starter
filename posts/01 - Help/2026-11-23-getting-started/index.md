---
title: "01 Getting started"
excerpt: "Your own blog, a copy of this one, ready to make yours. You only need a web browser: there's nothing to install."
date: 2026-11-23
published: true
tags:
  - howto
---
## Your blog in a minute

1. Click the button. (Sign in to [GitHub](https://github.com) first, or make a free account.)

   [![Start your own blog](./start-your-blog.svg)](https://codespaces.new/vast-ch/cowtent-starter?quickstart=1)

2. Click **Create codespace**, then **Trust Folder & Continue**. After a minute or two you have the editor, and your blog in a tab next to it:

   ![The two tabs side by side: on the left the editor, with the blog's files in a list (posts, pages, site) and this post open as text; on the right the blog, Bella's Cowtent, exactly as it looks online.](./editor-and-blog.jpg)

3. On the left of the editor are your blog's files. The sample posts are in the `posts` folder, a folder for each: open a post's `index.md`, say `posts/2025-06-01-up-to-the-alp/index.md`, and change a few words.

That's it: your blog shows the change straight away. 🎉

## The short version

Everything you'll do most, at a glance. **02 Writing your blog** has the details.

| To | Do this |
|---|---|
| Write a post | Copy a post's folder in `posts/02 - Adventures`, rename it (`2026-07-01-my-trip`), change its `index.md` |
| Add photos | Drop them in the post's `gallery` folder; `cover - <what's in it>.jpg` is the big one on top |
| Show a map | Put your `route.gpx` in a `routes` folder in the post's folder |
| Make it filterable | Give it `tags:` and facts at the top (country, region, rating, distance, ascent...): the Filter of your Adventures page picks them up |
| Share a filter | Pick it, then copy the address: it opens with the same filter |
| Add a link to the menu | Add a folder to `posts`, like `05 - Gear`, with posts in it |
| Show posts as a table or charts | Give their folder a `view.yaml`: see **05 Views** |

A post, the whole of it:

```markdown title="posts/02 - Adventures/2026-07-01-my-trip/index.md"
---
title: My trip
date: 2026-07-01
published: true
tags: [hiking]
country: Switzerland
rating: 4
distance: 12.5
ascent: 900
---

What a day.
```

## Putting it online

Your blog is a folder of plain text files: one with the settings, and a folder for every post with its story and photos. **GitHub**, a free website, keeps them and turns them into your website every time you change one.

There's no button to press: the editor saves as you type, and a couple of minutes later puts your change on GitHub by itself. The first time, GitHub makes you your own copy of the blog to put it in (a **fork**, GitHub says): `github.com/<your username>/cowtent-starter`. Everything you write from now on goes there. To put it online, once:

1. Open your copy on GitHub. In its **Actions** tab, click **I understand my workflows, go ahead and enable them**.
2. Open its **Settings**, then **Pages** on the left, and set **Source** to **GitHub Actions**.
3. Back in the editor, change one more thing, anywhere.

Now watch the **Actions** tab of your copy: after two or three minutes the yellow dot turns into a green tick ✅, and your blog is online at:

```
https://<your username>.github.io/cowtent-starter
```

For the user `BellaTheCow`, that's `https://bellathecow.github.io/cowtent-starter`. You'll also find it under **Settings** → **Pages**. You made that! For another name at the end, rename your copy under **Settings** → **Repository name**: the address changes with it.

From now on, everything you change goes online by itself. If you see a red cross ❌ in the **Actions** tab instead, something in a file isn't right, and the old version simply stays online. Click the cross, then **build**, and the message tells you which file and what's wrong. Fix it, and it goes online by itself again.

## Coming back

Close the tab whenever you like: everything is saved. To write again, open [github.com/codespaces](https://github.com/codespaces) (bookmark it) and click your editor: it opens just as you left it. It's also under **Code** → **Codespaces** in your copy of the blog. Don't make a new one every time.

The editor runs on GitHub's computers, free for about 60 hours a month. It stops by itself half an hour after you stop writing, so it only counts the time you use it.

## What's next

Your blog still has Bella's posts, her About page and her photo. They show what a blog can have, and you can change or delete them whenever you like.

- **[02 Writing your blog](../2026-11-22-writing-your-blog/index.md)** - your settings and photo, writing posts, photos and galleries, maps, tags and filters.
- **[03 Your own web address and other hosts](../2026-11-21-web-address-and-hosting/index.md)** - an address like `bellascowtent.ch`, or your blog on Netlify instead of GitHub.
- **[04 Advanced topics](../2026-11-20-advanced-topics/index.md)** - wider pages, and your posts' Markdown next to them.
- **[05 Views](../2026-11-19-views/index.md)** - tables your readers can sort and filter, and how a folder shows its posts: your adventures, your races with graphs, or your own kind.
