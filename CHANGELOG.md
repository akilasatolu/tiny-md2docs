# Changelog

## v0.6.1

- Pages with translations now list them in `<head>` (`hreflang`)
- The documentation explains how to link to files for download
- The changelog is now written in English

## v0.6.0

This version has breaking changes.

- Removed the search helpers. A mistyped word (one character different) is not found. Searching "サーバー" does not find "サーバ". Searching "設定の方法" does not find "設定方法"
- Pressing the `#` of a heading copies the URL of the heading (until now it moved to the heading)
- To stay on the previous version, use `remote_theme: akilasatolu/tiny-md2docs@v0.5.3`

## v0.5.3

- Removed the "Skip to content" link
- Fixed: when going back with Shift+Tab, the selected link or button was hidden behind the header
- Fixed: the description of the heading link overlapped the name of the heading read by screen readers (except headings that contain images)
- Added to the documentation notes on how to write `nav.yml`, and how to set `lang` for sites that are not in English

## v0.5.2

- Fixed: on phones and tablets, scrolling while the search results were open moved the page behind
- Fixed: on phones, scrolling while the menu was open moved the page behind
- Search shows "Searching…" while loading, and "Search is not available" when the list of pages cannot be loaded. Results closed during loading no longer open later
- Closed search results can be shown again by selecting the search box again or with the ↓ key
- Set the limit of the total CSS and JS size to 11 KB

## v0.5.1

- Fixed: when a heading had `&`, `<`, or `>`, text such as `&amp;` appeared in the tab, sidebar, table of contents, search, and so on. `&amp;` and the like written in front matter or in names in `nav.yml` appear as characters such as `&`
- Fixed: on pages that start with `##` or `###`, the same heading appeared twice. No h1 is added to these pages
- Search looks at the whole body of each page (until now, only the first 5000 characters)
- Made the build faster when the sidebar is ordered automatically on sites with many folders and pages
- The browser tab of a page that does not start with a heading now includes the file name, not only the site name. The tab of the 404 page is "404 | site name"
- Printing includes the content of closed collapsible blocks (in supporting browsers)
- Fixed the explanation of the heading used as the page name

## v0.5.0

- GitHub alerts (`> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`) are shown as colored boxes. This changes the look of alerts that appeared as text until now
- Added `{: .tip }`, `{: .important }`, and `{: .caution }`
- Added the color variables `--tm2d-tip`, `--tm2d-important`, and `--tm2d-caution` (`--tm2d-dark-…` for dark mode)
- Added to the documentation how to show Mermaid diagrams and math with `_includes/body-custom.html`

## v0.4.0

This version has breaking changes.

- Removed the `theme_options` setting. It is ignored
- Rewrite the logo and favicon as `logo` and `favicon` at the top level of `_config.yml`
- The on-screen text is fixed to English (also on Japanese and Korean sites)
- Dark mode can no longer be fixed to `light` or `dark`. It follows the OS setting, and a toggle button appears
- Removed `_includes/t.html`. If you have copies of theme files in `_includes` or `_layouts` that call `t.html`, the build fails, so replace those calls with text
- Removed the `theme_options` page of the reference
- To stay on the previous version, use `remote_theme: akilasatolu/tiny-md2docs@v0.3.3`

## v0.3.3

- Fixed: Japanese tables with many columns wrapped one character per line, and long URLs made the screen overflow sideways
- In the automatic sidebar order, a folder without `index.md` uses the heading of `README.md` as the group name
- In the automatic sidebar order, `index.md` (or else `README.md`) comes first in each folder. In folders with files whose names come earlier, the order and the previous and next links change
- Added to the documentation how to write curly braces, the top page, unsupported writing, and so on

## v0.3.2

- Fixed: the hover background of the × button in the search box overlapped the border
- Set the limit of the total CSS and JS size to 10 KB

## v0.3.1

- Reduced the size by removing comment lines and indentation from the JavaScript
- Fixed a bug where pressing the dark mode toggle button caused an error and the name of the button read by screen readers did not change

## v0.3.0

This version has breaking changes. The theme is narrowed down to the necessary features.

- Multiple languages are supported only by splitting into language folders (such as `docs/ja/`). The file name method (`x.ja.md`) can no longer be used. To move:
  - Make `docs/x.ja.md` into `docs/ja/x.md`. Fix links between pages, image paths, and URLs in `nav.<lang>.yml` (`/x.ja.html` becomes `/ja/x.html`). The published URLs change too
  - You can delete the `lang_layout` line
  - Folders with two-letter names such as `it/` and `id/` are treated as languages
- Removed the settings `sidebar`, `search`, `prev_next`, `toc`, `breadcrumb`, `code_copy`, `top_link`, `heading_link`, `github_link`, `search_content_limit`, and `lang_layout`. They are ignored, and the parts are always shown
- Removed breadcrumbs, "Back to top", the highlight of the current heading in the table of contents, and the search ranking adjustment by `Intl.Segmenter`
- To stay on the previous version, use `remote_theme: akilasatolu/tiny-md2docs@v0.2.2`

## v0.2.2

