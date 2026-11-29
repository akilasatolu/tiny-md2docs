# Install

## 1. Add the config file

In the repository you want to publish, create `docs/_config.yml` and write this one line.

```yaml
remote_theme: akilasatolu/tiny-md2docs@v0
```

`@v0` picks up new versions automatically at the next build. To fix the version, write the version name after `@`.

If the site is not in English, also write the language of the pages as `lang` (for example, `lang: ja` for Japanese). If you omit it, it is `en`. For details, see [Configuration](../guide/config.md).

> **Note** With only this setting, the original `.md` files are published along with the HTML pages. If you do not want that, see "Do not publish the original .md files" in [Configuration](../guide/config.md).
{: .note }

## 2. Write pages

Put Markdown files under `docs/`. The top page is `docs/index.md`. For how to write them, see [Writing pages](../guide/writing.md).

> **Top page** The top page of the site is `docs/index.md`. Without it, a `docs/README.md` without front matter (upper or lower case) becomes the top page. If neither exists, the top of the site is a 404 error (with the default settings).
{: .warning }

To show `{% raw %}{{ }}{% endraw %}` or `{% raw %}{% %}{% endraw %}` in a page, see "Curly braces" in [Writing pages](../guide/writing.md).

## 3. Turn on GitHub Pages

1. Open Settings → Pages in the repository.
2. Under "Build and deployment", set "Source" to "Deploy from a branch".
3. For "Branch", choose the branch to publish and the `/docs` folder, then press "Save".

> **Who can see the site** The published site is visible to everyone, even when the repository is private. On GitHub Free, GitHub Pages works with public repositories, and a private repository needs a plan such as GitHub Pro or Team. To limit the site to your organization, you need GitHub Enterprise Cloud and [private publishing](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site).
{: .warning }

After a few minutes, the site is published. To publish from the repository root or with GitHub Actions, see [Publishing](publish.md).

To have an AI write the pages, copy [Information for AI](ai.md).
