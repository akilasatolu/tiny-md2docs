# Configuration

All settings go in `docs/_config.yml`. The minimum setting is the single `remote_theme` line.

The settings are listed in [_config.yml](../reference/site-config.md).

## Site information

```yaml
remote_theme: akilasatolu/tiny-md2docs@v0
title: My Docs
description: Documentation on how to use the product
lang: en
```

- `title` is the site name shown in the header and the browser tab.
- `description` is the description used by search engines and social media. It is shared by all pages.
- `lang` is the language of pages that are not in a language folder. It is used for `<html lang>`, the sidebar, and search. If you omit it, it is `en`. To use several languages, see [Multilingual](i18n.md).
- If you do not write `title`, the site name is the repository name for a project page (`https://user.github.io/repo/`), and the account name for a user page (`https://user.github.io/`). If you do not write `description`, the repository description (About) is used.

## Do not publish the original .md files

With only the `remote_theme` line, the original `.md` files are published along with the HTML pages (for example, `/guide/config.html` and `/guide/config.md`). The content is the same, but if you do not want them published, add these two lines.

```yaml
optional_front_matter:
  remove_originals: true
```

- A page that has front matter does not have its original `.md` published, even without this setting.
- Files with certain names, such as `README.md`, `LICENSE.md`, and `CONTRIBUTING.md`, do not become pages without front matter, and they are published as `.md` even with this setting. To make one a page, write an empty front matter (two `---` lines) at the top.
- `README.md` also becomes the top page of its folder when the same folder has no `index.md`. To stop publishing the original `README.md` in that case too, add the following.

```yaml
readme_index:
  remove_originals: true
```

## Logo and favicon

Write them at the top level of `_config.yml`.

```yaml
logo: /assets/images/logo.svg
favicon: /assets/images/favicon.svg
```

Write the paths as paths from the site root. Even for a project page (`https://user.github.io/repo/`), you do not need to add `/repo`.

The theme's on-screen text, such as buttons and the search box, is in English only.

## Sitemap

To publish a list of pages for search engines (`sitemap.xml`), add the [jekyll-sitemap](https://github.com/jekyll/jekyll-sitemap) plugin, which GitHub Pages supports, to `_config.yml`. If you already have `plugins`, add the line to it.

```yaml
plugins:
  - jekyll-sitemap
```

- The list also includes pages that are not in the sidebar, and `.html` and `.pdf` files. To leave a page out, write `sitemap: false` in its front matter. Pages left out of the list are still published.
- The plugin also creates `robots.txt`, which tells crawlers where the sitemap is. Crawlers read `robots.txt` only at the root of a domain, so it has no effect on a project page (`https://user.github.io/repo/`). Submit the URL of the sitemap in a tool such as Google Search Console.
- If you put your own `sitemap.xml` or `robots.txt`, the plugin does not create that file.

## 404 page

When you open a URL that does not exist, the theme shows its own 404 page ("Page not found" in English). You do not need to add one.
