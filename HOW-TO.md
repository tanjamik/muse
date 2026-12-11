# How to write a post

1. Make a new file in `_posts/` called `YEAR-MONTH-DAY-anything.md`
   for example: `2026-12-09-tuesday.md`
2. Put this at the very top:

```
---
title: Tuesday
type: short
---
```

3. Write underneath. Save. Upload it to GitHub. About a minute later it's on the site.

A copy-paste template with everything is in `_drafts/TEMPLATE.md`.

## type
`short` · `poem` · `essay` · `reading` · `image`
Each one gets its own page in the menu. Leave `type` out and it counts as `short`.

## Toggle
```
<details markdown="1">
<summary markdown="span">Title of the toggle</summary>

What's inside.

</details>
```

## Picture
Put the file in the `images/` folder, then write:
```
![](/images/photo.jpg)
```
For a big picture at the top of a post, add `cover: /images/photo.jpg` to the top part.

## Not ready yet?
Keep it in `_drafts/`. It won't show on the site.

## Change the site name, tagline or your name
Open `_config.yml` and edit the first lines.
