# 설치

## 1. 설정 파일 두기

공개할 리포지토리에 `docs/_config.yml`을 만들고 다음 한 줄을 씁니다.

```yaml
remote_theme: akilasatolu/tiny-md2docs@v0
```

`@v0`은 새 버전이 다음 빌드부터 자동으로 반영됩니다. 버전을 고정할 때는 `@` 뒤에 버전 이름을 씁니다.

영어가 아닌 언어의 사이트에서는 페이지의 언어도 `lang`으로 씁니다(한국어라면 `lang: ko`). 생략하면 `en`입니다. 자세한 내용은 [설정](../guide/config.md)을 보세요.

> **메모** 이 설정만으로는 HTML 페이지와 함께 원본 `.md` 파일도 공개됩니다. 공개하고 싶지 않을 때는 [설정](../guide/config.md)의 '원본 .md 파일을 공개하지 않기'를 보세요.
{: .note }

## 2. 페이지 쓰기

`docs/` 아래에 Markdown 파일을 둡니다. 최상위 페이지는 `docs/index.md`입니다. 쓰는 방법은 [페이지 작성법](../guide/writing.md)을 보세요.

> **최상위 페이지** 사이트의 최상위 페이지는 `docs/index.md`입니다. 없으면 front matter가 없는 `docs/README.md`(대소문자 구분 없음)가 최상위 페이지가 됩니다. 둘 다 없으면 사이트의 최상위는 404가 됩니다(기본 설정의 경우).
{: .warning }

페이지에서 `{% raw %}{{ }}{% endraw %}`나 `{% raw %}{% %}{% endraw %}`를 보여 주려면 [페이지 작성법](../guide/writing.md)의 '중괄호 쓰는 법'을 보세요.

## 3. GitHub Pages 켜기

1. 리포지토리의 Settings → Pages를 엽니다.
2. 'Build and deployment'의 'Source'(공개 원본)에서 'Deploy from a branch'를 선택합니다.
3. 'Branch'에서 공개할 브랜치와 `/docs` 폴더를 선택하고 'Save'를 누릅니다.

> **사이트를 볼 수 있는 사람** 비공개 리포지토리에서 공개해도 사이트는 누구나 볼 수 있습니다. GitHub Free에서 GitHub Pages는 공개 리포지토리에서 쓸 수 있고, 비공개 리포지토리에는 GitHub Pro나 Team 등의 요금제가 필요합니다. 사내에만 보여 주려면 GitHub Enterprise Cloud의 [비공개 게시](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site)가 필요합니다.
{: .warning }

몇 분 지나면 사이트가 공개됩니다. 리포지토리의 루트나 GitHub Actions로 공개하는 방법은 [공개 방법](publish.md)을 보세요.

AI에게 페이지를 만들게 할 때는 [AI에게 전달할 정보](ai.md)를 복사해 쓸 수 있습니다.
