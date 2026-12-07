---
title: "`<url>` データ型"
short-title: <url>
slug: Web/CSS/Reference/Values/url_value
l10n:
  sourceCommit: 400b4d3d81d0ab35f3cc035234b754ead18faad9
---

**`<url>`** は [CSS](/ja/docs/Web/CSS) の[データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)で、リソースを指します。

## 関連プロパティ

このデータ型は、次の CSS プロパティの値定義で使用できます。

- {{cssxref("backdrop-filter")}}
- {{cssxref("background")}}
- {{cssxref("background-image")}}
- {{cssxref("bookmark-label")}}
- {{cssxref("border-image")}}
- {{cssxref("border-image-source")}}
- {{cssxref("clip-path")}}
- {{cssxref("content")}}
- {{cssxref("cue")}}
- {{cssxref("cue-after")}}
- {{cssxref("cue-before")}}
- {{cssxref("cursor")}}
- {{cssxref("fill")}}
- {{cssxref("fill-image")}}
- {{cssxref("filter")}}
- {{cssxref("list-style")}}
- {{cssxref("list-style-image")}}
- {{cssxref("marker")}}
- {{cssxref("marker-end")}}
- {{cssxref("marker-mid")}}
- {{cssxref("marker-start")}}
- {{cssxref("mask")}}
- {{cssxref("mask-border")}}
- {{cssxref("mask-border-source")}}
- {{cssxref("mask-image")}}
- {{cssxref("offset")}}
- {{cssxref("offset-path")}}
- {{cssxref("shape-inside")}}
- {{cssxref("shape-outside")}}
- {{cssxref("stroke")}}
- {{cssxref("stroke-image")}}

## 構文

```plain
<url> = url()
```

### 値

値は絶対 URL、相対 URL、データ {{glossary("URI")}} のいずれかです。

- [`<url()>`](/ja/docs/Web/CSS/Reference/Values/url_function)
  - : `url()` 関数は URL を受け取り、引用符で囲んだ文字列または引用符なしの URL トークンとして記述できます。

> [!NOTE]
> [CSS 値と単位モジュール](/ja/docs/Web/CSS/Guides/Values_and_units)では、`<url>` 値として `src()` 関数も導入されています。現在、この機能に対応しているブラウザーはありません。

## 解説

`<url>` データ型は [`url()`](/ja/docs/Web/CSS/Reference/Values/url_function) 関数で記述され、`URL` を表します。これは内部または外部リソースへのポインター、またはリソースのデータ URI 表現です。リソースには画像、動画、CSS ファイル、フォントファイル、SVG 機能などがあります。URL は絶対 URL または相対 URL です。

```css
/* 相対 URL */
url("styles.css")
url("assets/icon.svg")
url("../assets/image.png")

/* 絶対 URL */
url("http://example.com/fonts/myFont.woff2")
url("https://example.com/images/background.jpg")

/* データ URI */
url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M10 10h60' stroke='%2300F' stroke-width='5'/%3E%3Cpath d='M10 20h60' stroke='%230F0' stroke-width='5'/%3E%3C/svg%3E")
url("data:image/png;base64,iVBORw0KGgoAAA...")
```

### 外部リソースと CORS

`<url>` 値を介して外部リソースを読み込めるかどうかは実装で定義され、多くの場合セキュリティ上の理由で制限されています。

外部リソースを参照する `<url>` を適用する CSS プロパティによっては、そのリソースに[オリジン間リソース共有 (CORS)](/ja/docs/Web/HTTP/Guides/CORS) の制限が適用されることがあります。

{{cssxref("mask-image")}} や {{cssxref("filter")}} など一部の CSS プロパティは、外部のオリジンをまたぐリソースを CORS モードで取得するときに CORS 検証の成功が必要になる場合があります。{{cssxref("clip-path")}} など他のいくつかのプロパティも、{{SVGElement("svg")}} 画像要素を参照する場合は同様です。CORS 検証に失敗すると、リソースがブロックされ、描画に使用されないことがあります。

なお、CORS 検証を行うかどうかは、`<url>` 値型自体ではなく個々の CSS プロパティによって決まります。

HTML ファイルを `file://` で直接開くと、CORS ルールがローカルにも適用されるため、リソースを読み込めない場合があります。現在のブラウザーは `file://` を固有のオリジンとして扱うため、ファイル間のリソースがブロックされることがあります。この場合は、CORS エラーを避けるために[HTTP サーバー](/ja/docs/Learn_web_development/Howto/Tools_and_setup/set_up_a_local_testing_server)を起動できます。`file://` URL のセキュリティ上の挙動は、ブラウザーやオペレーティングシステムのファイル権限によっても異なります。

## 例

### データ URI

この例では、データ URI を指定して SVG を背景画像として含める方法を示します。

#### HTML

HTML には 1 つの {{htmlelement("p")}} 要素があります。

```html
<p>背景画像があります</p>
```

#### CSS

基本的なスタイルを指定し、{{cssxref("background-image")}} プロパティを `url()` 関数によって `data:` URI の値を指定します。これにより SVG が背景画像として定義されます。

```css
p {
  font: 2rem sans-serif;
  border: 1px dashed;

  background-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg'%3E%3Cpath%20d%3D'M5%2C100L100%2C100%20L100%2C5L5%2C5z'%20fill%3D'pink'%2F%3E%3C%2Fsvg%3E");
}
```

このデータ URI は、`<svg xmlns="http://www.w3.org/2000/svg"><path d="M5,100L100,100 L100,5L5,5z" fill="pink"/></svg>` というマークアップをエスケープしたものです。背景画像やボーダー画像に SVG を含める場合、`xmlns` 属性は必須です。

#### 結果

{{EmbedLiveSample("データ URI", "100%", "100")}}

## 仕様書

{{Specifications}}

## 関連情報

- {{cssxref("url_function", "url()")}}
