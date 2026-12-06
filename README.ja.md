# tiny-md2docs(tm2d)

[English](README.md) | 日本語

README で終わらせない。設定1行で、ドキュメントサイト。GitHub Pages で使う、小さな Jekyll のテーマです。

**見本: [https://akilasatolu.github.io/tiny-md2docs/ja/](https://akilasatolu.github.io/tiny-md2docs/ja/)**(このテーマで作っています)

![tm2d で作ったページ](docs/assets/images/screenshot.png)

## なぜ tm2d か

個人開発でいろいろ作っても、ドキュメントは README に書いて終わり。そんな人は多いと思います。ドキュメントサイトを一から作るのは大変で、作ったあとに手を入れ続ける時間もありません。

それでも、せっかく作ったものは、使い方まで届いてほしい。

tm2d は、そんな人がストレスなくドキュメントを公開できるように作りました。GitHub Pages と Jekyll の仕組みにそのまま乗るので、書くのは設定1行と Markdown だけです。

## 手間がかからない理由

- **設定は1行。** `remote_theme` を書くだけ。ワークフロー、npm、プラグインの追加は要りません
- **書くのは Markdown だけ。** フォルダの構成から、サイドバーが自動でできます
- **手入れが要らない。** push すると GitHub がビルドします。テーマも `@v0` なら次のビルドで新しい版になります

## 導入

1. `docs/_config.yml` に次の1行を書きます。

   ```yaml
   remote_theme: akilasatolu/tiny-md2docs@v0
   ```

   英語以外の言語のサイトでは、ページの言語も `lang` で書きます(日本語なら `lang: ja`)。省略すると `en` です。

2. `docs/` に Markdown のファイルを置きます。トップページの `docs/index.md` は必ず作ります。
3. リポジトリの Settings → Pages で、ブランチの `/docs` フォルダを公開元にします。

> [!NOTE]
> この設定だけだと、HTML のページと一緒に、元の `.md` ファイルも公開されます。公開したくないときは、[設定](https://akilasatolu.github.io/tiny-md2docs/ja/guide/config.html)を見てください。リポジトリのルートや GitHub Actions で公開する方法は、[公開の方法](https://akilasatolu.github.io/tiny-md2docs/ja/getting-started/publish.html)にあります。

`@v0` は、新しい版が次のビルドから自動で反映されます。版を固定するときは、`@` のあとに版の名前を書きます。版の一覧は [CHANGELOG.md](CHANGELOG.md)(英語)にあります。

```yaml
remote_theme: akilasatolu/tiny-md2docs@v0.6.1
```

## できること

- サイドバー(フォルダから自動。`nav.yml` で並べ替え)
- 検索(日本語・中国語・韓国語に対応。外部のサービスは使いません)
- 目次、前後のリンク、ダークモード、コードの色分けとコピー
- GitHub の注意書き、多言語、スマートフォンの表示、印刷
- CSS 変数での色と文字の変更、`head-custom.html` などでの[拡張](https://akilasatolu.github.io/tiny-md2docs/ja/guide/jekyll.html)
- CSS と JS は、合わせて gzip で 11 KB 以下です

## 向いている人と条件

作ったもののドキュメントを README だけで済ませてきた個人開発の人、時間をかけずにちゃんとしたサイトにしたい OSS・ライブラリの開発者、社内のドキュメントを手早くまとめたいチームに向いています。

- GitHub Free の GitHub Pages は、公開リポジトリで使えます。非公開リポジトリでは、GitHub Pro や Team などのプランが要ります
- 非公開リポジトリから公開しても、サイトは誰でも見られます。社内だけに見せるには、GitHub Enterprise Cloud の[非公開の公開](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site)が要ります
- 画面の文言は英語だけです

まずは、README の文章を `docs/index.md` に移すところから始めてみてください。

## 設定と色

ロゴ、ファビコン、サイドバーの並び、色の変え方は、ドキュメントを見てください。

- [設定](https://akilasatolu.github.io/tiny-md2docs/ja/guide/config.html)と[リファレンス](https://akilasatolu.github.io/tiny-md2docs/ja/reference/site-config.html)
- [サイドバー](https://akilasatolu.github.io/tiny-md2docs/ja/guide/sidebar.html)
- [色とダークモード](https://akilasatolu.github.io/tiny-md2docs/ja/guide/colors.html)
- [表示の一覧](https://akilasatolu.github.io/tiny-md2docs/ja/guide/elements.html)

## サイズ

`script/size.sh` で、本番と同じ設定でビルドした CSS と JS を gzip で測ります。

| ファイル | gzip |
| --- | --- |
| style.css | 4421 バイト |
| tm2d.js | 1627 バイト |
| search-core.js | 1561 バイト |
| search-ui.js | 2324 バイト |
| 合計 | 9933 バイト |

## 開発

```bash
bundle install
script/preview.sh serve   # http://localhost:4000 で確認する
npm test                  # 検索のテスト
script/size.sh            # サイズを測る
```

`assets/js` のファイルは、容量を減らすため、コメントの行と行頭の字下げを置きません。

版を出すときは、`CHANGELOG.md`(英語で書く)と版の表記(`README.md` と `README.ja.md`)を直して commit し、版のタグを付けて、`v0` ブランチも同じ commit に進めます。

```bash
git tag -a v0.6.1 -m v0.6.1
git push --atomic origin main v0.6.1 main:v0
```

## ライセンス

MIT
