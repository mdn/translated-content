---
title: CSSImageValue
slug: Web/API/CSSImageValue
l10n:
  sourceCommit: dd7010ad7ca5647b43f68b66578835b974bf4e70
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSImageValue`** は [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API) のインターフェイスで、{{cssxref("background-image")}}、{{cssxref("list-style-image")}}、{{cssxref("border-image-source")}} などの画像を受け取る CSS プロパティの値を表します。

{{InheritanceDiagram}}

## インスタンスプロパティ

なし。

## インスタンスメソッド

_{{domxref('CSSStyleValue')}} からメソッドを継承しています。_

## 解説

`CSSImageValue` は、{{cssxref("image")}} データ型が受け付けるあらゆる種類の値を保持できます。{{cssxref("url_function", "url()")}} を使用する URL ベースの画像、{{cssxref("gradient/linear-gradient", "linear-gradient()")}} などの{{cssxref("gradient", "グラデーション")}}、{{cssxref("image/image", "image()")}}、{{cssxref("image/image-set", "image-set()")}}、{{cssxref("cross-fade", "cross-fade()")}}、{{cssxref("element()")}} などです。

画像値に URL が含まれる場合、例えば `url()` や `image()` の場合、相対 URL とフラグメント URL は CSS と同じ方法で解決されます。
相対 URL はスタイルシートの URL、インラインスタイルの場合は文書の URL を基準として解決されます。

この解決は構文解析時ではなく、値の計算時に行われます。そのため、`CSSImageValue` の値は指定値と計算値のどちらを扱っているかによって異なります。

- **指定値**は未解決の相対 URL を保持します。
  未解決の値を別の文書にある要素へコピーすると、コピー先の文書の基準 URL に対して解決されるため、別のリソースを指す場合があります。
- **計算値**はすでに絶対 URL に解決されているため、後から別の文書に適用しても一貫して動作します。
- フラグメントのみの URL 値は、常に現在の文書に対して解決されます。

`CSSImageValue` オブジェクトは意図的に不透明であり、表現する画像に関する情報を公開しません。

## 例

### 基本的な使い方

この例では、相対 URL を指定して、`url()` を使用して {{htmlelement("button")}} の `background-image` を設定します。
指定値と計算値の文字列化された値を取得します。

#### HTML

ボタン要素を定義します。

```html
<button>Magic Wand</button>
```

#### CSS

バイナリーファイルを要求する背景画像などを含む CSS を追加します。

```css
button {
  display: inline-block;
  min-height: 100px;
  min-width: 100px;
  background: no-repeat 5% center url("magic-wand.png") aqua;
}
```

#### JavaScript

ボタン要素を取得します。

```js
const button = document.querySelector("button");
```

計算値を取得するため、まず要素のスタイルマップを取得します。
スタイルマップから `background-image` を取得して文字列化します。
コンストラクター名を出力して、返されたオブジェクトが `CSSImageValue` であることも示します。

```js
// computedStyleMap() ですべての計算済みスタイルを取得
const allComputedStyles = button.computedStyleMap();
const computedImageCSS = allComputedStyles.get("background-image");
console.log(computedImageCSS.toString());
console.log(computedImageCSS.constructor.name); // CSSImageValue
```

次に `background-image` の指定値を取得します。
指定値を取得するには、まず MDN Playground の CSS を書き込む `css-output` 要素に関連付けられている CSS ルールの集合を取得します。
セレクター名だけで `button` に一致するルールを検索し、関連付けられたルールからスタイルマップの画像値を取得します。

```js
const sheet = document.getElementById("css-output").sheet;
const rule = [...sheet.cssRules].find((r) => r.selectorText === "button");
const specifiedImageCSS = rule.styleMap.get("background-image");
console.log(specifiedImageCSS.toString());
console.log(specifiedImageCSS.constructor.name); // CSSImageValue
```

#### 結果

結果を以下に示します。
最初に表示される計算値は完全に解決された URLで、指定値は相対 URL です。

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
