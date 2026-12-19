---
title: "`<line-style>` データ型"
short-title: <line-style>
slug: Web/CSS/Reference/Values/line-style
l10n:
  sourceCommit: e9c03ba87f9ff4123150d8f7dc457bd546bdab83
---

**`<line-style>`** {{glossary("enumerated", "列挙値")}}型は、線のスタイルまたは線がないことを定義するキーワード値を表します。これらの値は、[境界](/ja/docs/Web/CSS/Guides/Backgrounds_and_borders)および[隙間装飾](/ja/docs/Web/CSS/Guides/Gaps)の以下の個別指定プロパティと一括指定プロパティで使用されます。

- {{cssxref("border")}}, {{cssxref("border-style")}}
- {{cssxref("border-block")}}, {{cssxref("border-block-style")}}
- {{cssxref("border-block-end")}}, {{cssxref("border-block-end-style")}}
- {{cssxref("border-block-start")}}, {{cssxref("border-block-start-style")}}
- {{cssxref("border-bottom")}}, {{cssxref("border-bottom-style")}}
- {{cssxref("border-inline")}}, {{cssxref("border-inline-style")}}
- {{cssxref("border-inline-end")}}, {{cssxref("border-inline-end-style")}}
- {{cssxref("border-inline-start")}}, {{cssxref("border-inline-start-style")}}
- {{cssxref("border-left")}}, {{cssxref("border-left-style")}}
- {{cssxref("border-right")}}, {{cssxref("border-right-style")}}
- {{cssxref("border-top")}}, {{cssxref("border-top-style")}}
- {{cssxref("column-rule")}}, {{cssxref("column-rule-style")}}
- {{cssxref("row-rule")}}, {{cssxref("row-rule-style")}}

## 構文

### 値

`<line-style>` 列挙型は、以下に挙げた値のうちの一つを使用して指定します。

