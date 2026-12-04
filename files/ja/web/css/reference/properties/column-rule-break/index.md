---
title: "`column-rule-break` プロパティ (CSS)"
short-title: column-rule-break
slug: Web/CSS/Reference/Properties/column-rule-break
l10n:
  sourceCommit: 19fbab455d3289be83e951798d5da060711a7291
---

{{SeeCompatTable}}

**`column-rule-break`** は [CSS](/ja/docs/Web/CSS) のプロパティで、列間罫が行の隙間と交差する箇所で、その列間罫を区間に分割する動作を設定します。

{{InteractiveExample("CSS デモ: column-rule-break")}}

```css interactive-example-choice
column-rule-break: none;
```

```css interactive-example-choice
column-rule-break: normal;
```

```css interactive-example-choice
column-rule-break: intersection;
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
    <i>R</i>
    <i>S</i>
    <i>T</i>
    <i>U</i>
    <i>V</i>
    <i>W</i>
    <i>X</i>
    <i>Y</i>
    <i>Z</i>
  </div>
</section>
```

```css interactive-example
#example-element {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  column-rule: solid thick orange;
  row-rule: solid thick lavender;
  gap: 15px;
  rule-overlap: column-over-row;
}
#example-element i {
  padding: 5px;
}
```

## 構文

```css
/* キーワード値 */
column-rule-break: none;
column-rule-break: normal;
column-rule-break: intersection;

/* グローバル値 */
column-rule-break: inherit;
column-rule-break: initial;
column-rule-break: revert;
column-rule-break: revert-layer;
column-rule-break: unset;
```

### 値

このプロパティは、以下のリストにある単一のキーワードで指定します。

- `none`
  - : 列間罫が行の隙間と交差する場合でも、列間罫が途切れることはありません。つまり、連続した列間罫が、コンテナーの高さ全体にわたって、端から端まで描画されます。
- `normal`
  - : グリッドコンテナーおよびフレックスコンテナーでは、`none` と同様に動作します。段組みでは、`intersection` と同様に動作します。これがデフォルト値です。
- `intersection`
  - : 列間罫は、行の隙間と交差するたびに途切れます。列間罫の区間は、コンテナーまたは隙間の端で始まったり終わったりします。

## 解説

`column-rule-break` プロパティは、列間罫が行の隙間を横切る際に、その線を複数の区間に分割するかどうかを指定します。

列間罫は、列の隙間に 1 つ以上の区間として描画されます。この区間は、グリッドでは別々の列にある隣接するグリッドアイテムの間に、フレックスレイアウトでは `flex-direction` に応じてフレックスアイテムまたはフレックス行の間に、段組みレイアウトでは段の間に段間罫として描画されます。

`column-rule-break` プロパティは、区切りが発生するかどうかのみを決定します。デフォルトでは、それぞれの区間は隙間の端（またはコンテナーの端）で開始および終了するため、列間罫の区間の切れ目の高さは行の隙間の高さと同じになります。行の隙間が `0` の場合、この区切りは表示されないことがあります。両端の位置は、{{cssxref("column-rule-inset")}} プロパティで制御できます。

`column-rule-break` が `none` に設定されている場合、切れ目は発生しません。この場合、列間罫は連続し、`column-rule-inset` の値は、コンテナーの端にある列間罫の左右の端にのみ影響します。切れ目がある場合、`column-rule-inset` プロパティは、各列間罫の区間の開始点と終了点に影響します。

`column-rule-break` プロパティは、{{cssxref("row-rule-break")}} プロパティと同様に、{{cssxref("rule-break")}} 一括指定を使用して設定できます。

列間罫がデフォルトで単一の連続した区間で構成されるか、行の隙間で区切られる複数の区間で構成されるかは、コンテナーの種類によって異なります。

### グリッドコンテナー

グリッドコンテナーでは、デフォルトで、列間罫は行の隙間と交差する部分でも途切れることなく続き、これは `column-rule-break: none` と同じ挙動です。`column-rule-break: intersection` を設定すると、本来なら交差するはずの区間が、行の隙間ごとに強制的に区切られるようになります。

```html-nolint hidden
<h1>グリッドでのデフォルトの罫線分割</h1>
<div class="grid">
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
</div>
<p>
  <label
    ><input type="checkbox" />
    <code>column-rule-break: intersection</code></label
  > を設定
</p>
```

```css hidden
h1,
div {
  font-family: sans-serif;
  text-align: center;
}
h1 {
  font-size: 1.25em;
}
h2 {
  font-size: 1em;
}

:has(:checked) .grid {
  column-rule-break: intersection;
}
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  rule: 5px solid blue;
  row-rule-color: lightblue;
  rule-overlap: column-over-row;
  width: 100%;
}

.grid > div {
  border: 1px solid green;
  background-color: lime;
  height: 30px;
}

@layer no-support {
  @supports not (column-rule-break: intersection) {
    body::before {
      content: "このブラウザーは column-rule-break プロパティに対応していません";
      background-color: wheat;
      display: block;
      text-align: center;
      padding: 1rem 0;
    }
  }
}
```

