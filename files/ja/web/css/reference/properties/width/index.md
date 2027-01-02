---
title: "`width` プロパティ"
short-title: width
slug: Web/CSS/Reference/Properties/width
l10n:
  sourceCommit: 06dfc38cc06d4d3ee2cfec09e16cf453e76e4065
---

**`width`** は [CSS](/ja/docs/Web/CSS) のプロパティで、要素の幅を設定します。デフォルトでは、このプロパティは[コンテンツ領域](/ja/docs/Web/CSS/Guides/Box_model/Introduction#コンテンツ領域)の幅を設定しますが、 {{cssxref("box-sizing")}} を `border-box` に設定すると、[境界領域](/ja/docs/Web/CSS/Guides/Box_model/Introduction#境界領域)の幅を設定します。

{{InteractiveExample("CSS デモ: width")}}

```css interactive-example-choice
width: 150px;
```

```css interactive-example-choice
width: 20em;
```

```css interactive-example-choice
width: 75%;
```

```css interactive-example-choice
width: auto;
```

```html interactive-example
<section class="default-example" id="default-example">
  <div class="transition-all" id="example-element">
    これは幅が変更できるボックスです。
  </div>
</section>
```

```css interactive-example
#example-element {
  display: flex;
  flex-direction: column;
  background-color: #5b6dcd;
  height: 80%;
  justify-content: center;
  color: white;
}
```

`width` に指定された値は、その値が {{cssxref("min-width")}} および {{cssxref("max-width")}} で定義された値内にある限り、コンテンツ領域に適用されます。

- `width` の値が `min-width` の値より小さい場合、`min-width` は `width` をオーバーライドします。
- `width` の値が `max-width` の値より大きい場合、`max-width` は `width` をオーバーライドします。

> [!NOTE]
> 幾何プロパティとして、 `width` プロパティは、{{SVGElement("svg")}}、{{SVGElement("rect")}}、{{SVGElement("image")}}、{{SVGElement("foreignObject")}} の各 SVG 要素にも適用されます。 `auto` の値は `<svg>` では `100%` に、その他の要素では `0` に解決され、パーセント値は `<rect>` の場合は SVG ビューポートの高さに対する相対値に解決します。 CSS の `width` プロパティ値は、 SVG 要素に設定された {{SVGAttr("width")}} 属性の値を上書きします。

## 構文

```css
/* <length> 値 */
width: 300px;
width: 25em;

/* <percentage> 値 */
width: 75%;

/* キーワード値 */
width: max-content;
width: min-content;
width: fit-content;
width: auto;
width: stretch;

/* 関数値 */
width: fit-content(20em);
width: anchor-size(width);
width: anchor-size(--my-anchor inline, 120%);
width: calc-size(max-content, size / 2);

/* グローバル値 */
width: inherit;
width: initial;
width: revert;
width: revert-layer;
width: unset;
```

### 値

- {{cssxref("&lt;length&gt;")}}
  - : 距離の値で幅を定義します。
- {{cssxref("&lt;percentage&gt;")}}
  - : 親となる[包含ブロック](/ja/docs/Web/CSS/Guides/Display/Containing_block)の幅に対するパーセント値で定義します。
- `auto`
  - : 指定された要素の幅をブラウザーが計算して決めます。
- {{cssxref("max-content")}}
  - : 本来の望ましい幅です。
- {{cssxref("min-content")}}
  - : 本来の最小の幅です。
- {{cssxref("fit-content")}}
  - : 利用できる空間を使用しますが、 [max-content](/ja/docs/Web/CSS/Reference/Values/max-content) を超えないようにします。すなわち、 `min(max-content, max(min-content, stretch))` です。
- {{cssxref("anchor-size()")}}
  - : アンカー要素の寸法を基準にして幅を設定します。アンカー位置指定要素の `width` を定義する場合、第一引数はデフォルトで関連付けられたアンカーの幅になります。アンカー位置指定要素以外に適用した場合は、幅を代替値に設定します。代替値が定義されていない場合、この宣言は無視されます。
- {{cssxref("calc-size()")}}
  - :幅を変更された内在的な寸法に設定します。
- [`fit-content(<length-percentage>)`](/ja/docs/Web/CSS/Reference/Values/fit-content_function)
  - : 利用可能な空間に対して fit-content 式を使用し、指定された引数に置き換えます。幅は `min(最大寸法, max(最小寸法, <length-percentage>))` という式に従って制限されます。
- `stretch`
  - : 要素の[マージンボックス](/ja/docs/Learn_web_development/Core/Styling_basics/Box_model#ボックスの構成)の幅を、[包含ブロック](/ja/docs/Web/CSS/Guides/Display/Containing_block#包含ブロックの識別)の幅に設定します。マージンボックスが包含ブロック内で利用できる空間をすべて満たそうとするため、 `100%` と似たような動作をしますが、結果として得られるサイズは [box-sizing](/ja/docs/Web/CSS/Reference/Properties/box-sizing) で決定されるボックスではなく、マージンボックスに適用されます。

## アクセシビリティ

ページを拡大してテキストサイズを大きくしたときに、 `width` を設定した要素が切り捨てられたり、他のコンテンツが見えなくなったりしないようにしてください。

- [MDN WCAG の理解、 ガイドライン 1.4 の説明](/ja/docs/Web/Accessibility/Guides/Understanding_WCAG/Perceivable#ガイドライン_1.4_前景と背景の区別を含め、ユーザーがコンテンツを見たり聞いたりしやすくする)
- [Understanding Success Criterion 1.4.4 | W3C Understanding WCAG 2.0](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-scale.html)

## 公式定義

{{CSSInfo}}

## 形式文法

{{csssyntax}}

## 例

### デフォルトの幅

この例では、基本的な使い方とデフォルト値の `auto` を示します。

#### HTML

クラス名を指定した段落を含む 2 つの段落を記載します。

```html
<p>MDN コミュニティは、とても優れたドキュメントを作成しています。</p>
<p class="has-width">
  MDN コミュニティは、とても優れたドキュメントを作成しています。
</p>
```

#### CSS

すべての段落に金色の背景を設定し、2 番目の段落の `width` を明示的に `auto` に設定します。

```css
p {
  background: gold;
}
p.has-width {
  width: auto;
}
```

#### 結果

{{EmbedLiveSample("デフォルトの幅", 600, 100)}}

`width` のデフォルト値は `auto`なので、両方の段落の幅は同じになります。

### 長さの単位を使用

この例では、長さによる幅の値を示します。

#### HTML

テキストを含む 2 個の {{htmlelement("div")}} 要素を記載します。

```html
<div class="px_length">px で幅を指定</div>
<div class="em_length">em で幅を指定</div>
```

#### CSS

`px_length` 要素の幅は `200px`、`em_length` 要素の幅は `20em` に設定します。描画時に 2 つを区別できるよう、両方の要素には異なる {{cssxref("background-color")}}、{{cssxref("color")}}、{{cssxref("border")}} の値も設定します。

```css
.px_length {
  width: 200px;

  background-color: red;
  color: white;
  border: 1px solid black;
}

.em_length {
  width: 20em;

  background-color: white;
  color: red;
  border: 1px solid black;
}
```

#### 結果

{{EmbedLiveSample("長さの単位を使用", 600, 60)}}

`px_length` 要素の幅は常に 200pxです。`em_length` 要素の描画幅はフォントサイズによって変わります。

### パーセント値を使用

この例では、パーセント値の使い方を示します。

#### HTML

テキストを含む 1 個の {{htmlelement("div")}} 要素を記載します。

```html
<div class="percent">パーセント値による幅</div>
```

#### CSS

要素の幅を、親コンテナーの幅の `20%` に設定します。

```css
.percent {
  width: 20%;

  background-color: silver;
  border: 1px solid red;
}
```

#### 結果

{{EmbedLiveSample("パーセント値を使用", 600, 60)}}

### 内在的な寸法を使用

この例では、`max-content` と `min-content` を比較し、`calc-size` を紹介します。

#### HTML

同じ内容の段落を 3 つ記載します。クラス名のみ異なります。

```html-nolint
<p class="max-green">MDN コミュニティは、とても優れたドキュメントを作成しています。</p>
<p class="min-blue">MDN コミュニティは、とても優れたドキュメントを作成しています。</p>
<p class="min-pink">MDN コミュニティは、とても優れたドキュメントを作成しています。</p>
```

#### CSS

1 番目の段落の `width` を `max-content` に、2 番目を `min-content` に、3 番目を `calc-size()` 関数を使用して `min-content` の 2 倍の寸法に設定します。区別できるように、それぞれ異なる {{cssxref("background-color")}} と {{cssxref("border-style")}} を指定します。

```css
p.max-green {
  width: max-content;

  background-color: lightgreen;
  border-style: dotted;
}

p.min-blue {
  width: min-content;

  background-color: lightblue;
  border-style: dashed;
}

p.min-pink {
  width: calc-size(min-content, size * 2);

  background-color: pink;
  border-style: solid;
}
```

```css hidden
@supports not (width: calc-size(min-content, size * 2)) {
  body::before {
    content: "このブラウザーはまだ calc-size() 関数に対応していません。";
    background-color: wheat;
    display: block;
    text-align: center;
    padding: 1rem 0;
  }
}
```

#### 結果

{{EmbedLiveSample("内在的な寸法を使用", 600, 230)}}

`max-content` の例はテキストと同じ幅です。`min-content` の例は最も長い単語と同じ幅です。`calc-size()` の例は `min-content` の 2 倍の幅に設定されています。

### stretch キーワードを使用

この例では、[フレックスボックス](/ja/docs/Web/CSS/Guides/Flexible_box_layout)コンテナー内で `stretch` 値を使用する方法を示します。

#### HTML

親コンテナーと 2 個の子要素を記載します。

```html
<div class="parent">
  <div class="child">テキスト</div>
  <div class="child stretch">stretch</div>
</div>
```

#### CSS

親要素をフレックスコンテナーにするために {{cssxref("display")}} プロパティを使用し、2 番目の子要素の `width` を `stretch` に設定します。

```css
.parent {
  border: solid;
  margin: 1rem;
  display: flex;
}

.child {
  background: #00999999;
  margin: 1rem;
}

.stretch {
  width: stretch;
}
```

```css hidden
@supports not (width: stretch) {
  body::before {
    content: "このブラウザーはまだ stretch 値に対応していません。";
    background-color: wheat;
    display: block;
    text-align: center;
    padding: 1rem 0;
  }
}
```

#### 結果

{{EmbedLiveSample("stretch キーワードを使用", "auto", 100)}}

デフォルトでは、フレックスアイテムは内容と同じ幅になります。`stretch` 値は、要素を利用できる空間の最大幅にし、要素のマージンボックスを包含ブロックの幅に制限します。

### anchor-size() 関数を使用

この例では、アンカー位置指定要素の幅をアンカーの高さの倍数として定義するために `anchor-size()` 関数を使用する方法を示します。

#### HTML

アンカー要素とアンカーを基準に配置する情報ボックス要素の 2 個の {{htmlelement("div")}} 要素を記載します。

```html
<div class="anchor">⚓︎</div>

<div class="infobox">
  <p>情報ボックス。</p>
</div>
```

#### CSS

アンカーとなる `<div>` に {{cssxref("anchor-name")}} を指定してアンカー要素として宣言します。位置指定要素の {{cssxref("position")}} プロパティを `absolute` に設定し、{{cssxref("position-anchor")}} プロパティでアンカー要素に関連付けます。また、アンカーに絶対的な {{cssxref("height")}} と `width` を設定し、アンカー位置指定要素の幅をアンカーの幅に設定するため、`width` プロパティの値として `anchor-size()` 関数を使用します。加えて、情報ボックスの {{cssxref("left")}} の位置を定義するためにも `anchor-size()` 関数を使用し、アンカーと情報ボックスの間隔をアンカーの高さの4分の1にします。

```css hidden
.anchor {
  anchor-name: --my-anchor;
  width: 120px;
  height: 60px;

  font-size: 2rem;
  background-color: lightpink;
  text-align: center;
  align-content: center;
  outline: 1px solid black;
}

.infobox {
  position-anchor: --my-anchor;
  position: absolute;
  position-area: right;
  width: anchor-size(width);

  left: calc(anchor-size(height) / 4);

  align-content: center;
  color: darkblue;
  background-color: azure;
  outline: 1px solid #dddddd;
}
```

```css hidden
body {
  padding: 5em;
}

@supports not (width: anchor-size(width)) {
  body::before {
    content: "このブラウザーは anchor-size() 関数の値に対応していません。";
    background-color: wheat;
    display: block;
    text-align: center;
    padding: 1rem 0;
  }
}
```

#### 結果

{{EmbedLiveSample("anchor-size() 関数を使用", "auto", 200)}}

情報ボックスの幅は、常にアンカー要素の幅と同じであることに注意してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("height")}}
- {{cssxref("box-sizing")}}
- {{cssxref("min-width")}}, {{cssxref("max-width")}}
- {{cssxref("block-size")}}, {{cssxref("inline-size")}}
- SVG の {{SVGAttr("width")}} 属性
- [CSS 基本ボックスモデル入門](/ja/docs/Web/CSS/Guides/Box_model/Introduction)
- [CSS ボックスモデル](/ja/docs/Web/CSS/Guides/Box_model)モジュール
- [CSS アンカー位置指定](/ja/docs/Web/CSS/Guides/Anchor_positioning)モジュール
- [CSS 値と単位](/ja/docs/Web/CSS/Guides/Values_and_units)モジュール
