---
title: "`flex-wrap` プロパティ"
short-title: flex-wrap
slug: Web/CSS/Reference/Properties/flex-wrap
l10n:
  sourceCommit: 3fb9ea0187429234b47cb0385a9515a69757fe63
---

**`flex-wrap`** は [CSS](/ja/docs/Web/CSS) のプロパティで、フレックスアイテムを単一行に押し込むか、あるいは複数行に折り返してもよいかを指定します。折り返しを許可する場合は、行を積み重ねる方向の制御も可能です。

一括指定プロパティの {{cssxref("flex-flow")}} を使用すると、フレックスコンテナーの主軸と交差軸をそれぞれ定義する {{CSSXRef("flex-direction")}} プロパティと `flex-wrap` プロパティを同時に設定できます。

{{InteractiveExample("CSS デモ: flex-wrap")}}

```css interactive-example-choice
flex-wrap: nowrap;
```

```css interactive-example-choice
flex-wrap: wrap;
```

```css interactive-example-choice
flex-wrap: wrap-reverse;
```

```css interactive-example-choice
flex-wrap: wrap balance;
```

```html interactive-example
<section class="default-example" id="default-example">
  <div class="transition-all" id="example-element">
    <div>Item One</div>
    <div>Item Two</div>
    <div>Item Three</div>
    <div>Item Four</div>
    <div>Item Five</div>
    <div>Item Six</div>
    <div>Item Seven</div>
  </div>
</section>
```

```css interactive-example
#example-element {
  border: 1px solid #c5c5c5;
  width: 80%;
  display: flex;
}

#example-element > div {
  background-color: rgb(0 0 255 / 0.2);
  border: 3px solid blue;
  width: 60px;
  margin: 10px;
}
```

## 構文

```css
/* キーワード値 */
flex-wrap: nowrap;
flex-wrap: wrap;
flex-wrap: wrap-reverse;
flex-wrap: balance;
flex-wrap: wrap balance;
flex-wrap: balance wrap-reverse;

/* グローバル値 */
flex-wrap: inherit;
flex-wrap: initial;
flex-wrap: revert;
flex-wrap: revert-layer;
flex-wrap: unset;
```

### 値

このプロパティは、次のリストから単一の値を指定するか、`balance` を使用する場合はスペース区切りの 2 個の値を指定します。

- `nowrap`
  - : フレックスアイテムは単一行に配置され、フレックスコンテナーからはみ出すことがあります。これは初期値です。
- `wrap`
  - : フレックスアイテムを複数行に分割できます。
- `wrap-reverse`
  - : `wrap` と同様に動作しますが、行が逆順に配置されます。
- `balance`
  - : 複数行に分割されたフレックスアイテムを、行の長さができるだけ似るように分散します。`balance` を唯一のキーワードとして指定した場合、もう一方のキーワードは `wrap` が既定になります。

## 解説

`flex-wrap` プロパティは、フレックスコンテナーの子フレックスアイテムを複数のフレックス行に折り返すかどうか、および折り返す場合は子要素をフレックス行全体に均等に分散するかどうかを指定します。

初期値の `nowrap` は、すべてのアイテムを単一のフレックス行に配置するため、コンテナーからはみ出す可能性があることを指定します。`wrap` および `wrap-reverse` キーワードは、フレックスアイテムを複数行に流れる、つまり折り返すことを指定することで、はみ出しを防ぎます。

`wrap` の場合、交差軸の先頭は {{cssxref("flex-direction")}} の値と現在の[書字方向](/ja/docs/Web/CSS/Guides/Writing_modes)に応じて、[インラインの先頭またはブロックの先頭](/ja/docs/Glossary/Flow_relative_values)に相当します。`wrap-reverse` の場合、交差軸の先頭はインラインの末尾またはブロックの末尾に相当します。

### フレックスアイテムの分散を均等化

既定では、`wrap` または `wrap-reverse` を指定すると、次の行にアイテムを折り返す前に、各フレックス行がフレックスアイテムで埋められます。このためアイテムの分散が不均一になり、最後のフレックス行に含まれるアイテムが少なくなる場合があります。これらのアイテムの {{cssxref("flex-grow")}} 値が 0 以外である場合、余った利用可能な空間がこの少ないアイテムに分配され、埋まったフレックス行のアイテムよりはるかに大きくなります。