{{EmbedLiveSample("grid containers", "", "240")}}

デフォルトで、列間罫は途切れません。チェックボックスをオンにすると、`column-rule-break` が `intersection` に設定され、本来なら連続する列間罫がすべての「交差」箇所で途切れるようになります。デフォルトでは、区間間の切れ目の高さは {{cssxref("row-gap")}} と同じで、この例では `20px` です。

### フレックスコンテナー

フレックスボックスでは、列間罫がデフォルトですべての行の隙間で分割されるかどうかは、`flex-direction` の設定によって決まります。書字方向が横書きの場合、`flex-direction` が `row` または `row-reverse` に設定されていると、列間罫はそれぞれの行の隙間で分割され、これは `column-rule-break: intersection` と同等です。`flex-direction` が `column` または `column-reverse` の場合、列間罫はデフォルトで連続し、これは `column-rule-break: none` と同等です。

```html-nolint hidden
<h1>フレックスボックスでのデフォルトの罫線分割</h1>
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
<p>
  <label
    ><input type="checkbox" />
    <code>column-rule-break: intersection</code></label
  > を設定
</p>
```

```css hidden
h1,
article {
  font-family: sans-serif;
  text-align: center;
}
h1 {
  font-size: 1.25em;
}
h2 {
  font-size: 1em;
}

:has(:checked) .flexbox {
  column-rule-break: intersection;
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
.flexbox {
  display: flex;
  flex-flow: balance;
  flex-line-count: 3;
  gap: 20px;
  rule: 5px solid blue;
  row-rule-color: lightblue;
  width: 100%;
}
.column {
  flex-flow: column balance;
  gap: 20px;
}

.flexbox > div {
  border: 1px solid green;
  background-color: lime;
  flex: 1 1 auto;
  height: 30px;
}

@layer no-support {
  @supports not (column-rule-break: intersection) {
    body::before {
      content: "このブラウザーは column-rule-break プロパティに対応していません";
      background-color: wheat;
      display: block;
      text-align: center;
      padding: 1rem 0;
    }
  }
}
```

{{EmbedLiveSample("Flex containers", "", "300")}}

横書きでは、`column-rule-break` を `intersection` に設定しても、その影響は `column` および `column-reverse` のシナリオにおける列間罫にのみ及びます。

### 段組みコンテナー

段組みコンテナーでは、デフォルトの `normal` は `intersection` と同じ動作をします。行間罫はデフォルトで連続しますが、段間罫は交差するたびに途切れます。段間罫は、行の隙間ごとに区間に分かれ、それぞれの区間は隙間の端から始まり、端で終わります。これらの開始位置と終了位置は、`column-rule-inset` プロパティを使用して変更できます。

```html hidden
<h1>段組みでのデフォルトの罫線分割</h1>
<ol>
  <li>One fish</li>
  <li>Two fish</li>
  <li>Red fish</li>
  <li>Blue fish</li>
  <li>Black fish</li>
  <li>Blue fish</li>
  <li>Old fish</li>
  <li>New fish.</li>
  <li>This one has a little star.</li>
  <li>This one has a little car.</li>
  <li>Say! What a lot</li>
  <li>Of fish there are.</li>
  <li>Yes. Some are blue.</li>
  <li>And some are blue.</li>
  <li>Some are old.</li>
  <li>And some are new.</li>
  <li>Some are sad.</li>
  <li>And some are glad.</li>
  <li>And some are very, very bad.</li>
  <li>Why are they</li>
  <li>Sad and glad and bad?</li>
  <li>I do not know.</li>
  <li>Go ask your dad.</li>
</ol>
<fieldset>
  <legend><code>column-rule-break:</code> を設定</legend>
  <label
    ><input type="radio" name="break" value="none" /> <code>none</code></label
  >
  <label
    ><input type="radio" name="break" value="normal" checked />
    <code>normal</code></label
  >
  <label
    ><input type="radio" name="break" value="intersection" />
    <code>intersection</code></label
  >
</fieldset>
```

```css hidden
h1,
ol,
fieldset {
  font-family: sans-serif;
  text-align: center;
}
h1 {
  font-size: 1.25em;
}
ol {
  columns: 3 / 4em;
  gap: 20px;
  rule: 5px solid blue;
  row-rule-color: lightblue;
  rule-overlap: column-over-row;
}
li {
  border: 1px solid green;
  background-color: lime;
  list-style-type: none;
  margin-bottom: 5px;
}
:has([value="normal"]:checked) ol {
  column-rule-break: normal;
}
:has([value="intersection"]:checked) ol {
  column-rule-break: intersection;
}
:has([value="none"]:checked) ol {
  column-rule-break: none;
}
label {
  margin-right: 20px;
}
@layer no-support {
  @supports not (column-rule-break: intersection) {
    body::before {
      content: "このブラウザーは column-rule-break プロパティに対応していません";
      background-color: wheat;
      display: block;
      text-align: center;
      padding: 1rem 0;
    }
  }
}
```

