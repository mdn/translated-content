---
title: 罫線のインセットの定義
short-title: Defining rule insets
slug: Web/CSS/Guides/Gaps/Rule_insets
l10n:
  sourceCommit: 19fbab455d3289be83e951798d5da060711a7291
---

[グリッド](/ja/docs/Web/CSS/Guides/Grid_layout)、[フレックスボックス](/ja/docs/Web/CSS/Guides/Flexible_box_layout)、[段組み](/ja/docs/Web/CSS/Guides/Multicol_layout)のレイアウトを [CSS 隙間プロパティ](/ja/docs/Web/CSS/Guides/Gaps#プロパティ)を使って作成するとき、列や行の間の隙間と、その隙間にある線の装飾（罫線）を定義して制御できます。罫線の端点は内側または外側にずらせます。内側にずらす量（インセット）を指定します。隙間を横切る罫線は、隙間の交差部で複数の区間に分割することもできます。これらの区間も内側または外側にずらせます。このガイドでは、罫線と罫線区間の端点を内側にずらす方法を説明します。

## 概要

デフォルトでは、グリッドの行や列、フレックス行、フレックスアイテムの間に隙間はありませんが、段組みレイアウトの列間には幅 `1em` の隙間があります。一括指定の {{cssxref("gap")}} プロパティとその構成要素のプロパティを使うと、それぞれのレイアウト内で隣り合う列や行（およびフレックスアイテム）の間隔を制御できます。グリッド、フレックスボックス、段組みレイアウトで隙間を定義する方法については、[CSS 隙間の定義](/ja/docs/Web/CSS/Guides/Gaps/Defining_gaps)を参照してください。

デフォルトでは、行と列の間には空白だけが追加されます。一括指定の {{cssxref("rule")}} プロパティとその構成要素のプロパティを使うと、隙間の中に罫線を追加し、その色、幅、スタイルを定義できます。罫線を描画するには、可視のスタイルが必要です。CSS 隙間の罫線の定義については、[CSS 隙間の罫線の定義](/ja/docs/Web/CSS/Guides/Gaps/Defining_rules)を参照してください。

デフォルトでは、グリッドと段組みレイアウトの行間罫と列間罫は、それぞれ行の幅全体または列の高さ全体に広がります。フレックスボックスでは、フレックス行間の罫線がコンテナー全体に広がります。これらの罫線は、デフォルトでコンテナーの[コンテンツボックス](/ja/docs/Web/CSS/Reference/Values/box-edge#content-box)の端から始まり、端で終わります。CSS 隙間モジュールの `*-rule-inset-cap-*` プロパティを使うと、分割されていない罫線の先頭と末尾を内側または外側にずらせます。

複数行フレックスコンテナーのフレックスアイテム間にある罫線は、コンテナー全体には広がりません。代わりに、フレックスアイテム間の罫線区間は、フレックス行の交差軸方向に広がります。水平と垂直の両方の罫線を設定して交差させると、罫線は複数の**区間**に分割されます。罫線区間は、一方または両方の端で内側または外側にずらせます。CSS 隙間モジュールの `*-rule-inset-junction-*` プロパティを使うと、区間が別の区間に接続または交差する内部の接合部で、罫線区間の先頭と末尾を内側または外側にずらせます。一方、`*-rule-inset-cap-*` プロパティは、コンテナーの端に接する端や、他の罫線区間が接続または交差しない交差部にある端を内側にずらすために使います。

## 罫線を区間に分割する

`*-rule-break` プロパティを使うと、複数の行や列にまたがる罫線を複数の区間に分割できます。次のプロパティを使って、各交差部で罫線を分割する動作を設定できます。

- {{cssxref("column-rule-break")}}: `none`、`normal`、`intersection` キーワードで、列間罫を行の隙間で分割するか、連続させるかを指定します。
- {{cssxref("row-rule-break")}}: 行間罫を列の隙間で分割するか、連続させるかを指定します。`column-rule-break` と同じ値を受け付けます。
- {{cssxref("rule-break")}}: `column-rule-break` と `row-rule-break` を同じ値に設定します。

このデモでは、行間罫または列間罫（あるいは両方）を行と列の隙間の交差部で別々の区間に分割することも、罫線を連続させることもできます。

```css hidden live-sample___overlap live-sample___breaking
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: 60px;
  padding: 1rem;

  gap: 1.5rem;
  column-rule: thick solid darkviolet;
  row-rule: thick solid lime;
}
```

```css hidden live-sample___overlap live-sample___breaking
.grid {
  outline: 2px solid;
  margin: 1rem;
  font-family: monospace;
  font-size: 1.5em;
  background: #efefef;
}
.grid > div {
  outline: 1px solid;
  align-items: center;
  justify-content: center;
  display: flex;
  background: #e0e0e0;
}
```

```html hidden live-sample___overlap live-sample___breaking
<div class="grid">
  <div>1</div>
  <div>2</div>
  <div>3</div>
  <div>4</div>
  <div>5</div>
  <div>6</div>
</div>
```

```html hidden live-sample___breaking
<fieldset>
  <legend>rule-break プロパティの値を変更</legend>
  <label for="crb">column-rule-break</label>
  <select id="crb">
    <option selected>none</option>
    <option>normal</option>
    <option>intersection</option>
  </select>
  <label for="rrb">row-rule-break</label>
  <select id="rrb">
    <option>none</option>
    <option>normal</option>
    <option selected>intersection</option>
  </select>
</fieldset>
```

```css live-sample___breaking
.grid {
  column-rule-break: none;
  row-rule-break: intersection;
}
```

```css hidden live-sample___breaking
body:has(#crb option:nth-of-type(2):checked) .grid {
  column-rule-break: normal;
}
body:has(#crb option:nth-of-type(3):checked) .grid {
  column-rule-break: intersection;
}
body:has(#rrb option:nth-of-type(1):checked) .grid {
  row-rule-break: none;
}
body:has(#rrb option:nth-of-type(2):checked) .grid {
  row-rule-break: normal;
}
fieldset {
  margin: calc(1em - 1px);
}
label,
option {
  font-family: monospace;
}
```

```css hidden live-sample___breaking
@supports not (rule-break: intersection) {
  body::before {
    content: "このブラウザーは rule-break プロパティに対応していません ";
  }
}
```

{{EmbedLiveSample("Breaking", "", "280")}}

`column-rule-break` プロパティと `row-rule-break` プロパティを変更してみてください。デモのボックスは CSS グリッドで配置されています。この場合、デフォルトの `normal` キーワードは `none` として動作し、その結果、隙間の罫線が重なります。`intersection` を設定すると、罫線が区間に分割されます。

`normal` キーワードは、フレックスコンテナーの隙間に適用した場合も `none` として動作します。一方、段組みレイアウトでは `intersection` として動作します。

各罫線や罫線区間の端は、内側または外側にずらせます。このガイドの以降の部分では、端点の種類と制御方法を説明します。

## 罫線区間の端点

区間が隙間に接している場合、デフォルトでは隙間の中に入らず、その隙間の端で終わります。コンテナーの端に接する区間は、コンテナーの[コンテンツボックス](/ja/docs/Web/CSS/Reference/Values/box-edge#content-box)の端まで描画されます。すべての罫線区間の端を内側または外側にずらせます。

### 接合端点とキャップ端点

区間の端点には、**接合端点**と**キャップ端点**の 2 種類があります。罫線が区間に分割されると、区間が終わる隙間の端で他の罫線区間に接続するかどうかによって、端点の種類が決まります。罫線は内部の _接合部_ で交差します。

他の区間がある隙間の接合部にある区間端点は、_接合端点_ です。

```html hidden live-sample___cap live-sample___junction live-sample___start live-sample___end live-sample___length live-sample___percent
<div id="container">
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

  <i id="x">X</i>
  <i id="y">Y</i>
  <i id="z">Z</i>
  <i id="bang">!</i>
</div>
```

```css hidden live-sample___cap live-sample___junction live-sample___start live-sample___end live-sample___length live-sample___percent
#container {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  rule: solid thick magenta;
  column-rule-color: rebeccapurple;
  gap: 1em;
  rule-break: intersection;
  rule-overlap: column-over-row;
  rule-visibility-items: between;
  border: 1px solid rebeccapurple;
  overflow: visible;
  margin: 1em;
}
#container i {
  padding: 8px;
  border: 1px dashed;
}
#x {
  grid-column: 3 / 4;
  grid-row: 4 / 5;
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

@supports not (rule-inset: 10px) {
  body::before {
    content: "このブラウザーは rule-inset プロパティに対応していません ";
  }
}
```

```html hidden live-sample___junction
<p>
  <label
    ><code>rule-inset-junction</code> の値を変更:
    <input type="range" min="-20" max="20" id="v" data-unit="px"
  /></label>
  <output></output>
</p>
```

```html hidden live-sample___cap
<p>
  <label
    ><code>rule-inset-cap</code> の値を変更:
    <input type="range" min="-20" max="20" id="v" data-unit="px"
  /></label>
  <output></output>
</p>
```

```html hidden live-sample___start
<p>
  <label
    ><code>rule-inset-start</code> の値を変更:
    <input type="range" min="-20" max="20" id="v" data-unit="px"
  /></label>
  <output></output>
</p>
```

```html hidden live-sample___end
<p>
  <label
    ><code>rule-inset-end</code> の値を変更:
    <input type="range" min="-20" max="20" id="v" data-unit="px"
  /></label>
  <output></output>
</p>
```

```html hidden live-sample___length
<p>
  <label
    ><code>rule-inset</code> の値を変更:
    <input type="range" min="-20" max="20" id="v" data-unit="px"
  /></label>
  <output></output>
</p>
```

```html hidden live-sample___percent
<p>
  <label
    ><code>rule-inset</code> の値を変更:
    <input type="range" min="-50" max="50" step="5" id="v" data-unit="%"
  /></label>
  <output></output>
</p>
```

```js hidden live-sample___cap live-sample___junction live-sample___start live-sample___end live-sample___length live-sample___percent
const inset = document.getElementById("v");
const container = document.getElementById("container");
const o = document.querySelector("output");

function magic() {
  const val = `${inset.value}${inset.dataset["unit"]}`;
  o.innerText = val;
  return val;
}
```

```js hidden live-sample___junction
inset.addEventListener("input", () => {
  container.style.ruleInsetJunction = magic();
});
```

```js hidden live-sample___cap
inset.addEventListener("input", () => {
  container.style.ruleInsetCap = magic();
});
```

```js hidden live-sample___start
inset.addEventListener("input", () => {
  container.style.ruleInsetStart = magic();
});
```

```js hidden live-sample___end
inset.addEventListener("input", () => {
  container.style.ruleInsetEnd = magic();
});
```

```js hidden live-sample___length live-sample___percent
inset.addEventListener("input", () => {
  container.style.ruleInset = magic();
});
```

一括指定の {{cssxref("rule-inset-junction")}} プロパティの値を変更して、罫線区間の接合端点を確認してください。

{{EmbedLiveSample("junction", "", "280")}}

接合端点ではない区間端点は _キャップ端点_ です。これには、コンテナーのインライン方向およびブロック方向の端にある端点と、{{cssxref("rule-visibility-items")}} プロパティによって追加の区間が描画されない交差部にある端点が含まれます。罫線が分割されずにコンテナーの幅または高さ全体に広がる場合、両端とも _キャップ端点_ です。

コンテナーの端にある端点は、常に _キャップ端点_ です。内部の隙間の接合部にある端点は、他の区間がその接合部にない場合を除いて、すべて _接合端点_ です。他の区間がないのは、[一括指定の `rule-visibility-items` プロパティ](/ja/docs/Web/CSS/Reference/Properties/rule-visibility-items)またはその構成要素のプロパティの設定によって罫線が描画されない場合に限られます。

一括指定の {{cssxref("rule-inset-cap")}} プロパティの値を変更して、罫線区間のキャップ端点を確認してください。

{{EmbedLiveSample("cap", "", "280")}}

### 先頭端と末尾端

各罫線や罫線区間には、**先頭**と**末尾**の 2 つの端点があります。

列間罫と列間罫の区間では、区間の _先頭_ は上端、_末尾_ は下端です。連続する列間罫では、_キャップ先頭_ 端点はコンテナーの上端に、_キャップ末尾_ 端点は下端にあります。列間罫区間の上端または下端が、他の罫線区間のある内部の接合部にある場合、それぞれ _接合先頭_ 端点、_接合末尾_ 端点になります。内部の接合部に他の罫線がない場合は、接合端点ではなく _キャップ先頭_ 端点または _キャップ末尾_ 端点になります。

行間罫と行間罫の区間では、_先頭_ 端点が左端と右端のどちらにあるかは書字方向によって異なります。英語のような左書きの言語では、_先頭_ は左端、_末尾_ は右端です。アラビア語やヘブライ語のような右書きの言語では、_先頭_ は右端、_末尾_ は左端です。行間罫区間の先頭または末尾が、他の罫線区間のある内部の接合部にある場合、それぞれの端点は _キャップ先頭_ および _キャップ末尾_ です。他の罫線区間がない内部の接合部にある列間罫区間の端点も、_キャップ先頭_ または _キャップ末尾_ です。

一括指定の {{cssxref("rule-inset-start")}} プロパティの値を変更して、罫線区間の先頭端点を確認してください。

{{EmbedLiveSample("start", "", "280")}}

一括指定の {{cssxref("rule-inset-end")}} プロパティの値を変更して、罫線区間の末尾端点を確認してください。

{{EmbedLiveSample("end", "", "280")}}

コンテナーの先頭端または末尾端に接する _接合端点_ はありません。それらは常に _キャップ端点_ です。

## 区間の端点を内側にずらす

デフォルトでは、連続する罫線はコンテナーの一方の端からもう一方の端まで描画され、罫線区間は隙間の端から隙間の端まで、またはコンテナーの端まで描画されます。`row-rule-inset-cap-end` などの `*-rule-inset-*` CSS 個別指定プロパティを使うと、`column-` と `row-` の両罫線について、`-start` と `-end`、`-cap` と `-junction` の各端点のインセットを制御できます。これら 8 つの個別指定プロパティを組み合わせる複数の一括指定プロパティもあります。

### `rule-inset` 個別指定プロパティ

個別指定プロパティは `[ column | row ]-rule-inset-[ cap | junction ]-[start | end ]` の形式で記述します。

{{cssxref("column-rule-inset-cap-end")}}、{{cssxref("column-rule-inset-cap-start")}}、{{cssxref("column-rule-inset-junction-end")}}、{{cssxref("column-rule-inset-junction-start")}} などの `column-rule-inset-*` プロパティを使うと、列間罫区間のキャップ端点または接合端点を内側にずらせます。それぞれの個別指定プロパティは、区間の先頭または末尾のいずれかを制御します。

同様に、{{cssxref("row-rule-inset-cap-end")}}、{{cssxref("row-rule-inset-cap-start")}}、{{cssxref("row-rule-inset-junction-end")}}、{{cssxref("row-rule-inset-junction-start")}} などの `row-rule-inset-*` プロパティを使うと、行間罫区間のキャップ端点または接合端点を内側にずらせます。それぞれの個別指定プロパティは、区間の先頭または末尾を制御します。

各個別指定プロパティの値には、{{cssxref("length-percentage")}} または `overlap-join` キーワードのいずれかである `<inset-value>` を 1 つ指定します。長さ値はキャップ端点と接合端点のどちらにも同じように作用します。一方、パーセント値と `overlap-join` キーワードは接合端点を内側にずらし、キャップ端点では `0` に解決されます。

### 長さのインセット値

長さ値は、指定した値だけ区間を内側にずらします。正の `<length>` 値は、指定した値だけ区間を短くします。負の値は外側へのずらしを作り、接合区間を端点に隣接する隙間へ延長します。また、コンテナー端のキャップ区間は、要素のコンテンツボックスの外側まで延長します。

{{EmbedLiveSample("length", "", "280")}}

### パーセント値によるインセット

パーセント値の効果は、区間端点がコンテナーの端と隙間のどちらに接しているかによって異なります。コンテナーの端ではパーセント値の基準が `0` になるため、キャップ区間の端点がコンテナーのコンテンツボックスの外側まで延長されることはありません。

内部の区間端点では、パーセント値はその端点にある隙間を基準とします。つまり、内部の列間罫区間の端点では {{cssxref("row-gap")}} のサイズを、内部の行間罫区間の端点では {{cssxref("column-gap")}} のサイズを基準とします。

`column-rule-inset-end: -50%` を設定すると、行の隙間の幅にかかわらず、接合区間の下端がその下にある行の隙間の中央までずれます。

{{EmbedLiveSample("percent", "", "280")}}

### `overlap-join` キーワード

行間罫と列間罫が分割されない場合、それらは接合部の交差で重なります。接合端点に `overlap-join` を設定した分割された罫線も、内部の接合部で区間端点に接する垂直方向の区間があれば、重なります。

`overlap-join` キーワード値は、内部の区間の端をずらし、罫線区間と垂直な罫線の反対側の端に揃えます。この値は、隙間のサイズの半分（隙間の中央まで延長する分）に罫線の幅の半分を加えた値に解決されます。

例えば、`column-rule-inset-start` に `overlap-join` キーワード値を設定すると、接合区間の先頭端点が行の隙間に向かって上に延長され、その隙間に描画された行間罫の上端に接続します（つまり「接合」します）。

キャップ末尾端に適用すると、`overlap-join` キーワード値は `0` に解決されます。これはコンテナーの端では想定される動作です。内部のキャップ区間では、接合部に区間が重なるべき垂直方向の罫線がないため、この値が役立ちます。

```html hidden live-sample___overlap
<p>
  <label
    ><input type="checkbox" id="v" /> <code>rule-inset-start</code> の値を
    <code>overlap-join</code> に設定</label
  >
</p>
```

```css hidden live-sample___overlap
.grid {
  column-rule-break: intersection;
  rule-width: 10px;
  rule-overlap: column-over-row;
}
:has(#v:checked) .grid {
  rule-inset-start: overlap-join;
}
p {
  margin-left: 1em;
}
```

このデモでは、一括指定の `rule-inset-start` プロパティを `overlap-join` に設定してみてください。

{{EmbedLiveSample("overlap", "", "240")}}

## 一括指定プロパティ

8 個の個別指定プロパティに加えて、15 個の一括指定プロパティがあります。

### _start_ または _end_、行または列、_cap_ と _junction_ 端点の値を定義する

1 つの `<inset-value>` を受け取り、列間罫または行間罫の区間の先頭または末尾について、キャップと接合の両端点のインセットを同じ値に設定する一括指定プロパティがあります。

- {{cssxref("column-rule-inset-end")}}: `column-rule-inset-cap-end` と `column-rule-inset-junction-end` の両方を同じ値に設定し、すべての列間罫区間の下端のインセットを定義します。

- {{cssxref("column-rule-inset-start")}}: `column-rule-inset-cap-start` と `column-rule-inset-junction-start` の両方を同じ値に設定し、すべての列間罫区間の上端のインセットを定義します。

- {{cssxref("row-rule-inset-end")}}: すべての行間罫区間の末尾のインセットを設定し、`row-rule-inset-cap-end` と `row-rule-inset-junction-end` の両方を同じ値にします。

- {{cssxref("row-rule-inset-start")}}: すべての行間罫区間の先頭を内側にずらし、`row-rule-inset-cap-start` と `row-rule-inset-junction-start` の両方を同じ値にします。

### _cap_ または _junction_、行または列の _start_ と _end_ 端点の値を定義する

次の一括指定プロパティを使うと、行または列の特定の種類の端点の先頭と末尾を内側にずらせます。先頭と末尾の端点には、同じ値または異なる 2 つの値を設定できます。

- {{cssxref("column-rule-inset-cap")}}: `column-rule-inset-cap-start` と `column-rule-inset-cap-end` の両方を指定します。値を 1 つだけ指定すると、両方のプロパティにその値が設定されます。値を 2 つ指定すると、1 つ目で `column-rule-inset-cap-start` を、2 つ目で `column-rule-inset-cap-end` を設定します。

- {{cssxref("column-rule-inset-junction")}}: `column-rule-inset-junction-start` と `column-rule-inset-junction-end` の両方を指定します。値を 1 つだけ指定すると、両方のプロパティにその値が設定されます。値を 2 つ指定すると、1 つ目で `column-rule-inset-junction-start` を、2 つ目で `column-rule-inset-junction-end` を設定します。

- {{cssxref("row-rule-inset-cap")}}: `row-rule-inset-cap-start` と `row-rule-inset-cap-end` の両方の値を指定します。値を 1 つだけ指定すると、両方のプロパティにその値が設定されます。値を 2 つ指定すると、1 つ目が `row-rule-inset-cap-start` に、2 つ目が `row-rule-inset-cap-end` に設定されます。

- {{cssxref("row-rule-inset-junction")}}: `row-rule-inset-junction-start` と `row-rule-inset-junction-end` の両方の値を指定します。値を 1 つだけ指定すると、両方のプロパティにその値が設定されます。値を 2 つ指定すると、1 つ目が `row-rule-inset-junction-start` に、2 つ目が `row-rule-inset-junction-end` に設定されます。

### 列と行の一括指定

次の一括指定プロパティを使うと、前述の 2 つの一括指定プロパティを同時に設定できます。特定の種類のすべての端点、またはすべての先頭端点や末尾端点を内側にずらせます。これらの一括指定プロパティには、値を 1 つまたは 2 つ指定できます。

- {{cssxref("rule-inset-cap")}}: `column-rule-inset-cap` と `row-rule-inset-cap` を同じ値に設定します。

- {{cssxref("rule-inset-junction")}}: `column-rule-inset-junction` と `row-rule-inset-junction` を同じ値に設定します。

- {{cssxref("rule-inset-end")}}: `column-rule-inset-end` と `row-rule-inset-end` を同じ値に設定します。

- {{cssxref("rule-inset-start")}}: `column-rule-inset-start` と `row-rule-inset-start` を同じ値に設定します。

### `rule-inset` の一括指定

列間罫区間、行間罫区間、または両方のすべての端点を内側にずらす一括指定プロパティが 3 つあります。これらのプロパティを使うと、末尾、先頭、キャップ、接合の各一括指定プロパティよりも細かく制御でき、4 種類の端点に異なる値を設定できます。

- {{cssxref("row-rule-inset")}}: `row-rule-inset-cap-start`、`row-rule-inset-cap-end`、`row-rule-inset-junction-start`、`row-rule-inset-junction-end` プロパティに、1 つから 4 つまでの `<inset-value>` を指定します。キャップのインセットと接合のインセットに異なる値を設定する場合は、スラッシュ (`/`) で区切ります。

- {{cssxref("column-rule-inset")}}: `column-rule-inset-cap-start`、`column-rule-inset-cap-end`、`column-rule-inset-junction-start`、`column-rule-inset-junction-end` プロパティに、1 つから 4 つまでの `<inset-value>` を指定します。キャップのインセットと接合のインセットに異なる値を設定する場合は、スラッシュ (`/`) で区切ります。

- {{cssxref("rule-inset")}}: `column-rule-inset` と `row-rule-inset` プロパティを同じ値に設定します。また、`rule-inset-cap-start`、`rule-inset-cap-end`、`rule-inset-junction-start`、`rule-inset-junction-end` プロパティに、1 つから 4 つまでの `<inset-value>` を指定します。キャップのインセットと接合のインセットに異なる値を設定する場合は、スラッシュ (`/`) で区切ります。

値が 23 種類もあることを考えると、8 つの異なる値を設定する一括指定プロパティがないのは意外です。

## 関連情報

- [CSS 隙間の定義](/ja/docs/Web/CSS/Guides/Gaps/Defining_gaps)
- [CSS 隙間の罫線の定義](/ja/docs/Web/CSS/Guides/Gaps/Defining_rules)
- [CSS 隙間](/ja/docs/Web/CSS/Guides/Gaps)モジュール
