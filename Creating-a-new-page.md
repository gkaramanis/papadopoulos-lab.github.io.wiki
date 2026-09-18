# Creating a new page

Blog posts are published by opening an issue and need no coding. A new **page**, the kind that appears in the top menu, is different: it means editing the site source. You need the repository cloned and [Quarto](https://quarto.org/docs/get-started/) installed.

## 1. Create the file

Pages live at the top level of the repository, one `.qmd` file each. Name it after the URL you want, so `resources.qmd` becomes `resources.html`.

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

Only `.qmd` files become pages. A `.md` file is ignored, which is deliberate, so that notes kept in the repository never end up published.

## 2. Keep it hidden while you write

`draft: true` in the front matter hides the page completely. It stays out of the menu, the search index and the sitemap, and anyone reaching the URL gets a blank page.

Leave it in place until the page is finished. Delete that one line to publish.

## 3. Add it to the menu

Open `_quarto.yml` and add the file to the list under `navbar: right:`, in the position you want it to appear:

```yaml
  navbar:
    right:
      - people.qmd
      - resources.qmd
      - publications.qmd
```

A draft page is skipped here automatically, so you can add it now and it will appear only when you remove `draft: true`.

## 4. Preview it

```bash
quarto preview
```

This opens the site in your browser and reloads as you save. A draft page will not be in the menu, so open its address directly, adding `/resources.html` to the address the preview prints.

Stop the preview with Ctrl-C.

## 5. Publish it

1. Remove `draft: true` from the front matter
2. Run `quarto render`
3. Commit **both** the `.qmd` file and everything that changed inside `docs/`
4. Push

The `docs/` folder is the built website that GitHub serves, which is why it has to be committed too. The site updates a minute or two after the push.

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
  sort: date
---
```

Each file in `workshops-items/` then needs a `title` and a `date` in its front matter.

## Styling

The site has its own set of styles in `custom.scss`. Rather than writing new CSS, reuse what the other pages use:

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