{{EmbedLiveSample("multi-col containers", "", "540")}}

`none` を選択すると、段間罫は区間に分割されなくなります。代わりにコンテナーの上端から下端に達するまで連続するようになります。`column-rule-inset` プロパティを使用すると、段間罫の両端の位置を調整できます。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### 基本的な使い方

この例では、`column-rule-break` プロパティを使用してグリッドコンテナー内の各罫線区間を分割し、行の隙間の間に列間罫の区間を作成します。`row-gap` プロパティを変更すると、区間のサイズが変わります。

#### HTML

50 件のアイテムからなるリストと、行の隙間の幅を選択するためのスライダーを作成します。簡潔にするため、HTML の大部分は省略しています。

```html
<ul>
  <li>1</li>
  <li>2</li>
  ...
  <li>49</li>
  <li>50</li>
</ul>
```

```html hidden live-sample___basic
<p>
  <label
    >行間の幅を変更しましょう。
    <input type="range" min="0" max="32" value="16" id="gap"
  /></label>
  <output id="o"></output>
</p>
<ul id="ul">
  <li>1</li>
  <li>2</li>
  <li>3</li>
  <li>5</li>
  <li>6</li>
  <li>7</li>
  <li>8</li>
  <li>9</li>
  <li>10</li>
  <li>11</li>
  <li>12</li>
  <li>13</li>
  <li>14</li>
  <li>15</li>
  <li>16</li>
  <li>17</li>
  <li>18</li>
  <li>19</li>
  <li>20</li>
  <li>21</li>
  <li>22</li>
  <li>23</li>
  <li>24</li>
  <li>25</li>
  <li>26</li>
  <li>27</li>
  <li>28</li>
  <li>29</li>
  <li>30</li>
  <li>31</li>
  <li>32</li>
  <li>33</li>
  <li>34</li>
  <li>35</li>
  <li>36</li>
  <li>37</li>
  <li>38</li>
  <li>39</li>
  <li>40</li>
  <li>41</li>
  <li>42</li>
  <li>43</li>
  <li>44</li>
  <li>45</li>
  <li>46</li>
  <li>47</li>
  <li>48</li>
  <li>49</li>
  <li>50</li>
</ul>
```

#### CSS

順序なしリストを 8 列のコンテナーとして定義し、{{cssxref("grid-template-columns")}} プロパティで行と列を作成し、{{cssxref("list-style-type")}} を `none` に設定して箇条書き記号を除去します。{{cssxref("gap")}} を `20px` に指定して、行間と列間に `20px` の実線の行間罫と列間罫を引く余地を確保します。また、行の装飾の上に列の装飾が描画されるように、{{cssxref("rule-overlap")}} プロパティを設定します。最後に、列間罫がすべての交点で途切れるように設定します。

```css live-sample___basic
ul {
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  list-style-type: none;
  gap: 20px;

  column-rule: 10px solid olive;
  row-rule: 10px solid palegoldenrod;
  rule-overlap: column-over-row;

  column-rule-break: intersection;
}
```

簡潔にするため、残りの CSS は省略しています。

```css hidden live-sample___basic
ol {
  place-items: center;
  width: 95vw;
}
li {
  text-align: center;
  font-family: sans-serif;
  line-height: 50px;
}
@layer no-support {
  @supports not (column-rule-break: intersection) {
    body::before {
      content: "このブラウザーは column-rule-break プロパティに対応していません";
      background-color: wheat;
      display: block;
      text-align: center;
      padding: 1rem 0;
    }
  }
}
```

```js hidden live-sample___basic
const gap = document.getElementById("gap");
const ul = document.getElementById("ul");
const output = document.getElementById("o");

gap.addEventListener("input", () => {
  output.innerText = ul.style.rowGap = `${gap.value}px`;
});
```

#### 結果

{{EmbedLiveSample("Basic", "", "600")}}

行の隙間を広げると、列間罫の区間間の隙間も広がる様子に注目してください。行の隙間を `0px` にすると、列の装飾が連続しているように表示されますが、実際はそうではありません。区間間の隙間が `0px` になると目に見えないかもしれませんが、各区間はその隙間の両端で始まり、終わるため、`column-rule-inset-*` プロパティで設定したオフセットは引き続き適用されます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("row-rule-break")}}
- {{cssxref("rule-break")}} 一括指定
- {{cssxref("rule-inset")}} 一括指定
- {{cssxref("rule-overlap")}}
- {{cssxref("rule-visibility-items")}}
- {{cssxref("rule")}} 一括指定
- [罫線のインセットの定義](/ja/docs/Web/CSS/Guides/Gaps/Rule_insets) ガイド
- [CSS 隙間](/ja/docs/Web/CSS/Guides/Gaps)モジュール
