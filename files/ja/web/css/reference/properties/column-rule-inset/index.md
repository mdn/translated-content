---
title: "`column-rule-inset` プロパティ"
short-title: column-rule-inset
slug: Web/CSS/Reference/Properties/column-rule-inset
l10n:
  sourceCommit: aff0d69102197844c3ea2ce6c40b379aa89c76d9
---

{{SeeCompatTable}}

**`column-rule-inset`** は [CSS](/ja/docs/Web/CSS) の[一括指定](/ja/docs/Web/CSS/Guides/Cascade/Shorthand_properties)プロパティで、すべての列間罫区間のキャップ端点と接合端点を同じ値または異なる値だけずらすために使用できます。

{{InteractiveExample("CSS デモ: column-rule-inset")}}

```css interactive-example-choice
column-rule-inset: -20px / 20px;
```

```css interactive-example-choice
column-rule-inset: 5px 10px / -5px -10px;
```

```css interactive-example-choice
column-rule-inset: 1em;
```

```css interactive-example-choice
column-rule-inset: 0.5em / 25%;
```

```css interactive-example-choice
column-rule-inset: 1em / overlap-join;
```

```html interactive-example
<section id="default-example">
  <div id="example-element">
    <i>A</i>
    <i>B</i>
    <i>C</i>
    <i>D</i>
    <i>E</i>
    <i>F</i>
    <i>G</i>
    <i>H</i>
    <i>I</i>
    <i>J</i>
    <i>K</i>
    <i>L</i>
    <i>M</i>
    <i>N</i>
    <i>O</i>
    <i>P</i>
    <i>Q</i>

    <i id="y">Y</i>
    <i id="z">Z</i>
    <i id="bang">!</i>
  </div>
</section>
```

```css interactive-example
#example-element {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  rule: solid thick rebeccapurple;
  column-rule-color: magenta;
  gap: 1em;
  rule-overlap: column-over-row;
  rule-visibility-items: between;
  border: 1px solid rebeccapurple;
  overflow: visible;
  margin: 1em;
}
#example-element i {
  padding: 8px;
  border: 1px dashed;
}
#y {
  grid-column: 4 / 5;
  grid-row: 4 / 5;
}
#z {
  grid-column: 5 / 6;
  grid-row: 4 / 5;
}
#bang {
  grid-column: 6 / 7;
  grid-row: 4 / 5;
}
```

## 構成プロパティ

このプロパティは、以下の CSS プロパティの一括指定です。

- {{cssxref("column-rule-inset-cap-end")}}
- {{cssxref("column-rule-inset-cap-start")}}
- {{cssxref("column-rule-inset-junction-end")}}
- {{cssxref("column-rule-inset-junction-start")}}

## 構文

```css
/* 単一の値 */
column-rule-inset: overlap-join;
column-rule-inset: 0;
column-rule-inset: 1em;
column-rule-inset: -5px;
column-rule-inset: -25%;

/* 先頭と末尾の値 */
column-rule-inset: overlap-join 1em;
column-rule-inset: -5px -25%;

/* キャップと接合部の値 */
column-rule-inset: 0 / 1em;
column-rule-inset: -5px / -25%;

/* cap-start cap-end / junction-start junction-end */
column-rule-inset: 0 1em / -5px -25%;
column-rule-inset: -1em 1em / overlap-join 5%;

/* グローバル値 */
column-rule-inset: inherit;
column-rule-inset: initial;
column-rule-inset: revert;
column-rule-inset: revert-layer;
column-rule-inset: unset;
```

### 値

このプロパティは、以下のリストから 1 ～ 4 個の値で指定します。

- `overlap-join`
  - : 接合区間が行間罫をまたがって伸びるように指定します。{{cssxref("row-gap")}} 値の半分と使用されている {{cssxref("row-rule-width")}} 値の半分を加えた値に解決します。キャップ端点では `0` に解決します。
