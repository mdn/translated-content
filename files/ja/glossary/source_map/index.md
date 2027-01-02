---
title: Source map (ソースマップ)
slug: Glossary/Source_map
l10n:
  sourceCommit: 7d4f930455a349e3c73836500add3d4840c76f5d
---

**ソースマップ** は、ブラウザーが受信した縮小化または変換後のコードと、元の未変更のコードとの対応関係を記録する {{Glossary("JSON")}} ファイル形式です。これにより、デバッグ時に元のコードを再構築して使用できるようになります。

ブラウザーで実行されるコードは、開発者が作成した元のソースコードから何らかの形で変換されることがよくあります。これにはいくつかの理由があります。

- ソースファイルを結合および縮小することで、サーバーからのコード配信をより効率的にするため。
- 最新の機能を古いバージョンの同等の機能に変換することで、古いブラウザーに対応するため。
- {{Glossary("TypeScript")}} や [Sass](https://sass-lang.com/) など、ブラウザーが対応していない言語を使用するため。

このような状況では、ブラウザーがダウンロードした変換後のソースよりも、元のソースをデバッグする方が直感的です。
ブラウザーは、リソースの {{HTTPHeader("SourceMap")}} HTTP ヘッダー、または生成されたコード内の `sourceMappingURL` アノテーションを通じてソースマップを検出します。

## 例

たとえば、Sass の次の SCSS 構文を考えてみましょう。

```scss
ul {
  list-style: none;
  li {
    display: inline;
  }
}
```

ビルドプロセス中に、SCSS は CSS に変換されます。
ソースマップファイル `index.css.map` が生成され、末尾のコメントで CSS からリンクされます。

```css
ul {
  list-style: none;
}
ul li {
  display: inline;
}

/*# sourceMappingURL=index.css.map */
```

このマップファイルには、元の SCSS と生成された CSS の対応関係だけでなく、エンコードされた元の SCSS ソースコードも含まれています。ブラウザーの CSS パーサーでは無視されますが、ブラウザーの DevTools では使用されます。

```json
{
  "version": 3,
  "sourceRoot": "",
  "sources": ["index.scss"],
  "names": [],
  "mappings": "AAAA;EACC;;AACA;EACC",
  "file": "index.css"
}
```

ソースマップを使用すると、ブラウザーの DevTools で元の SCSS ファイル内の特定の行にリンクし、ソースコードを表示できます。

![DOM インスペクターで li 要素を選択した Firefox DevTools。スタイルパネルには、入れ子構造を展開した変換後の CSS と、index.scss ファイルの 3 行目へのリンクが表示されている。](inspector.png)

![スタイルエディターで index.scss ファイルを開いた Firefox DevTools。エディターでは、入れ子構造を含む SCSS 形式のソースコードの 3 行目にフォーカスが当たっている。](style-editor.png)

## 関連情報

- [ソースマップ形式の仕様](https://tc39.es/ecma426/2024/)
- HTTP {{HTTPHeader("SourceMap")}} レスポンスヘッダー
- [Firefox 開発ツール: ソースマップの使用](https://firefox-source-docs.mozilla.org/devtools-user/debugger/how_to/use_a_source_map/index.html)
