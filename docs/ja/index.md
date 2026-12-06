# README で終わらせない。設定1行で、ドキュメントサイト

tm2d(tiny-md2docs)は、GitHub Pages で使う小さな Jekyll テーマです。`docs/` に Markdown を置いて設定を1行書くと、サイドバーと検索のあるドキュメントサイトになります。このサイトも、このテーマで作っています。

## なぜ tm2d か
{: .no_toc }

個人開発でいろいろ作っても、ドキュメントは README に書いて終わり。そんな人は多いと思います。ドキュメントサイトを一から作るのは大変で、作ったあとに手を入れ続ける時間もありません。

それでも、せっかく作ったものは、使い方まで届いてほしい。

tm2d は、そんな人がストレスなくドキュメントを公開できるように作りました。GitHub Pages と Jekyll の仕組みにそのまま乗るので、書くのは設定1行と Markdown だけです。

## 手間がかからない理由
{: .no_toc }

- **設定は1行。** `remote_theme` を書くだけ。ワークフロー、npm、プラグインの追加は要りません
- **書くのは Markdown だけ。** フォルダの構成から、サイドバーが自動でできます
- **手入れが要らない。** push すると GitHub がビルドします。テーマも `@v0` なら次のビルドで新しい版になります

## 3つの手順で公開
{: .no_toc }

1. `docs/_config.yml` を作り、次の1行を書きます。日本語のサイトでは `lang: ja` も書きます。

   ```yaml
   remote_theme: akilasatolu/tiny-md2docs@v0
   ```

2. `docs/` に Markdown のファイルを置きます。トップページは `docs/index.md` です。

   ```text
   docs/
     _config.yml
     index.md
     guide/
       usage.md
   ```

3. リポジトリの Settings → Pages で、ブランチと `/docs` フォルダを選んで公開します。

詳しくは[インストール](getting-started/install.md)を見てください。

![tm2d で作ったページ。検索のあるヘッダー、サイドバー、本文、目次](../assets/images/screenshot.png){: width="1200" height="630" }

## できること
{: .no_toc }

- サイドバー。フォルダから自動で作ります(`nav.yml` で並べ替えもできます)
- 検索。日本語・中国語・韓国語にも対応し、外部のサービスは使いません
- ページ内の目次と、前後のページへのリンク
- ダークモード
- コードの色分けとコピーのボタン
- GitHub と同じ書き方の注意書き(`> [!NOTE]`)
- 多言語のページと、言語の切り替え
- スマートフォンの表示と印刷
- 色と文字は CSS 変数で変更

ページの見え方は[表示の一覧](guide/elements.md)にあります。AI にページを作らせるときは、[AI に渡す情報](getting-started/ai.md)を渡します。

## 向いている人
{: .no_toc }

- 作ったもののドキュメントを、README だけで済ませてきた個人開発の人。時間をかけずに、ちゃんとしたサイトにしたい OSS・ライブラリの開発者
- 社内のドキュメントを手早くまとめたいチーム。社内だけに見せるときは、下の条件を確かめてください

## 使う前に知っておくこと
{: .no_toc }

- GitHub Free の GitHub Pages は、公開リポジトリで使えます。非公開リポジトリでは、GitHub Pro や Team などのプランが要ります
- 非公開リポジトリから公開しても、サイトは誰でも見られます。社内だけに見せるには、GitHub Enterprise Cloud の[非公開の公開](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site)が要ります
- テーマの画面の文言(ボタンや検索窓など)は、英語だけです
- GitHub Pages の標準のビルドで動くため、独自のプラグインは使えません

まずは、README の文章を `docs/index.md` に移すところから始めてみてください。
