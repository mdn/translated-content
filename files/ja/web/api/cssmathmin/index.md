---
title: CSSMathMin
slug: Web/API/CSSMathMin
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSMathMin`** は [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Object_Model) のインターフェイスで、CSS の {{CSSXref("min", "min()")}} 関数を表します。

{{InheritanceDiagram}}

## コンストラクター

- {{domxref("CSSMathMin.CSSMathMin", "CSSMathMin()")}}
  - : 新しい `CSSMathMin` オブジェクトを生成します。

## インスタンスプロパティ

_親インターフェイスである {{DOMxRef("CSSMathValue")}} から継承したプロパティがあります。_

- {{domxref('CSSMathMin.values')}} {{ReadOnlyInline}}
  - : 1 つ以上の {{domxref("CSSNumericValue")}} オブジェクトを含む {{domxref("CSSNumericArray")}} オブジェクトを返します。

## 静的メソッド

_親インターフェイスである {{DOMxRef("CSSMathValue")}} から継承したメソッドがあります。_

## インスタンスメソッド

_親インターフェイスである {{DOMxRef("CSSMathValue")}} から継承したメソッドがあります。_

## 解説

CSS の {{cssxref("min", "min()")}} 関数は、カンマ区切りの 1 つ以上の値を引数として受け取り、それらの中から最小の値を返します。

ピクセルの長さなど、すべての引数が絶対的な値である場合、`min()` は構文解析時に単一の値に解決され、CSS 型付きオブジェクトモデルでは {{domxref("CSSUnitValue")}} として表されます。
引数の一つが `vw` や `%` のような相対単位を使用するために、`min()` 式を構文解析時に単一の値に解決できない場合、関数は `CSSMathMin` オブジェクトとして表され、`min()`（または `CSSMathMin()` コンストラクター）に渡された引数が `values` プロパティとして公開されます。

`CSSMathMin` は解決された値ではなく、`min()` 関数そのものを表すことに注意してください。
`min()` を使用するプロパティの値を取得するには、計算値を読み取る必要があります（例えば、{{domxref("Window.getComputedStyle", "getComputedStyle()")}} を使用します）。

## 例

### 基本的な使い方

以下のコードは、3 つの値から `CSSMathMin` インスタンスを生成し、`operator` プロパティと `values` プロパティを読み戻します。

```js
const min = new CSSMathMin(CSS.px(10), CSS.em(5), CSS.percent(50));

console.log(min.constructor.name); // "CSSMathMin"
console.log(min.operator); // 'min'
console.log(min.values);
// CSSNumericArray {0: CSSUnitValue, 1: CSSUnitValue, 2: CSSUnitValue, length: 3}
console.log(min.values[0]); // CSSUnitValue {value: 10, unit: "px"}
```

### `min()` の表現

この例は、すべての引数が絶対的な値かどうかに応じて、{{cssxref("min", "min()")}} が {{domxref("CSSUnitValue")}} または `CSSMathMin` としてどのように表されるかを示します。

#### HTML

```html
<div id="demoBox">テキスト</div>
```

```html hidden
<pre id="log"></pre>
```

#### CSS

`width` はすべての引数が絶対的な長さである `min()` を使用して設定されるため、ブラウザーはすぐに単一の固定値に解決できます。
`font-size` は引数の一つが相対単位 `vw` を使用する `min()` を使用して設定されるため、ブラウザーはレイアウトまで解決できません（`CSSMathMin` として表されます）。

```css
#demoBox {
  width: min(10px, 50px);
  font-size: min(1rem, 5vw);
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
`font-size` は、`min()` 関数の元のオペランドを公開する `CSSMathMin` オブジェクトとして表されます。

{{EmbedLiveSample("`min()` の表現", 300, 300)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