`balance` キーワードを使用すると、アイテムを行全体により均等に分散できます。必要に応じて、{{cssxref("flex-line-count")}} プロパティを使用して、均等化されたアイテムを分散する最小行数を定義できます。

`balance` を唯一のキーワードとして指定した場合、もう一方のキーワードは `wrap` が既定になります。

均等化して折り返すフレックスコンテナーには、{{cssxref("flex-line-count")}} 値を適用して、フレックスアイテムを分散する最小行数を指定できます。`flex-wrap` 内で `balance` が指定されていない場合、`flex-line-count` プロパティは効果がありません。

`balance` を `nowrap` とともに指定した場合、このプロパティは不正になります。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### フレックスコンテナーの wrap 値の設定

#### HTML

```html live-sample___flex-wrap-values
<h4>これは flex-wrap: wrap の例です</h4>
<div class="content">
  <div class="red">1</div>
  <div class="green">2</div>
  <div class="blue">3</div>
</div>
<h4>これは flex-wrap: nowrap の例です</h4>
<div class="content1">
  <div class="red">1</div>
  <div class="green">2</div>
  <div class="blue">3</div>
</div>
<h4>これは flex-wrap: wrap-reverse の例です</h4>
<div class="content2">
  <div class="red">1</div>
  <div class="green">2</div>
  <div class="blue">3</div>
</div>
```

#### CSS

```css live-sample___flex-wrap-values
/* 共通スタイル */
.content,
.content1,
.content2 {
  color: white;
  font: 100 24px/100px sans-serif;
  height: 150px;
  width: 897px;
  text-align: center;
}

.content div,
.content1 div,
.content2 div {
  height: 50%;
  width: 300px;
}
.red {
  background: orangered;
}
.green {
  background: yellowgreen;
}
.blue {
  background: steelblue;
}

/* フレックスボックススタイル */
.content {
  display: flex;
  flex-wrap: wrap;
}
.content1 {
  display: flex;
  flex-wrap: nowrap;
}
.content2 {
  display: flex;
  flex-wrap: wrap-reverse;
}
```

#### 結果

{{EmbedLiveSample("flex-wrap-values", "100%", "700")}}

### `balance` キーワードのデモ

この例では、`flex-wrap` プロパティ内の `balance` キーワードと、さまざまな `flex-line-count` 値の効果を示します。

#### HTML

```html hidden live-sample___the-balance-keyword
<form>
  <div>
    <input type="checkbox" id="reverse" name="reverse" />
    <label for="reverse"><code>wrap-reverse</code> を設定しますか？</label>
  </div>
  <div>
    <input type="checkbox" id="balance" name="balance" checked />
    <label for="balance"><code>balance</code> を設定しますか？</label>
  </div>
  <div>
    <label for="line-count"><code>flex-line-count</code></label>
    <input
      type="range"
      id="line-count"
      name="line-count"
      min="1"
      max="12"
      value="3" />
    <output>3</output>
  </div>
</form>

<hr />

<p>現在の設定: <code>flex-wrap: wrap; flex-line-count: 3;</code></p>

<hr />
```

クラスが `box` のコンテナー要素 {{htmlelement("div")}} を含め、このコンテナーには 10 個の子 `<div>` 要素があります。

```html live-sample___the-balance-keyword
<div class="box">
  <div>One</div>
  <div>Two</div>
  <div>Three</div>
  <div>Four</div>
  <div>Five</div>
  <div>Six</div>
  <div>Seven</div>
  <div>Eight</div>
  <div>Nine</div>
  <div>Ten</div>
</div>
```

また、フレックスコンテナーの次の機能を変更できるコントロールも含めます。

- `flex-wrap` を `wrap` と `wrap-reverse` の間で切り替える。
- `balance` キーワードを有効または無効にする。
- `flex-line-count` 値を変更する。

簡潔にするため、HTML と JavaScript は非表示にしています。

#### CSS

