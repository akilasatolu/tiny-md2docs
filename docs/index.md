# Don't stop at the README. One line of config makes a docs site

tm2d (tiny-md2docs) is a small Jekyll theme for GitHub Pages. Put Markdown files in `docs/`, write one line of config, and you get a documentation site with a sidebar and search. This site is built with the theme.

## Why tm2d
{: .no_toc }

Many of us build things on the side, and the docs end at the README. Building a docs site takes effort, and there is no time to keep it up afterward.

Still, what you built deserves to be understood, not just found.

tm2d lets you publish docs with zero stress. It runs on GitHub Pages and its built-in Jekyll, so all you write is one line of config and Markdown.

## Why it takes no effort
{: .no_toc }

- **One line of config.** Just `remote_theme`. No workflow, npm, or extra plugins
- **Only Markdown.** The sidebar is built from your folders
- **Nothing to maintain.** GitHub builds the site when you push. With `@v0`, the theme updates at the next build

## Publish in three steps
{: .no_toc }

1. Create `docs/_config.yml` and write this one line. For a site that is not in English, also write `lang` (for example, `lang: ja`).

   ```yaml
   remote_theme: akilasatolu/tiny-md2docs@v0
   ```

2. Put Markdown files in `docs/`. The top page is `docs/index.md`.

   ```text
   docs/
     _config.yml
     index.md
     guide/
       usage.md
   ```

3. In the repository, open Settings → Pages and publish the `/docs` folder of a branch.

For details, see [Install](getting-started/install.md).

![A page made with tm2d: header with search, sidebar, body, and table of contents](assets/images/screenshot.png){: width="1200" height="630" }

## What you get
{: .no_toc }

- A sidebar, built from your folders (or ordered with `nav.yml`)
- Search, including Japanese, Chinese, and Korean, with no external service
- A table of contents, and links to the previous and next pages
- Dark mode
- Syntax highlighting and a copy button for code
- Callouts written as GitHub alerts (`> [!NOTE]`)
- Pages in several languages, with a language switch
- Layouts for phones and printing
- Colors and fonts changed with CSS variables

See how pages look in [Markdown examples](guide/elements.md). To have an AI write the pages, give it [Information for AI](getting-started/ai.md).

## Who it is for
{: .no_toc }

- Side-project developers whose docs have stopped at the README, and open-source and library developers who want a proper site without spending time on it
- Teams that want to put internal documentation together quickly. To show the site only to your organization, see the conditions below

## Before you start
{: .no_toc }

- On GitHub Free, GitHub Pages works with public repositories. A private repository needs a plan such as GitHub Pro or Team
- The published site is visible to everyone, even when the repository is private. To limit it to your organization, you need GitHub Enterprise Cloud and [private publishing](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site)
- The on-screen text of the theme (buttons, search box, and so on) is in English only
- It runs on the standard GitHub Pages build, so custom plugins cannot be used

Start by moving the text of your README to `docs/index.md`.
