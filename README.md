# Hiwonder Docs

This repository contains the Hiwonder VitePress documentation portal.

Production URL:

```text
https://wiki.hiwonder.com/
```

The site is built with VitePress `base: '/'`. Each top-level product category has
its own Markdown page under `docs/docs/`, in the order of the numbered filenames.
Sidebar links open the category page and its section, for example:

```text
https://wiki.hiwonder.com/docs/3_Raspberry_Pi.html#robotics
```

The homepage opens the first category. Legacy homepage anchors such as
`/#raspberry-pi` redirect to the matching category page. Page prefetching is
disabled so opening a category does not preload the other category pages.

## Local Development

```bash
npm ci
npm run docs:dev
```

## Build

```bash
npm run docs:build
```

The build command also updates the staged static files used for deployment in:

```text
projects/Hiwonder-docs/en/latest/
```

Nginx maps `wiki.hiwonder.com` root paths to that staged GitHub Pages directory.