`.box` に `display: flex` を適用してフレックスコンテナーにし、いくつかの `flex-wrap` 値と `flex-line-count` 値を設定して、フレックスの子要素を最低 3 行に均等に折り返します。ライブデモで値を変更できます。フレックスの子要素には {{cssxref("flex")}} 値 `1 1 150px` を設定して、基準幅を `150px` とし、同じフレックス行内のアイテム間で残りの空間を均等に分配します。

```css live-sample___the-balance-keyword
.box {
  display: flex;
  flex-wrap: wrap balance;
  flex-line-count: 3;
}

.box > * {
  flex: 1 1 150px;
}
```

```css hidden live-sample___the-balance-keyword
.box {
  width: 100%;
  border: 2px dotted rgb(96 139 168);
  gap: 10px;
}

.box > * {
  border: 2px solid rgb(96 139 168);
  border-radius: 5px;
  background-color: rgb(96 139 168 / 0.2);
}

* {
  box-sizing: border-box;
}

body {
  padding: 10px 30px;
}

@supports not (flex-wrap: balance) {
  body::before {
    content: "このブラウザーは flex-wrap: balance に対応していません。";
    background-color: wheat;
    text-align: center;
    padding: 1rem 0;

    z-index: 1;
    position: fixed;
    inset: 40% 0 auto;
  }
}
```

簡潔にするため、残りの CSS は非表示にしています。

```js hidden live-sample___the-balance-keyword
const boxElem = document.querySelector(".box");
const outputElem = document.querySelector("output");
const pCodeElem = document.querySelector("p code");
const reverseInput = document.getElementById("reverse");
const balanceInput = document.getElementById("balance");
const lineCountInput = document.getElementById("line-count");

let wrapValue = "wrap";
let lineCountValue = "3";

function updateCurrentlySet() {
  pCodeElem.textContent = `flex-wrap: ${wrapValue}; flex-line-count: ${lineCountValue};`;
}

function setFlexWrap() {
  wrapValue = "";
  if (reverseInput.checked) {
    wrapValue += "wrap-reverse";
  } else {
    wrapValue += "wrap";
  }

  if (balanceInput.checked) {
    wrapValue += " balance";
  }

  boxElem.style.flexWrap = wrapValue;
  updateCurrentlySet();
}

function setFlexLineCount() {
  lineCountValue = lineCountInput.value;
  boxElem.style.flexLineCount = lineCountValue;
  outputElem.textContent = lineCountValue;
  updateCurrentlySet();
}

reverseInput.addEventListener("change", setFlexWrap);
balanceInput.addEventListener("change", setFlexWrap);
lineCountInput.addEventListener("input", setFlexLineCount);
```

#### 結果

{{EmbedLiveSample("the-balance-keyword", "100%", "400")}}

フォームコントロールの設定を変更して、出力への影響を確認してください。

- `wrap` と `wrap-reverse` を切り替えると、交差軸に沿ったフレックス行の配置方向が変わります。
- `balance` を設定すると、フレックスアイテムが利用可能なフレックス行全体に均等に分散します。
- `flex-line-count` の値を変更すると、アイテムが分散される最小行数が変わります。`balance` にチェックがない場合、`flex-line-count` プロパティもスライダーも効果がありません。
- フレックスアイテムは既定で 4 つのフレックス行に分散されるため、`flex-line-count` を `5` 未満の値に変更しても効果がありません。`5` から `10` の値では、フレックス行が 1 行追加されます。
- フレックスアイテムが 10 個あるため、`flex-line-count` の値が `10` 以上の場合はすべて同じ効果になり、10 個のフレックス行にアイテムが 1 個ずつ配置されます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{CSSXRef("flex-direction")}}
- {{CSSXRef("flex-flow")}} 一括指定
- [フレックスボックスの基本概念](/ja/docs/Web/CSS/Guides/Flexible_box_layout/Basic_concepts)
- [フレックスアイテムの折り返しをマスターする](/ja/docs/Web/CSS/Guides/Flexible_box_layout/Wrapping_items)
- [CSS フレックスボックスレイアウト](/ja/docs/Web/CSS/Guides/Flexible_box_layout)モジュール
