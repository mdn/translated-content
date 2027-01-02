---
title: CSSMathClamp
slug: Web/API/CSSMathClamp
l10n:
  sourceCommit: 793b293c6c43b480bf060c2f98ca9240712f461e
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSMathClamp`** は [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Object_Model) のインターフェイスで、CSS の {{CSSXref("clamp", "clamp()")}} 関数を表します。

{{InheritanceDiagram}}

## コンストラクター

- {{domxref("CSSMathClamp.CSSMathClamp", "CSSMathClamp()")}}
  - : 新しい `CSSMathClamp` オブジェクトを生成します。

## インスタンスプロパティ

_親インターフェイスである {{DOMxRef("CSSMathValue")}} から継承したプロパティがあります。_

- {{domxref("CSSMathClamp.lower")}} {{readonlyinline}}
  - : 最小値を含む {{domxref("CSSNumericValue")}} オブジェクトを返します。
- {{domxref("CSSMathClamp.value")}} {{readonlyinline}}
  - : 推奨値を含む {{domxref("CSSNumericValue")}} オブジェクトを返します。
- {{domxref("CSSMathClamp.upper")}} {{readonlyinline}}
  - : 上限値を含む {{domxref("CSSNumericValue")}} オブジェクトを返します。

## 静的メソッド

_親インターフェイスである {{DOMxRef("CSSMathValue")}} から継承したメソッドがあります。_

## インスタンスメソッド

_親インターフェイスである {{DOMxRef("CSSMathValue")}} から継承したメソッドがあります。_

## 解説

CSS の {{CSSXref("clamp", "clamp()")}} 関数は、最小値、推奨値、最大値の 3 つの引数を受け取り、最小値と最大値の間に制限した推奨値を返します。

ピクセルの長さなど、3 つの引数がすべて絶対的な値である場合、`clamp()` は構文解析時に単一の値に解決され、CSS 型付きオブジェクトモデルでは {{domxref("CSSUnitValue")}} として表されます。
引数の一つが `vw` や `%` のような相対単位を使用するために、`clamp()` 式を構文解析時に単一の値に解決できない場合、関数は `CSSMathClamp` オブジェクトとして表され、`clamp()`（または `CSSMathClamp()` コンストラクター）に渡された 3 つの引数が `lower`、`value`、`upper` プロパティとして公開されます。

`CSSMathClamp` は解決された値ではなく、`clamp()` 関数そのものを表すことに注意してください。
制限されたプロパティの値を取得するには、計算値を読み取る必要があります（例えば、{{domxref("Window.getComputedStyle", "getComputedStyle()")}} を使用します）。

## 例

### 基本的な使い方

以下のコードは、3 つの長さから `CSSMathClamp` インスタンスを生成し、`lower`、`value`、`upper` プロパティを読み戻します。

```js
const clamp = new CSSMathClamp(CSS.px(10), CSS.percent(50), CSS.px(500));

console.log(clamp.constructor.name); // "CSSMathClamp"
console.log(clamp.lower); // CSSUnitValue {value: 10, unit: "px"}
console.log(clamp.value); // CSSUnitValue {value: 50, unit: "percent"}
console.log(clamp.upper); // CSSUnitValue {value: 500, unit: "px"}
```

### `clamp()` の表現

この例は、すべての引数が絶対的な値かどうかに応じて、{{CSSXref("clamp", "clamp()")}} が {{domxref("CSSUnitValue")}} または `CSSMathClamp` としてどのように表されるかを示します。

#### HTML

まず、制限されたプロパティを設定する {{htmlelement("div")}} 要素 `#demoBox` を宣言します。

```html
<div id="demoBox">テキスト</div>
```

```html hidden
<pre id="log"></pre>
```

#### CSS

ボックスの `width` は、3 つの引数がすべて絶対的な長さである `clamp()` を使用して設定されるため、ブラウザーはすぐに単一の固定値に解決できます。
`font-size` は、推奨値に相対単位 `vw` を使用する `clamp()` で設定されるため、ブラウザーはレイアウトまで解決できません（`CSSMathClamp` として表されます）。

```css
#demoBox {
  width: clamp(10px, 50px, 500px);
  font-size: clamp(1rem, 5vw, 3rem);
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
log(` lower: ${fontSize.lower}`);
log(` value: ${fontSize.value}`);
log(` upper: ${fontSize.upper}`);
log(` 解決値: ${getComputedStyle(demoBox).fontSize}`);
```

#### 結果

`width` は単一の `CSSUnitValue` として出力され、その解決値はその値そのものと一致します。
`font-size` は `CSSMathClamp` として出力され、`clamp()` 関数の元のオペランドを公開します。

{{EmbedLiveSample("`clamp()` の表現", 300, 300)}}

### 制限された値の検査

この例では、3 つの範囲スライダーを使用して `CSSMathClamp` の `lower`、推奨値、`upper` を設定し、{{domxref("StylePropertyMap.set", "attributeStyleMap.set()")}} を使用してボックスの幅に適用します。
これにより、範囲を変更したときに `width` の制限された値へ与える影響を確認できます。

スライダーをドラッグすると、`lower`、`value`、`upper` の報告値が変わります。これらは常に `CSSMathClamp` に渡された 3 つのオペランドを反映するためです。なお、`value` はスライダーに表示されるピクセルではなく `vw` で報告されます。推奨スライダーの横の出力には、ピクセル値とコンストラクターに実際に渡された `vw` 相当値の両方が表示され、変換を確認できます。対して、ボックスの実際のレンダリング幅は、この `vw` 値を 2 つのピクセル境界で制限した結果であり、例えば推奨スライダーを下限スライダーより下または上限スライダーより上にドラッグした場合は、`value` 自体と大幅に異なることがあります。

