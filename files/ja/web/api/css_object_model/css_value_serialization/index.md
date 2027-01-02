---
title: CSS 値のシリアライズ
slug: Web/API/CSS_Object_Model/CSS_value_serialization
l10n:
  sourceCommit: 7cabe7010a0ccfcf587ddac1571963eba102090d
---

{{APIRef("CSSOM")}}

一部の CSSOM API は、プロパティ値の[データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)に基づいて、プロパティ値を標準化された文字列表現に**シリアライズ**します。例えば、`hsl(240 100% 50%)` の構文を使用して色を設定した場合でも、JavaScript からアクセスすると、同等の `"rgb(0, 0, 255)"` の構文で返されます。

CSS データ型は、複数の構文で表すことができます。例えば、{{cssxref("&lt;color&gt;")}} データ型は、色名 (`red`)、16 進表記 (`#ff0000`)、関数表記 (`rgb(255 0 0)`)、その他を使用して表すことができます。これらの異なる構文は、[CSS 値の処理](/ja/docs/Web/CSS/Guides/Cascade/Property_value_processing)のすべての段階で完全に同等です。これは、JavaScript で同じ文字列を単一引用符または二重引用符で書けたり、同じ数値を異なる形式 (`16`、`16.0`、`0x10`) で書けたりすることと似ています。

CSS は値の処理中にこれらの表面上の表現をすべて同じ基礎的な値へ変換するため、一度解析された CSSOM から元の構文を復元することは、不可能になることがよくあります。さらに、表現を正規化すると、元の記述方法ではなく、コンテンツがユーザーにどのように表示されるかに基づく比較や計算を可能にするため、スクリプトでより有用な場合があります。

## 値のシリアライズのタイミングと方法

シリアライズは、次のような JavaScript API を通じて CSS プロパティ値を文字列として読み取る際に行われます。

- {{domxref("CSSStyleDeclaration.getPropertyValue()")}}
- {{domxref("CSSStyleDeclaration.cssText")}}
- {{domxref("CSSStyleDeclaration")}} オブジェクトのプロパティへ直接アクセスする場合（例: `element.style.backgroundColor`）

