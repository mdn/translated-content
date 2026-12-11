---
title: CSSImageValue
slug: Web/API/CSSImageValue
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSImageValue`** は [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API) のインターフェイスで、 {{cssxref('background-image')}}, {{cssxref('list-style-image')}}, {{cssxref('border-image-source')}} のような画像を取るプロパティの値を表します。

{{InheritanceDiagram}}

## プロパティ

なし。

## メソッド

_{{domxref('CSSStyleValue')}} からメソッドを継承しています。_

## 解説

`CSSImageValue` は、{{cssxref("image")}} データ型が受け付けるあらゆる種類の値を保持できます。{{cssxref("url_function", "url()")}} で指定する URL を使った画像のほか、{{cssxref("gradient/linear-gradient", "linear-gradient()")}} などの{{cssxref("gradient", "グラデーション")}}、{{cssxref("image/image", "image()")}}、{{cssxref("image/image-set", "image-set()")}}、{{cssxref("cross-fade", "cross-fade()")}}、{{cssxref("element()")}} も含みます。

> [!NOTE]
> 訳注: 仕様ではこのように定められていますが、この記事の執筆時点では、どのブラウザーも `url()` を使った画像のみを `CSSImageValue` として返し、グラデーションなどは単なる {{domxref("CSSStyleValue")}} として返します（[web-platform-tests の結果](https://wpt.fyi/results/css/css-typed-om/stylevalue-normalization/normalize-image.html)）。

## 例

次のような要素を作成します。

```html
<button>Magic Wand</button>
```

バイナリーファイルを要求する背景画像など、いくつかの CSS を追加しています。

```css
button {
  display: inline-block;
  min-height: 100px;
  min-width: 100px;
  background: no-repeat 5% center url(magicwand.png) aqua;
}
```

その要素のスタイルマップを取得します。そして、スタイルマップから background-image を取得し、文字列化します。

```js
// 要素を取得
const button = document.querySelector("button");

// computedStyleMap()ですべての計算済みスタイルを取得
const allComputedStyles = button.computedStyleMap();

// CSSImageValue を返す例
console.log(allComputedStyles.get("background-image"));
console.log(allComputedStyles.get("background-image").toString());
```

{{EmbedLiveSample("Examples", 120, 300)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref('CSSKeywordValue')}}
- {{domxref('CSSNumericValue')}}
- {{domxref('CSSPositionValue')}}
- {{domxref('CSSTransformValue')}}
- {{domxref('CSSUnparsedValue')}}