#### HTML

まず、サイズ変更可能なボックス用の {{htmlelement("div")}} 要素、幅の最小値、推奨値、上限値を設定する 3 つのスライダー、スライダーの値を数値で表示する {{htmlelement("output")}} 要素を定義します。
3 つのスライダーはすべて 0 ～ 400 ピクセルの範囲を共有するため、位置を直接比較できます。
`lower < pref < upper` となる初期値を設定します。

```html
<div id="box"></div>
<div class="controls">
  <label for="lower">下限 (px)</label>
  <input id="lower" type="range" min="0" max="400" value="50" />
  <output for="lower" id="lowerOut"></output>

  <label for="pref">推奨 (px)</label>
  <input id="pref" type="range" min="0" max="400" value="180" />
  <output for="pref" id="prefOut"></output>

  <label for="upper">上限 (px)</label>
  <input id="upper" type="range" min="0" max="400" value="350" />
  <output for="upper" id="upperOut"></output>
</div>
<pre id="log"></pre>
```

最後に、ボックスの幅に関する情報を出力する `#log` 要素を定義します。

#### CSS

CSS はボックス、スライダー、その他の要素の視覚的なプロパティと配置を設定します。

```css
#box {
  height: 50px;
  background: rebeccapurple;
}

.controls {
  display: grid;
  grid-template-columns: auto 1fr auto;
  align-items: center;
  gap: 0.5rem 1rem;
  max-width: 400px;
}

.controls output {
  font-family: monospace;
  text-align: right;
}
```

```css hidden
#log {
  height: 100px;
  overflow: scroll;
  padding: 0.5rem;
  border: 1px solid black;
}
```

#### JavaScript

まず、ボックス、スライダー、出力要素を参照する変数を作成します。

```js
const box = document.querySelector("#box");
const lowerInput = document.querySelector("#lower");
const prefInput = document.querySelector("#pref");
const upperInput = document.querySelector("#upper");
const lowerOut = document.querySelector("#lowerOut");
const prefOut = document.querySelector("#prefOut");
const upperOut = document.querySelector("#upperOut");
```

```js hidden
const logElement = document.querySelector("#log");
function log(text) {
  logElement.innerText += `${text}\n`;
}
```

次に、スライダーの値に基づいてボックスと出力要素を更新する `update()` 関数を呼び出します。
スライダーの位置が変更されるたびに関数が呼び出されるようリスナーを設定します。

```js
[lowerInput, prefInput, upperInput].forEach((el) =>
  el.addEventListener("input", update),
);
update();
```

以下に示す `update()` 関数は、スライダーの値を出力し、それらを使用して `CSSMathClamp` を生成し、ボックスの `width` 属性に設定します。
ボックスの属性スタイルは {{domxref("HTMLElement.attributeStyleMap")}} を使用して読み取り、取得した `width` の値とボックスのレンダリング幅も出力します。

一つの複雑な点は、`lower` と `upper` はスライダーと完全に一致するピクセル値として `CSSMathClamp()` コンストラクターに渡される一方、推奨値のピクセル値は最初に `vw`（ビューポート幅）単位に変換されることです。
これは、3 つのオペランドがすべて絶対的な長さ（例えばすべてピクセル）である場合、ブラウザーが `clamp()` を単一の固定値に解決でき、その値が `CSSMathClamp` ではなく {{domxref("CSSUnitValue")}} として読み戻されるためです。
推奨値を `vw` のような相対単位に変換すると、ブラウザーはレイアウトまで式を解決できないため、3 つのオペランドがすべて揃った生きた `CSSMathClamp` として値を保持します。

```js
function update() {
  logElement.innerText = "";

  // 推奨スライダーは下限スライダーと上限スライダーと同じ 0～400px の範囲を使用するため、
  // CSSMathClamp に渡す前にその値を vw に変換する。
  const prefVw = (prefInput.value / window.innerWidth) * 100;
  lowerOut.textContent = `${lowerInput.value}px`;
  prefOut.textContent = `${prefInput.value}px (~${prefVw.toFixed(1)}vw)`;
  upperOut.textContent = `${upperInput.value}px`;

  try {
    const clampValue = new CSSMathClamp(
      CSS.px(lowerInput.value),
      CSS.vw(prefVw),
      CSS.px(upperInput.value),
    );
    box.attributeStyleMap.set("width", clampValue);
    const widthClamp = box.attributeStyleMap.get("width");
    const valuePx = (widthClamp.value.value / 100) * window.innerWidth;
    log(`型: ${widthClamp.constructor.name}`);
    log(`下限: ${widthClamp.lower}`);
    log(`値: ${widthClamp.value} (~${valuePx.toFixed(1)}px)`);
    log(`上限: ${widthClamp.upper}`);
    log(`レンダリング幅: ${getComputedStyle(box).width}`);
  } catch (e) {
    log(`エラー: ${e.message}`);
  }
}
```

#### 結果

スライダーをドラッグして、`lower`、`value`、`upper` が常にスライダーの位置と一致すること、レンダリング幅が `lower` と `upper` の間に制限されることを確認してください。

{{EmbedLiveSample("制限された値の検査", 300, 350)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSMathMax")}}
- {{domxref("CSSMathMin")}}
