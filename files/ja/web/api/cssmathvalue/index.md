---
title: CSSMathValue
slug: Web/API/CSSMathValue
l10n:
  sourceCommit: 793b293c6c43b480bf060c2f98ca9240712f461e
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSMathValue`** は [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Object_Model) のインターフェイスで、CSS の {{cssxref("calc()")}}、{{cssxref("min()")}}、{{cssxref("max()")}}、{{cssxref("clamp()")}} 関数によって生成される複雑な数値を表すオブジェクトの基底インターフェイスです。

> [!NOTE]
> `CSSMathValue` は直接構築できません。
> インスタンスは、プラットフォームから（例えば {{domxref("StylePropertyMapReadOnly.get()")}} 経由で）以下のサブタイプのいずれかとして返されます。

{{InheritanceDiagram}}

## インスタンスプロパティ

- {{domxref('CSSMathValue.operator')}} {{ReadOnlyInline}}
  - : 現在のサブタイプが表す演算子を返します。

## 静的メソッド

_親インターフェイスである {{DOMxRef("CSSNumericValue")}} から継承したメソッドがあります。_

## インスタンスメソッド

_親インターフェイスである {{DOMxRef("CSSNumericValue")}} から継承したメソッドがあります。_

## CSSMathValue を基底にするインターフェイス

- {{DOMxRef('CSSMathClamp')}}
- {{domxref('CSSMathInvert')}}
- {{domxref('CSSMathMax')}}
- {{domxref('CSSMathMin')}}
- {{domxref('CSSMathNegate')}}
- {{domxref('CSSMathProduct')}}
- {{domxref('CSSMathSum')}}

## 例

### `calc()` の表現

この例は、{{domxref("CSSMathValue.operator", "operator")}} プロパティが、入れ子の値を含め、{{cssxref("calc()")}} 値の `CSSMathValue` サブタイプが表す演算をどのように識別するかを示します。

#### HTML

```html
<div id="demoBox">テキスト</div>
```

```html hidden
<pre id="log"></pre>
```

#### CSS

`width` は `calc()` の減算を使用して設定されます。これは第 2 項が符号反転された `CSSMathSum` として表されます。

```css
#demoBox {
  width: calc(30% - 20px);
}
```

```css hidden
#log {
  height: 80px;
  overflow: scroll;
  padding: 0.5rem;
  border: 1px solid black;
}
```

#### JavaScript

```js hidden
const logElement = document.querySelector("#log");
function log(text) {
  logElement.innerText += `${text}\n`;
}
```

{{domxref("Element.computedStyleMap()", "computedStyleMap()")}} を使用して `width` の値を読み取り、その `operator` と入れ子の値の `operator` を出力します。

```js
const styleMap = document.querySelector("#demoBox").computedStyleMap();
const width = styleMap.get("width");

log(`型: ${width.constructor.name}`);
log(`演算子: ${width.operator}`);
log(`入れ子の値の型: ${width.values[1].constructor.name}`);
log(`入れ子の値の演算子: ${width.values[1].operator}`);
```

#### 結果

`width` は、`operator` が `"sum"` の `CSSMathSum` オブジェクトとして表されます。これは、`calc(30% - 20px)` が `30%` と `20px` の符号反転値の加算として表されるためです。
第 2 の入れ子の値の型は `CSSMathNegate`、`operator` は `"negate"` です（符号反転を表します）。

{{EmbedLiveSample("`calc()` の表現", 300, 170)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
