# Markdown and one line of config make a docs site

tm2d (tiny-md2docs) is a small Jekyll theme for GitHub Pages. Put Markdown files in `docs/`, write one line of config, and you get a documentation site with a sidebar and search. This site is built with the theme.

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

For details, see [Install](getting-started/install.md). No workflow, npm, or extra plugins are needed.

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

- Individuals, open-source, and library developers who want to publish docs from a public repository without spending time on it
- Teams that want to put internal documentation together quickly. To show the site only to your organization, see the conditions below

## Before you start
{: .no_toc }

- On GitHub Free, GitHub Pages works with public repositories. A private repository needs a plan such as GitHub Pro or Team
- The published site is visible to everyone, even when the repository is private. To limit it to your organization, you need GitHub Enterprise Cloud and [private publishing](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site)
- The on-screen text of the theme (buttons, search box, and so on) is in English only
- The "Powered by tiny-md2docs" footer cannot be removed
- It runs on the standard GitHub Pages build, so custom plugins cannot be used