- `none`
  - : 線を表示しません。幅の値を指定しても、線幅の[使用値](/ja/docs/Web/CSS/Guides/Cascade/Property_value_processing#使用値)は `0` です。表のセルと境界線が折りたたまれている場合、`none` の優先順位が最も低くなります。他にも競合する境界線が設定されている場合は、それが表示されます。`none` 値は `hidden` に似ています。
- `hidden`
  - : 線を表示しません。幅の値を指定しても、線幅の[使用値](/ja/docs/Web/CSS/Guides/Cascade/Property_value_processing#使用値)は `0` です。表のセルと境界線が折りたたまれている場合、`hidden` の優先順位が最も高くなります。他にも競合する境界線が設定されている場合、その境界線は表示されません。`hidden` 値は `none` に似ていますが、輪郭線スタイルには使用できません。
- `dotted`
  - : 連続した丸い点を表示します。ドットの半径は、線の幅の計算値の半分です。ドットの間隔は仕様では定義されておらず、実装によって異なります。
- `dashed`
  - : 一連の短く角ばったダッシュまたは線分を表示します。線分の正確なサイズと長さは仕様では定義されておらず、実装によって異なります。
- `solid`
  - : 単一のまっすぐな実線を表示します。
- `double`
  - : 2 本の直線を間隔を空けて表示します。線の長さは、線の幅で定義するピクセルサイズまで追加されます。
- `groove`
  - : 彫られたように見える境界線を表示します。この値は `ridge` の反対です。
- `ridge`
  - : 押し出された外観の境界を表示します。この値は `groove` の反対です。
- `inset`
  - : 要素が埋め込まれたように現れる境界線を表示します。この値は `outset` の反対です。表セルの枠線に適用され、 {{cssxref("border-collapse")}} が `collapsed` に設定されている場合、この値は `groove` のように動作します。
- `outset`
  - : 要素がエンボス加工されて現れるように境界線を表示します。この値は `inset` の反対です。 {{cssxref("border-collapse")}} を `collapsed` に設定した表セルに適用すると、この値は `ridge` のように動作します。

> [!NOTE]
> `<outline-style>` は {{cssxref("outline")}} および {{cssxref("outline-style")}} プロパティの値の型として使用されます。`<line-style>` と似ていますが、`hidden` に対応しておらず、`auto` 値を含みます。`auto` を指定すると、ユーザーエージェントが定義した `<line-style>` 値が使用されます。

## 形式文法

{{CSSSyntaxRaw(`<line-style> = none | hidden | dotted | dashed | solid | double | groove | ridge | inset | outset`)}}

## 例

1 つ目の例は `<line-style>` キーワードの値をすべて示しています。 2 つ目の例は、いくつかの線スタイル設定が予期しない方法で表示されることを示しています。

### 線スタイルの定義

この例では、すべての `<line-style>` 値を CSS の {{cssxref("border-style")}} と {{cssxref("column-rule-style")}} プロパティの値として表示します。

#### HTML

この例では複数の {{HTMLElement( "div" )}} 要素を使用しており、クラスごとに `<line-style>` 値を表しています。

```html
<div class="{line-style}">
  <p>{line-style}</p>
  <p>a b c d e f g h i j k l m n o p q r s t u v w x y z</p>
</div>
```

```html hidden
<div class="none">
  <p>none</p>
  <p>a b c d e f g h i j k l m n o p q r s t u v w x y z</p>
</div>
<div class="hidden">
  <p>hidden</p>
  <p>a b c d e f g h i j k l m n o p q r s t u v w x y z</p>
</div>
<div class="dotted">
  <p>dotted</p>
  <p>a b c d e f g h i j k l m n o p q r s t u v w x y z</p>
</div>
<div class="dashed">
  <p>dashed</p>
  <p>a b c d e f g h i j k l m n o p q r s t u v w x y z</p>
</div>
<div class="solid">
  <p>solid</p>
  <p>a b c d e f g h i j k l m n o p q r s t u v w x y z</p>
</div>
<div class="double">
  <p>double</p>
  <p>a b c d e f g h i j k l m n o p q r s t u v w x y z</p>
</div>
<div class="groove">
  <p>groove</p>
  <p>a b c d e f g h i j k l m n o p q r s t u v w x y z</p>
</div>
<div class="ridge">
  <p>ridge</p>
  <p>a b c d e f g h i j k l m n o p q r s t u v w x y z</p>
</div>
<div class="inset">
  <p>inset</p>
  <p>a b c d e f g h i j k l m n o p q r s t u v w x y z</p>
</div>
<div class="outset">
  <p>outset</p>
  <p>a b c d e f g h i j k l m n o p q r s t u v w x y z</p>
</div>
```

#### CSS

この例の CSS では、すべての `<p>` 要素の境界線と段間罫の幅を `7px` とし、スタイル値を `double` と定義しています。各段落に対して、 `border-style` と `column-rule-style` プロパティに様々な `<line-style>` 値を指定することで、その `double` 値が上書きされます。

```css hidden
div {
  display: flex;
  gap: 1em;
  list-style: none;
  align-items: center;
}
div:first-of-type {
  display: none;
}

p:first-of-type {
  text-align: center;
  line-height: 5em;
}
p {
  width: 10em;
  height: 5em;
  background-color: palegoldenrod;
}
```

```css
p {
  padding: 5px;
  border: double 7px #bada55;
}
p + p {
  columns: 3;
  column-gap: 20px;
  column-rule: double 7px;
  border-color: black;
}
.none p {
  border-style: none;
  column-rule-style: none;
}
.hidden p {
  border-style: hidden;
  column-rule-style: hidden;
}
.dotted p {
  border-style: dotted;
  column-rule-style: dotted;
}
.dashed p {
  border-style: dashed;
  column-rule-style: dashed;
}
.solid p {
  border-style: solid;
  column-rule-style: solid;
}
.double p {
  border-style: double;
  column-rule-style: double;
}
.groove p {
  border-style: groove;
  column-rule-style: groove;
}
.ridge p {
  border-style: ridge;
  column-rule-style: ridge;
}
.inset p {
  border-style: inset;
  column-rule-style: inset;
}
.outset p {
  border-style: outset;
  column-rule-style: outset;
}
```

#### 結果

{{EmbedLiveSample("Defining_line_styles", "500", "800")}}

黒枠は常に黒とは限らないことに注意してください。

### 線のスタイルと色の定義

この例では線のスタイルと色の指定について説明します。 `<line-style>` キーワードの値によっては、線の色が期待したものと異なる場合があります。 `groove`、`ridge`、`inset`、`outset` スタイルに要求される「3D」効果を生むために、これらの値を黒または白で表示するときにはユーザーエージェントが他の色の線の組み合わせとは異なる色の計算を使用します。

#### CSS

それぞれの `<div>` の 4 辺には異なる `<line-style>` 値があり、それぞれのリストアイテムは異なる {{cssxref("color_value", "&lt;color>")}} 値になっています。宣言された CSS をインラインで表示するために、[生成コンテンツ](/ja/docs/Web/CSS/Reference/Properties/content)を使用しています。

```css hidden live-sample___line_style_colors
body {
  display: flex;
  flex-wrap: wrap;
  gap: 1em;
  text-transform: uppercase;
  font-family: monospace;
}
```

```css live-sample___line_style_colors
div {
  border-width: 10px;
  border-style: inset groove ridge outset;
  padding: 5px;
}
```

#### JavaScript

この JavaScript は、それぞれの {{HTMLElement( "div" )}} 要素に異なる `border-color` を設定して動的に作成します。

```js live-sample___line_style_colors
// prettier-ignore
const colors = [
  "#000000", "#000001", "#ffffff",
  "#ff00ff", "#ffff00", "#00ffff",
  "#cc33cc", "#cccc33", "#33cccc",
  "#ff0000", "#00ff00", "#0000ff",
  "#cc3333", "#33cc33", "#3333cc",
  "#993333", "#339933", "#333399",
];

for (const c of colors) {
  const div = document.createElement("div");
  div.style.borderColor = c;
  div.textContent = c;
  document.body.appendChild(div);
}
```

#### 結果

{{EmbedLiveSample("line_style_colors", "500", "200")}}

黒に近い `#000001` の色は実際の黒とは異なる場合があり、明るい色を使用すると辺の明暗のコントラストがより目立つことに注意してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("line-width")}} データ型
- [CSS 背景と境界](/ja/docs/Web/CSS/Guides/Backgrounds_and_borders)モジュール
- [CSS 基本ユーザーインターフェイス](/ja/docs/Web/CSS/Guides/Basic_user_interface)モジュール
- [CSS 隙間](/ja/docs/Web/CSS/Guides/Gaps)モジュール
- [CSS 段組みレイアウト](/ja/docs/Web/CSS/Guides/Multicol_layout)モジュール
