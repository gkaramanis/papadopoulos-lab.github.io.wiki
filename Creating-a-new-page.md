# Creating a new page

Blog posts are published by opening an issue. A new **page**, the kind that appears in the top menu, means editing the site source.

You do not need to install anything. The site is rebuilt automatically whenever a change reaches the `main` branch, so you can do all of this in your browser on GitHub. Editing locally works too, if you prefer.

## 1. Create the file

Pages live at the top level of the repository, one `.qmd` file each. Name it after the address you want, so `resources.qmd` becomes `resources.html`.

On GitHub, use **Add file** then **Create new file**.

Start with the front matter, the block fenced by `---` at the very top:

```yaml
---
title: "Resources"
description: |
  Reading lists and links for people working on transgender health
draft: true
---
```

Then write the body in Markdown below it.

Only `.qmd` files become pages. A `.md` file is ignored, so notes kept in the repository never end up published.

## 2. Keep it hidden while you write

`draft: true` hides the page completely. It stays out of the menu, the search index and the sitemap, and anyone reaching the address gets a blank page.

Leave it there until the page is finished. Delete that one line to publish.

## 3. Add it to the menu

Open `_quarto.yml` and add the file under `navbar: right:`, in the position you want:

```yaml
  navbar:
    right:
      - people.qmd
      - resources.qmd
      - publications.qmd
```

A draft page is skipped automatically, so you can add it now and it will appear only once you remove `draft: true`.

## 4. Commit

Commit to `main`, or open a pull request if you would rather someone looked first.

A GitHub Action then renders the site and publishes it. Watch it under the **Actions** tab. It takes a few minutes. If the run fails, the page had an error in it and the live site is left untouched.

## Seeing a draft before you publish it

Draft pages are blank on the live site by design, so you cannot preview one there.

If you work locally and have [Quarto](https://quarto.org/docs/get-started/) installed, this renders every draft in full and puts them back in the menu:

```bash
quarto render --profile drafts
```

Then open the files it writes into `_site/`. A normal `quarto render` and the published site are unaffected.

## Making a page that lists other pages

Publications, Presentations and Blog are listings. They collect every file in a folder and show them as cards, so you add an entry by adding a file rather than by editing the listing page.

To make one, create a folder for the entries and point the page at it:

```yaml
---
title: "Workshops"
listing:
  contents: workshops-items
  type: grid
  grid-columns: 2
  sort: "date desc"
---
```

Each file in `workshops-items/` then needs a `title` and a `date` in its front matter.

## Styling

The site has its own styles in `custom.scss`. Rather than writing new CSS, reuse what the other pages use:

| class | what it looks like | used on |
| --- | --- | --- |
| `.profile-card` | bordered white card with a round photo | People |
| `.project-card` | bordered card for a project or study | Projects, For Participants |
| `.research-area` | tinted block for a short topic summary | Home |
| `.status-badge` | small pill, such as Ongoing | Projects |
| `.listing-tags` | small grey tag | Projects |

Apply one by wrapping the content in a fenced div:

```markdown
::: {.research-area}
**Epidemiological research**\
We conduct large-scale population studies using Swedish health registries.
:::
```

## Images

Put images in `resources/` and link them relatively, as `![](resources/name.jpeg)`.

Photographs come off a phone or camera far larger than the site needs, and the browser downloads the whole file however small it is displayed. Shrink them first. For a profile photo, crop square on the face and resize to 460 pixels, which lands around 35 KB.

Paper PDFs go in `articles/` instead, named `<year>-<first author surname>.pdf`. The publications page picks them up on its own and adds a PDF link to the matching entry.
