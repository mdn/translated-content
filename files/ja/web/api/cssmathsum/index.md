---
title: CSSMathSum
slug: Web/API/CSSMathSum
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("CSS Typed Object Model API")}}{{AvailableInWorkers}}

[CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Object_Model) の **`CSSMathSum`** インターフェイスは、結果を単一の値として表せない場合に、2 つ以上の {{domxref("CSSNumericValue")}} 値の和を表します。

{{InheritanceDiagram}}

## コンストラクター

- {{domxref("CSSMathSum.CSSMathSum", "CSSMathSum()")}}
  - : 新しい `CSSMathSum` オブジェクトを生成します。

## インスタンスプロパティ

親インターフェイスである {{DOMxRef("CSSMathValue")}} からプロパティを継承しています。

- {{domxref('CSSMathSum.values')}} {{ReadOnlyInline}}
  - : 1 つ以上の {{domxref("CSSNumericValue")}} オブジェクトを含む {{domxref("CSSNumericArray")}} オブジェクトを返します。

## 静的メソッド

親インターフェイスである {{DOMxRef("CSSMathValue")}} からメソッドを継承しています。

## インスタンスメソッド

親インターフェイスである {{DOMxRef("CSSMathValue")}} からメソッドを継承しています。

## 解説

加算または減算を単一の値に解決できない場合、例えば長さとパーセントのようにオペランドが異なる単位を使用する場合は、`CSSMathSum` が生成されます。

結合できないオペランドに対して {{domxref("CSSNumericValue.add", "add()")}} または {{domxref("CSSNumericValue.sub", "sub()")}} を呼び出すと `CSSMathSum` が返されます。すべてのオペランドが同じ単位を共有する場合は、代わりに単一の {{domxref('CSSUnitValue')}} に解決されます。
これに対して {{domxref('CSSNumericValue.toSum','toSum()')}} は、項を単一の値に結合できる場合でも常に `CSSMathSum` を返します。

[`StylePropertyMapReadOnly.get()`](/ja/docs/Web/API/StylePropertyMapReadOnly/get) も同様に `CSSMathSum` を返します。単一の値に結合できない加算または減算に解決される {{cssxref("calc()")}} 値の場合です。

`CSSMathSum` は解決された値ではなく、和の式そのものを表します。
解決された値を取得するには、{{domxref("Window.getComputedStyle", "getComputedStyle()")}} を使用します。

## 例

### 基本的な使い方

以下のコードは、3 つの値から `CSSMathSum` インスタンスを生成し、`operator` プロパティと `values` プロパティを読み戻します。

```js
const sum = new CSSMathSum(CSS.px(10), CSS.em(5), CSS.percent(50));

console.log(sum.constructor.name); // "CSSMathSum"
console.log(sum.operator); // 'sum'

console.log(sum.values); // CSSNumericArray {0: CSSUnitValue, 1: CSSUnitValue, 2: CSSUnitValue, length: 3}
console.log(sum.values[0]); // CSSUnitValue {value: 10, unit: "px"}
```

### `calc()` の表現

この例は、項が単位を共有するかどうかに応じて、{{cssxref("calc()")}} の加算が {{domxref("CSSUnitValue")}} または `CSSMathSum` のどちらで表されるかを示します。

#### HTML

```html
<div id="demoBox">テキスト</div>
```

```html hidden
<pre id="log"></pre>
```

#### CSS

`width` は項がどちらも `px` 長である `calc()` の和で設定されるため、ブラウザーはすぐに単一の固定値に解決できます。
`font-size` は `rem` と `vw` を混在させる `calc()` の和で設定されるため、ブラウザーはレイアウトまで項を結合できません（`CSSMathSum` で表されます）。

```css
#demoBox {
  width: calc(10px + 5px);
  font-size: calc(1rem + 5vw);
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

まず、デモボックスのスタイルルールを検索し、{{domxref("CSSStyleRule.styleMap", "styleMap")}} を使用して `width` および `font-size` の値を読み取ります。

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
`font-size` は、`calc()` の和の元の項を公開する `CSSMathSum` オブジェクトとして表されます。

{{EmbedLiveSample("`calc()` の表現", 300, 300)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSNumericValue.add", "add()")}}
- {{domxref("CSSNumericValue.sub", "sub()")}}
- {{domxref("CSSNumericValue.toSum", "toSum()")}}
- {{domxref("CSSMathValue.operator")}}
- {{domxref("CSSMathNegate")}}
- {{domxref("CSSMathProduct")}}