- {{cssxref("length-percentage")}}
  - : インセットのサイズを指定します。[パーセント値](#パーセント値)は交差する隙間の幅を基準にします。この幅は隙間の接合部にある区間の端点では `row-gap` の幅、コンテナーの端にある端点では `0` です。

## 解説

一括指定の `column-rule-inset` プロパティは、{{cssxref("column-rule-inset-cap-start")}}、{{cssxref("column-rule-inset-cap-end")}}、{{cssxref("column-rule-inset-junction-start")}}、{{cssxref("column-rule-inset-junction-end")}} プロパティを設定し、すべての列の[キャップと接合区間の端点](/ja/docs/Web/CSS/Guides/Gaps/Rule_insets#接合端点とキャップ端点)を単一の宣言で内側または外側にずらすことができます。正の値は区間のサイズを縮小（インセット）し、負の値は区間のサイズを拡大して外側にずらします。デフォルト値は `0` です。

値を 1 個指定した場合、4 つのプロパティすべてにその値が設定されます。

値を 2 個指定した場合、`column-rule-inset-cap-start` と `column-rule-inset-junction-start` に最初の値が、`column-rule-inset-cap-end` と `column-rule-inset-junction-end` に 2 番目の値が設定されます。

値の間にスラッシュがある場合、`column-rule-inset-cap-start` と `column-rule-inset-cap-end` に最初の値が、`column-rule-inset-junction-start` と `column-rule-inset-junction-end` に 2 番目の値が設定されます。

```css
column-rule-inset: cap / junction;
```

値を 4 個設定する場合、キャップ値と接合部の値の間にスラッシュを含めます。

```css
column-rule-inset: cap-start cap-end / junction-start junction-end;
```

`column-rule-inset` プロパティは {{cssxref("row-rule-inset")}} プロパティとともに、一括指定の {{cssxref("rule-inset")}} を使用して設定できます。

### パーセント値

パーセント値の基準は端点の位置によって異なります。内部の端点のパーセント値は、端点が接する隙間の幅、通常は {{cssxref("row-gap")}} に加えて、{{cssxref("align-content")}} 値による追加の間隔を基準にします。コンテナー端の端点のパーセント値は `0` を基準にします。例えば、`column-rule-inset: 50%` は、内部の接合部では行の隙間の半分に、コンテナーの端では `0` に解決します。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### 基本的な使い方

この例では、フレックスコンテナー上のすべての列間罫区間の端点を同じ値で内側にずらすように `column-rule-inset` を設定しています。

#### HTML

マークアップには、それぞれ 7 個の子要素を含む 2 個の {{htmlelement("div")}} 要素があります。2 個のコンテナーの唯一の違いは、2 番目のコンテナーに `column` クラスが追加されていることです。

```html
<h1>列間罫の端点を内側にずらす</h1>
<article>
  <section>
    <h2>flex-direction: row</h2>
    <div class="flexbox">
      <div></div>
      <div></div>
      <div></div>
      <div></div>
      <div></div>
      <div></div>
      <div></div>
    </div>
  </section>
  <section>
    <h2>flex-direction: column</h2>
    <div class="flexbox column">
      <div></div>
      <div></div>
      <div></div>
      <div></div>
      <div></div>
      <div></div>
      <div></div>
    </div>
  </section>
</article>
```

```html hidden
<p>
  <label
    >インセットのサイズを変更してください。
    <input type="range" min="-40" max="16" value="12" id="inset"
  /></label>
  <output id="o">12px</output>
</p>
```

#### CSS

{{cssxref("display")}} プロパティを使用して、`.flexbox` 要素をフレックスコンテナーにします。{{cssxref("flex-wrap")}} と {{cssxref("flex-line-count")}} を使用してアイテムを 3 本のフレックス行に均等配置します。`lightblue` の {{cssxref("rule")}} を定義して行と列の両方の隙間を塗り、その後、{{cssxref("column-rule-color")}} を上書きして、列の隙間の装飾を濃い `blue` に設定します。最後に、`column-rule-inset` を単一の値 `12px` に設定します。

```css
.flexbox {
  display: flex;
  flex-wrap: balance;
  flex-line-count: 3;
  gap: 20px;
  rule: 5px solid lightblue;
  column-rule-color: blue;

  column-rule-inset: 12px;
}
```

また、`.column` コンテナーで {{cssxref("flex-direction")}} を設定し、フレックスコンテナーの主軸を変更して、アイテムを行ではなく列方向に配置します。

```css
.column {
  flex-direction: column;
}
```

簡潔にするため、残りの CSS は非表示です。

```css hidden
body {
  font-family: sans-serif;
  text-align: center;
  line-height: 2rem;
}
h1 {
  font-size: 1.25em;
}
h2 {
  font-size: 1em;
}
article {
  display: flex;
  gap: 5vw;
  rule: 1px solid black;
  width: 100vw;
}
section {
  flex-basis: 45vw;
}
.flexbox > div {
  border: 1px solid green;
  background-color: lime;
  flex: 1 1 auto;
  height: 30px;
}
output {
  display: inline-block;
  width: 2em;
}
p {
  margin-top: 2.5em;
}
@layer no-support {
  @supports not (column-rule-inset: 12px) {
    body::before {
      content: "このブラウザーは column-rule-inset プロパティに対応していません";
      background-color: wheat;
      display: block;
      text-align: center;
      padding: 1rem 0;
    }
  }
}
```

```js hidden live-sample___basic
const inset = document.getElementById("inset");
const containers = document.querySelectorAll(".flexbox");
const output = document.getElementById("o");

inset.addEventListener("input", () => {
  const val = `${inset.value}px`;
  containers[0].style.columnRuleInset = val;
  containers[1].style.columnRuleInset = val;
  output.innerText = val;
});
```

#### 結果

{{EmbedLiveSample("Basic usage", "", "350")}}

インセットのサイズを変更してください。すべての列区間が等しく拡大・縮小することに注目してください。

### 2 値の構文

この例では、長さの値を 2 個指定した場合にスラッシュ (`/`) を含めるか省略するかによる効果を示します。

#### HTML

```html hidden
<code>column-rule-inset: 12px / 32px;</code>
```

16 個の項目を持つリストを含めます。

```html
<ul id="ul">
  <li>1</li>
  <li>2</li>
  <li>3</li>
  <li>4</li>
  <li>5</li>
  <li>6</li>
  <li>7</li>
  <li>8</li>
  <li>9</li>
  <li>10</li>
  <li>11</li>
  <li>12</li>
  <li>13</li>
  <li>15</li>
  <li>16</li>
</ul>
```

```html hidden
<p>
  <label><input type="checkbox" id="slash" /> スラッシュを削除</label>
</p>

<p>
  <label
    >最初の値のサイズを変更してください。
    <input type="range" min="-40" max="40" value="12" id="inset1"
  /></label>
  <output id="o1">12px</output>
</p>
<p>
  <label
    >2 番目の値のサイズを変更してください。
    <input type="range" min="-40" max="40" value="32" id="inset2"
  /></label>
  <output id="o2">32px</output>
</p>
```

#### CSS

隣接するアイテム間が `20px` の {{cssxref("gap")}} となる 6 列のグリッドコンテナーを作成します。{{cssxref("column-rule")}} プロパティと {{cssxref("row-rule")}} プロパティを指定し、それらの隙間に列間罫と行間罫を追加します。{{cssxref("rule-overlap")}} プロパティを使用して列間罫を行間罫の上に描画し、{{cssxref("rule-break")}} プロパティを `intersection` に設定して、罫線をすべての交差部で区切ります。また、コンテナーの端を示すために {{cssxref("border")}} を追加します。最後に、`column-rule-inset` プロパティを `12px / 32px` に設定し、すべてのキャップ端点を `12px`、すべての接合端点を `32px` 内側にずらします。

```css
ul {
  display: grid;
  grid-template-columns: repeat(6, auto);
  list-style-type: none;
  gap: 20px;
  column-rule: 10px solid olive;
  row-rule: 10px solid palegoldenrod;
  rule-overlap: column-over-row;
  rule-break: intersection;
  border: 1px solid;

  column-rule-inset: 12px / 32px;
}
```

簡潔にするため、残りの CSS は非表示です。

```css hidden
body {
  padding: 10px 20px;
}
ul {
  place-items: center;
  width: 95vw;
  padding: 0;
  line-height: 2rem;
}
li {
  text-align: center;
  font-family: sans-serif;
  background-color: #ededed;
  padding: 1em;
  width: 100%;
  box-sizing: border-box;
}
@layer no-support {
  @supports not (column-rule-inset: 12px / 32px) {
    body::before {
      content: "このブラウザーは column-rule-inset プロパティに対応していません";
      background-color: wheat;
      display: block;
      text-align: center;
      padding: 1rem 0;
    }
  }
}
```

```js hidden live-sample___caps live-sample___percents
const title = document.querySelector("code");
const slash = document.getElementById("slash");
const inset1 = document.getElementById("inset1");
const inset2 = document.getElementById("inset2");
const ul = document.getElementById("ul");
const output1 = document.getElementById("o1");
const output2 = document.getElementById("o2");

slash.addEventListener("input", () => {
  doEverything();
});

inset1.addEventListener("input", () => {
  doEverything();
});

inset2.addEventListener("input", () => {
  doEverything();
});

function doEverything() {
  const s = slash.checked ? " " : " / ";
  const one = (output1.innerText = `${inset1.value}px`);
  const two = (output2.innerText = `${inset2.value}px`);
  const txt = (ul.style.columnRuleInset = `${one} ${s} ${two}`);
  title.innerText = `column-rule-inset: ${txt};`;
}
```

{{EmbedLiveSample("Two-value syntax", "", "420")}}

スラッシュを切り替えてください。スラッシュがある場合、最初の値は（コンテナーの端にある）キャップ端点を、2 番目の値は接合端点を指定します。スラッシュがない場合、最初の値は列間罫の先頭（上端）のインセットを、2 番目の値は末尾（下端）のインセットを指定します。スライダーを使用して、一方または両方の値を変更することもできます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("column-rule-inset-end")}}
- {{cssxref("column-rule-inset-start")}}
- {{cssxref("row-rule-inset")}} 一括指定
- {{cssxref("rule-inset")}} 一括指定
- {{cssxref("column-rule-break")}}
- {{cssxref("rule-break")}} 一括指定
- {{cssxref("rule-overlap")}}
- {{cssxref("rule-visibility-items")}}
- {{cssxref("rule")}} 一括指定
- [罫線のインセットの定義](/ja/docs/Web/CSS/Guides/Gaps/Rule_insets)
- [CSS 隙間](/ja/docs/Web/CSS/Guides/Gaps)モジュール