- You can add to the end of `<head>` and just before `</body>` with `_includes/head-custom.html` and `_includes/body-custom.html`
- The theme can be loaded with `@import "{{ site.theme }}";`
- Added the `post` layout. Posts (`_posts`) are shown in the theme's screen
- The copy button also appears on `{% highlight %}` code (line numbers are not copied)
- The theme's logo images (`/assets/images/tm2d-mark.svg` and `tm2d-wordmark.svg`) are not distributed

## v0.2.1

- Added `theme_options.lang_layout: folder`. You can also choose to support multiple languages with language folders (such as `docs/ja/`). Put pages in the language of the site's `lang` directly under `docs/`. Without this setting, the language is decided by the file name as before
- When moving from the folder structure of `v0.1.5` or earlier, add `lang_layout: folder` and delete `lang` from `defaults` in `_config.yml`. Translations are files whose paths are the same apart from the language folder, not `ref`. Per-page settings (such as `nav_order`) do not come back

## v0.2.0

This version has breaking changes.

- The language of a page is now decided by the file name. `config.md` is the site's `lang`, and `config.ja.md` is Japanese. Files in the same folder whose names are the same apart from the language are translations of each other
- Removed the per-page settings `nav_order`, `nav_exclude`, `search_exclude`, `toc`, `description`, `image`, `lang`, and `ref`. Setting them with `defaults` has no effect. Use `nav.yml` to decide the order
- Pages that were left out of search or the automatic sidebar until now also appear
- Sites that use a folder for each language (such as `docs/ja/`) should move as follows. Make `docs/ja/x.md` into `docs/x.ja.md`. Delete `lang` from `defaults` in `_config.yml`. Fix links between pages, image paths, and URLs in `nav.<lang>.yml` (`/ja/x.html` becomes `/x.ja.html`). The published URLs change too
- To stay on the previous version, use `remote_theme: akilasatolu/tiny-md2docs@v0.1.5`

## v0.1.5

This version has breaking changes.

- Changed the installation setting to `@v0`. With `@v0`, new versions take effect from the next build
- Removed the classes for page bodies
  - Buttons: `.button`, `.button-*`, `.disabled`
  - Badges: `.badge`, `.badge-*`
  - Result frame: `.preview`
  - Decoration: `.font-size-*`, `.font-weight-*`, `.font-family-mono`, `.line-height-*`, `.letter-spacing-*`, `.text-transform-uppercase`, `.heading-*`, `.align-*`, `.color-*`, `.background-*`, `.display-*`, `.float-*`, `.visually-hidden`, `.justify-content-*`, `.vertical-align-*`, `.margin-*`, `.padding-*`, `.from-768-*`, `.from-1200-*`
- Removed the color CSS variables `--tm2d-color-*`
- Removed the "UI parts" page
- Sites that use these can keep using them without changing page bodies, by defining classes with the same names after `@import "tm2d";` in `docs/assets/css/style.scss`. To stay on the previous version, use `remote_theme: akilasatolu/tiny-md2docs@v0.1.4`

```scss
.margin-top-4 { margin-top: 1rem !important; }
```

## v0.1.4

- The body text for search is now loaded from each page when you enter the search box
- Sites that override `assets/js/search-ui.js` need to match the new version (otherwise the body cannot be searched)
- Adjusted the on-screen text, the `lang` output, and the CI settings

## v0.1.3

- Changed the text in the input box to 16px so that the screen does not zoom when you press the search box on touch screens

## v0.1.2

- The body is shown below the search box so that it is not hidden when the search box is open on narrow screens

## v0.1.1

- The language switch is now a list that opens when you press the globe icon
- Changed the order of the header buttons to GitHub, then language
- The GitHub icon is also shown on narrow screens
- A site name that does not fit on narrow screens is shortened

## v0.1.0

The first version.

- A Jekyll theme for GitHub Pages that works with one `remote_theme` line
- Sidebar (ordered by `nav.yml` or automatically from folders), previous and next links, breadcrumbs, table of contents
- Site search that supports Japanese (fuzzy search, ranking adjustment by Intl.Segmenter)
- Dark mode (`auto`, `light`, `dark`)
- Changing colors, fonts, and widths with CSS variables
- Callout boxes, code copy, 404 page
- Multiple languages (a folder for each language, `nav.<lang>.yml`, language switch, overriding text for each language)
- The default language and on-screen text are English (write text for other languages in `theme_options.strings`)
- The "Powered by tiny-md2docs" footer
- In the automatic order, a folder's `index.md` also appears as a sidebar item
- Titles for callout boxes (`data-title`)
- UI parts (buttons, badges, result frames, utility classes for color, text, layout, spacing, and screen width)
- "Back to top" and heading links
- Print styles, h5 and h6 headings
- No limit on the depth of the sidebar and breadcrumbs (`nav.yml` can be nested up to 48 levels)
- Styles for collapsible blocks (`<details>`) in the body
- Styles for task lists and definition lists
- `no_toc` to leave headings out of the table of contents
- Groups that have a destination are links in the breadcrumbs
- In Japanese search, words typed in succession are matched in succession, and differences in the trailing long vowel of katakana words, and particles when there are no results, are absorbed
