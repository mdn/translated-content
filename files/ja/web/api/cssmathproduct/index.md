---
title: CSSMathProduct
slug: Web/API/CSSMathProduct
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("CSS Typed Object Model API")}}{{AvailableInWorkers}}

**`CSSMathProduct`** は [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Object_Model) のインターフェイスで、結果を単一の値として表せない場合に、2 つ以上の {{domxref("CSSNumericValue")}} 値の積を表します。

{{InheritanceDiagram}}

## コンストラクター

- {{domxref("CSSMathProduct.CSSMathProduct", "CSSMathProduct()")}}
  - : 新しい `CSSMathProduct` オブジェクトを生成します。

## インスタンスプロパティ

_親インターフェイスである {{DOMxRef("CSSMathValue")}} から継承したプロパティがあります。_

- {{domxref('CSSMathProduct.values')}} {{ReadOnlyInline}}
  - : 1 つ以上の {{domxref("CSSNumericValue")}} オブジェクトを含む {{domxref("CSSNumericArray")}} オブジェクトを返します。

## 静的メソッド

_親インターフェイスである {{DOMxRef("CSSMathValue")}} から継承したメソッドがあります。_

## インスタンスメソッド

_親インターフェイスである {{DOMxRef("CSSMathValue")}} から継承したメソッドがあります。_

## 解説

乗算または除算を単一の値に解決できない場合、常に `CSSMathProduct` が生成されます。
値のいずれか自体が単一の単位値ではなく計算式である場合、例えば `1px + 2%` のような和を乗算または除算する場合に発生します。
また、乗算では `10px * 20px` または長さとパーセントのように、複数の値が単位を持つ場合に発生します。除算では、`10px / 2px` または `10 / 2px` のように、除数が単位を持つ場合に常に発生します。

{{domxref("CSSNumericValue.mul", "mul()")}} が単一の {{domxref("CSSUnitValue")}} を返すのは、すべての値が `CSSUnitValue` で、すべて、または一つを除くすべての値が単位のない数値である場合だけです。
{{domxref("CSSNumericValue.div", "div()")}} も同様ですが、除数がすべて単位のない数値である必要があります。
それ以外の場合、どちらのメソッドも `CSSMathProduct` を返します。

[`StylePropertyMapReadOnly.get()`](/ja/docs/Web/API/StylePropertyMapReadOnly/get) も同様に `CSSMathProduct` を返します。単一の値に結合できない乗算または除算に解決される {{cssxref("calc()")}} 値の場合です。

`CSSMathProduct` は解決された値ではなく、積の式そのものを表します。
解決された値を取得するには、{{domxref("Window.getComputedStyle", "getComputedStyle()")}} を使用します。

## 例

### 基本的な使い方

以下のコードは、2 つの値から `CSSMathProduct` インスタンスを生成し、`operator` プロパティと `values` プロパティを読み戻します。

```js
const product = new CSSMathProduct(CSS.px(10), CSS.percent(50));

console.log(product.constructor.name); // "CSSMathProduct"
console.log(product.operator); // 'product'
console.log(product.values); // CSSNumericArray {0: CSSUnitValue, 1: CSSUnitValue, length: 2}
console.log(product.values[0]); // CSSUnitValue {value: 10, unit: "px"}
```

### `calc()` の表現

この例は、{{cssxref("calc()")}} の乗算が単一の値に解決できるかどうかに応じて、{{domxref("CSSUnitValue")}} または `CSSMathProduct` としてどのように表されるかを示します。

#### HTML

```html
<div id="demoBox">Text</div>
```

```html hidden
<pre id="log"></pre>
```

#### CSS

`width` は長さと単位のない数値の `calc()` 積を使用して設定されるため、ブラウザーはすぐに単一の固定値に解決できます。
`font-size` は単位のない数値と `1rem` および `5vw` の括弧付きの和を乗算する `calc()` 積を使用して設定されます。和自体は単位を混在させるため単一の値に結合できず、積も結合できないため、`CSSMathProduct` として表されます。

```css
#demoBox {
  width: calc(10px * 2);
  font-size: calc(2 * (1rem + 5vw));
}
```

```css hidden
#log {
  height: 200px;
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

まず、デモボックスのスタイルルールを検索し、{{domxref("CSSStyleRule.styleMap", "styleMap")}} を使用して `width` と `font-size` の値を読み取ります。

```js
const demoBox = document.querySelector("#demoBox");

const rules = document.getElementById("css-output").sheet.cssRules;
const rule = [...rules].find((r) => r.selectorText === "#demoBox");
const styleMap = rule.styleMap;
const width = styleMap.get("width");
const fontSize = styleMap.get("font-size");
```

次に、CSS 型付きオブジェクトモデルで表された型と値を、計算（解決）された値とともに出力します。

```js
log("幅");
log(` 型: ${width.constructor.name}`);
log(` 値: ${width}`);
log(` 解決値: ${getComputedStyle(demoBox).width}`);

log("\nフォントサイズ");
log(` 型: ${fontSize.constructor.name}`);
log(` 値: [${[...fontSize.values].join(", ")}]`);
log(` 解決値: ${getComputedStyle(demoBox).fontSize}`);
```

#### 結果

`width` は解決された幅と一致する値を持つ `CSSUnitValue` オブジェクトとして表されます。
`font-size` は、`calc()` 積の元の項を公開する `CSSMathProduct` オブジェクトとして表されます。

{{EmbedLiveSample("`calc()` の表現", 300, 300)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSNumericValue.mul", "mul()")}}
- {{domxref("CSSNumericValue.div", "div()")}}
- {{domxref("CSSMathValue.operator")}}
- {{domxref("CSSMathInvert")}}
- {{domxref("CSSMathSum")}}
