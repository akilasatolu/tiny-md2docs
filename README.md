# tiny-md2docs (tm2d)

English | [日本語](README.ja.md)

Don't stop at the README. One line of config makes a docs site. A small Jekyll theme for GitHub Pages.

**Demo: [https://akilasatolu.github.io/tiny-md2docs/](https://akilasatolu.github.io/tiny-md2docs/)** (built with this theme)

![A page made with tm2d](docs/assets/images/screenshot.png)

## Why tm2d

Many of us build things on the side, and the docs end at the README. Building a docs site takes effort, and there is no time to keep it up afterward.

Still, what you built deserves to be understood, not just found.

tm2d lets you publish docs with zero stress. It runs on GitHub Pages and its built-in Jekyll, so all you write is one line of config and Markdown.

## Why it takes no effort

- **One line of config.** Just `remote_theme`. No workflow, npm, or extra plugins
- **Only Markdown.** The sidebar is built from your folders
- **Nothing to maintain.** GitHub builds the site when you push. With `@v0`, the theme updates at the next build

## Getting started

1. Write this one line in `docs/_config.yml`.

   ```yaml
   remote_theme: akilasatolu/tiny-md2docs@v0
   ```

   For a site that is not in English, also write the language of the pages as `lang` (for example, `lang: ja`). If you omit it, it is `en`.

2. Put Markdown files in `docs/`. The top page, `docs/index.md`, is required.
3. In the repository, open Settings → Pages and publish the `/docs` folder of a branch.

> [!NOTE]
> With only this setting, the original `.md` files are published along with the HTML pages. If you do not want that, see [Configuration](https://akilasatolu.github.io/tiny-md2docs/guide/config.html). To publish from the repository root or with GitHub Actions, see [Publishing](https://akilasatolu.github.io/tiny-md2docs/getting-started/publish.html).

`@v0` picks up new versions automatically at the next build. To fix the version, write the version name after `@`. Versions are listed in [CHANGELOG.md](CHANGELOG.md).

```yaml
remote_theme: akilasatolu/tiny-md2docs@v0.6.1
```

## Features

- A sidebar built from your folders (ordered with `nav.yml` if you like)
- Search, including Japanese, Chinese, and Korean, with no external service
- Table of contents, previous and next links, dark mode, syntax highlighting, and a copy button for code
- GitHub alerts, multiple languages, layouts for phones, and printing
- Colors and fonts changed with CSS variables, and [extensions](https://akilasatolu.github.io/tiny-md2docs/guide/jekyll.html) such as `head-custom.html`
- CSS and JS are 11 KB or less in total (gzip)

## Who it is for, and conditions

For side-project developers whose docs have stopped at the README, for open-source and library developers who want a proper site without spending time on it, and for teams that want to put internal documentation together quickly.

- On GitHub Free, GitHub Pages works with public repositories. A private repository needs a plan such as GitHub Pro or Team
- The published site is visible to everyone, even when the repository is private. To limit it to your organization, you need GitHub Enterprise Cloud and [private publishing](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site)
- The on-screen text is in English only

Start by moving the text of your README to `docs/index.md`.

## Configuration and colors

For the logo, favicon, sidebar order, and colors, see the documentation.

- [Configuration](https://akilasatolu.github.io/tiny-md2docs/guide/config.html) and [reference](https://akilasatolu.github.io/tiny-md2docs/reference/site-config.html)
- [Sidebar](https://akilasatolu.github.io/tiny-md2docs/guide/sidebar.html)
- [Colors and dark mode](https://akilasatolu.github.io/tiny-md2docs/guide/colors.html)
- [Markdown examples](https://akilasatolu.github.io/tiny-md2docs/guide/elements.html)

## Development

```bash
bundle install
script/preview.sh serve   # check at http://localhost:4000
npm test                  # search tests
script/size.sh            # measure the size
```

Release steps and the size of each file are in [README.ja.md](README.ja.md) (in Japanese).

## License

MIT