API により、[値の処理](/ja/docs/Web/CSS/Guides/Cascade/Property_value_processing)の異なる段階で `CSSStyleDeclaration` オブジェクトが返されるため、シリアライズの挙動も多少異なります。例えば、{{domxref("Window.getComputedStyle()")}} と {{domxref("HTMLElement.style")}} はプロパティの[解決値](/ja/docs/Web/CSS/Guides/Cascade/Property_value_processing#解決値)を返しますが、{{domxref("CSSStyleRule.style")}} はほぼ[指定値](/ja/docs/Web/CSS/Guides/Cascade/Property_value_processing#指定値)を返します。

> [!NOTE]
> [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API) は、単位やその他の CSS 構文を表すことができます。しかし、要素から取得したスタイル宣言は処理済みであり、元の構文を保持しません。例えば、`CSS.cm(1).toString()` はピクセルへシリアライズせずに `"1cm"` を返しますが、`element.computedStyleMap().get("margin-left").toString()` は解決されたピクセル値を返します。

CSS 値の型にはそれぞれ、CSS 仕様で定義されたシリアライズ形式があります。一般的なルールには次のものがあります。

- キーワード（`auto`、`block`、`none`など）はすべて小文字でシリアライズします。
- {{cssxref("angle")}}: 文脈によって何らかの角度単位でシリアライズします（仕様では明示されていません）。`element.style` と `getComputedStyle()` では `deg` です。
- {{cssxref("&lt;color&gt;")}}:
  - sRGB 色（{{cssxref("named-color")}}、`transparent`、{{cssxref("system-color")}}、{{cssxref("hex-color")}}、`rgb`、`hsl`、`hwb`）では、すべての引数が数値である古いカンマ区切り構文 `rgb(R, G, B)` または `rgba(R, G, B, A)` にシリアライズします。アルファ値がちょうど `1` の場合は `rgb` の形式になります。
  - `lab()`、`lch()`、`oklab()`、`oklch()`、`color()` の色では、数値引数を持つ関数形式を維持します。
  - キーワード `currentColor` は `currentcolor` としてシリアライズします。
- {{cssxref("percentage")}}: パーセントとして維持します。
- {{cssxref("ratio")}}: `" / "` で区切られた 2 つの数値にシリアライズします。
- {{cssxref("url_value", "&lt;url&gt;")}}: 絶対 URL に解決した値を引用符付きの {{cssxref("url_value", "&lt;url&gt;")}} (`url("...")`) としてシリアライズします。

なお、`<percentage>` 値は値の処理中に絶対的な寸法（`<length>` など）へ計算されることが多いため、計算済みスタイルからシリアライズするとパーセントとして表示されない場合があります。{{cssxref("&lt;frequency&gt;")}}、{{cssxref("&lt;length&gt;")}}、{{cssxref("&lt;resolution&gt;")}}、{{cssxref("&lt;time&gt;")}} などの単位付き寸法では、シリアライズされる単位は文脈によって決まり、仕様では十分に明示されていません。`getComputedStyle()` と `element.style` は、それぞれ `Hz`、`px`、`dppx`、`s` にシリアライズします。

一括指定プロパティの値をシリアライズする場合は、その構成要素となる個別指定プロパティをシリアライズし、その一括指定プロパティのルールに従って結合します。

> [!NOTE]
> CSS プロパティ、特に `font` のような複雑なプロパティがどのようにシリアライズされるかについては、多くの複雑な詳細があります。仕様で未定義の場合やブラウザー間で挙動が一致しない場合があります。使用する用途に応じて挙動をテストし確認する必要があります。

```html
<div>例の要素</div>
```

```css
div {
  position: absolute; /* キーワード */
  rotate: 1rad; /* <angle> */
  color: hsl(240 50% 50%); /* <color> */
  background-color: hsl(120 50% 50% / 0.3); /* アルファ付き <color> */
  border-color: lab(10 -120 -120); /* sRGB 以外の色空間の <color> */
  margin: 2em; /* 相対 <length> */
  padding: 2cm; /* 絶対 <length> */
  font-size: calc(1em + 2px); /* 複雑な式 */
  left: 50%; /* <percentage> */
  animation-duration: 500ms; /* <time> */
}
```

```js
const element = document.querySelector("div");
const table = document.createElement("table");
const elemStyle = getComputedStyle(element);
const ruleStyle = document.getElementById("css-output").sheet.cssRules[0].style;
const head = table.createTHead().insertRow();
["プロパティ", "getComputedStyle()", "CSSStyleRule"].forEach((text) => {
  const th = document.createElement("th");
  th.textContent = text;
  head.appendChild(th);
});
for (const property of [
  "position",
  "rotate",
  "color",
  "background-color",
  "border-color",
  "margin",
  "padding",
  "font-size",
  "left",
  "animation-duration",
]) {
  const row = document.createElement("tr");
  const propCell = document.createElement("td");
  const valueCell = document.createElement("td");
  const ruleCell = document.createElement("td");
  propCell.textContent = property;
  valueCell.textContent = elemStyle.getPropertyValue(property);
  ruleCell.textContent = ruleStyle.getPropertyValue(property);
  row.appendChild(propCell);
  row.appendChild(valueCell);
  row.appendChild(ruleCell);
  table.appendChild(row);
}
document.body.appendChild(table);
```

{{EmbedLiveSample("値のシリアライズのタイミングと方法", "", 400)}}

## 例

### 色の値のシリアライズ

色はシリアライズの影響を受ける最も一般的な型の一つです。`hsl()`、`hwb()`、キーワード、または最新の色空間のいずれを使用して色を定義した場合でも、JavaScript は通常、[古い `rgb()` または `rgba()` 形式](/ja/docs/Web/CSS/Reference/Values/color_value/rgb#構文)で返します。

以下の例は、JavaScript からアクセスしたときに異なる色形式がどのようにシリアライズされるかを示します。

```html
<div class="example hsl">HSL 色</div>
<div class="example lab">LAB 色</div>
<div class="example named">名前付き色</div>
<div class="example alpha">透明色</div>
<pre id="output"></pre>
```

```css
.example {
  padding: 10px;
  margin: 5px;
  color: white;
}

.hsl {
  background-color: hsl(240 50% 50%);
}

.lab {
  background-color: lab(100% 0 0);
}

.named {
  background-color: blue;
}

.alpha {
  background-color: hsl(120 50% 50% / 0.3);
}
```

```js
const examples = document.querySelectorAll(".example");
const output = document.getElementById("output");

examples.forEach((element) => {
  const style = getComputedStyle(element);
  output.textContent += `${element.className}: ${style.getPropertyValue("background-color")}\n`;
});
```

{{EmbedLiveSample("色の値のシリアライズ", , 400)}}

### 長さの値のシリアライズ

長さも一般的な例です。相対単位（`em`、`%`など）は、JavaScript API を通じてシリアライズされると、絶対ピクセルへ解決されることがよくあります。

```js
element.style.marginLeft = "2em";
console.log(getComputedStyle(element).marginLeft);
// "32px"（フォントサイズによる）
```

この正規化により、スクリプトは一貫して長さを比較または計算できます。

## 仕様書

{{Specifications}}

## 関連情報

- [`CSSStyleDeclaration.getPropertyValue()`](/ja/docs/Web/API/CSSStyleDeclaration/getPropertyValue)
- [`Window.getComputedStyle()`](/ja/docs/Web/API/Window/getComputedStyle)
- [CSS 色](/ja/docs/Web/CSS/Guides/Colors)
- {{cssxref("&lt;color&gt;")}}
- [CSS 値と単位](/ja/docs/Web/CSS/Guides/Values_and_units)モジュール
