# README에서 끝내지 마세요. 설정 한 줄로 만드는 문서 사이트

tm2d(tiny-md2docs)는 GitHub Pages에서 쓰는 작은 Jekyll 테마입니다. `docs/`에 Markdown을 두고 설정 한 줄을 쓰면, 사이드바와 검색이 있는 문서 사이트가 됩니다. 이 사이트도 이 테마로 만들었습니다.

## 왜 tm2d인가
{: .no_toc }

개인 개발로 여러 가지를 만들어도, 문서는 README에 쓰고 끝. 그런 분이 많을 것입니다. 문서 사이트를 처음부터 만들기는 번거롭고, 만든 뒤에 계속 손볼 시간도 없습니다.

그래도 애써 만든 것은 사용법까지 전해졌으면 합니다.

tm2d는 그런 분이 스트레스 없이 문서를 공개할 수 있도록 만들었습니다. GitHub Pages와 Jekyll의 구조를 그대로 쓰므로, 쓰는 것은 설정 한 줄과 Markdown뿐입니다.

## 손이 가지 않는 이유
{: .no_toc }

- **설정은 한 줄.** `remote_theme`만 쓰면 됩니다. 워크플로, npm, 플러그인 추가는 필요 없습니다
- **쓰는 것은 Markdown뿐.** 폴더 구성으로 사이드바가 자동으로 만들어집니다
- **관리가 필요 없습니다.** push하면 GitHub가 빌드합니다. 테마도 `@v0`이면 다음 빌드에서 새 버전이 됩니다

## 세 단계로 공개하기
{: .no_toc }

1. `docs/_config.yml`을 만들고 다음 한 줄을 씁니다. 한국어 사이트에서는 `lang: ko`도 씁니다.

   ```yaml
   remote_theme: akilasatolu/tiny-md2docs@v0
   ```

2. `docs/`에 Markdown 파일을 둡니다. 최상위 페이지는 `docs/index.md`입니다.

   ```text
   docs/
     _config.yml
     index.md
     guide/
       usage.md
   ```

3. 리포지토리의 Settings → Pages에서 브랜치의 `/docs` 폴더를 공개 원본으로 선택합니다.

자세한 내용은 [설치](getting-started/install.md)를 보세요.

![tm2d로 만든 페이지. 검색이 있는 헤더, 사이드바, 본문, 목차](../assets/images/screenshot.png){: width="1200" height="630" }

## 할 수 있는 것
{: .no_toc }

- 사이드바. 폴더 구성으로 자동 생성합니다(`nav.yml`로 순서를 바꿀 수도 있습니다)
- 검색. 일본어·중국어·한국어도 지원하며 외부 서비스를 쓰지 않습니다
- 페이지 안의 목차와 이전·다음 페이지 링크
- 다크 모드
- 코드 색상 강조와 복사 버튼
- GitHub와 같은 방식의 알림 상자(`> [!NOTE]`)
- 다국어 페이지와 언어 전환
- 스마트폰 화면과 인쇄
- CSS 변수로 색과 글꼴 변경

페이지가 어떻게 보이는지는 [표시 예시](guide/elements.md)에 있습니다. AI에게 페이지를 만들게 할 때는 [AI에게 전달할 정보](getting-started/ai.md)를 전달합니다.

## 이런 분에게 적합합니다
{: .no_toc }

- 만든 것의 문서를 README만으로 끝내 온 개인 개발자. 시간을 들이지 않고 제대로 된 사이트로 만들고 싶은 오픈 소스·라이브러리 개발자
- 사내 문서를 빠르게 정리하고 싶은 팀. 사내에만 보여 주려면 아래 조건을 확인하세요

## 사용 전에 알아 둘 것
{: .no_toc }

- GitHub Free에서 GitHub Pages는 공개 리포지토리에서 쓸 수 있습니다. 비공개 리포지토리에는 GitHub Pro나 Team 등의 요금제가 필요합니다
- 비공개 리포지토리에서 공개해도 사이트는 누구나 볼 수 있습니다. 사내에만 보여 주려면 GitHub Enterprise Cloud의 [비공개 게시](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site)가 필요합니다
- 테마의 화면 문구(버튼, 검색창 등)는 영어뿐입니다
- GitHub Pages의 표준 빌드로 동작하므로 직접 만든 플러그인은 쓸 수 없습니다

먼저 README의 글을 `docs/index.md`로 옮기는 것부터 시작해 보세요.
