---
title: "CSSMathValue: operator プロパティ"
short-title: operator
slug: Web/API/CSSMathValue/operator
l10n:
  sourceCommit: 793b293c6c43b480bf060c2f98ca9240712f461e
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`operator`** は {{domxref("CSSMathValue")}} インターフェイスの読み取り専用プロパティで、現在のサブタイプが表す演算子を返します。
例えば、現在の `CSSMathValue` サブタイプが `CSSMathSum` の場合、このプロパティは文字列 `"sum"` を返します。

## 値

{{jsxref("String")}} です。

| インターフェイス              | 値          |
| ----------------------------- | ----------- |
| {{domxref('CSSMathSum')}}     | `"sum"`     |
| {{domxref('CSSMathProduct')}} | `"product"` |
| {{domxref('CSSMathMin')}}     | `"min"`     |
| {{domxref('CSSMathMax')}}     | `"max"`     |
| {{domxref('CSSMathClamp')}}   | `"clamp"`   |
| {{domxref('CSSMathNegate')}}  | `"negate"`  |
| {{domxref('CSSMathInvert')}}  | `"invert"`  |

## 例

### 基本的な使い方

この例は、`operator` プロパティが、入れ子の値を含め、{{cssxref("calc()")}} 値の `CSSMathValue` サブタイプが表す演算をどのように識別するかを示します。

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
  width: calc(50% - 0.5vw);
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

log(`演算子: ${width.operator}`);
log(`入れ子の値の演算子: ${width.values[1].operator}`);
```

#### 結果

`width` は、`operator` が `"sum"` の `CSSMathSum` オブジェクトとして表されます。これは、`calc(50% - 0.5vw)` が `50%` と `0.5vw` の符号反転値の加算として表されるためです。
第 2 の入れ子の値の `operator` は `"negate"` で、符号反転を表します。

{{EmbedLiveSample("基本的な使い方", 300, 170)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
