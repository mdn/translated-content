---
title: "`border` プロパティ"
short-title: border
slug: Web/CSS/Reference/Properties/border
l10n:
  sourceCommit: 3f221b9845703eb21db70cdc321f843d5c1c072b
---

**`border`** は [CSS](/ja/docs/Web/CSS) の[一括指定](/ja/docs/Web/CSS/Guides/Cascade/Shorthand_properties)プロパティで、要素の境界を設定します。これは {{Cssxref("border-width")}}, {{Cssxref("border-style")}}, {{Cssxref("border-color")}} の値を設定します。

{{InteractiveExample("CSS デモ: border")}}

```css interactive-example-choice
border: solid;
```

```css interactive-example-choice
border: dashed red;
```

```css interactive-example-choice
border: 1rem solid;
```

```css interactive-example-choice
border: thick double #32a1ce;
```

```css interactive-example-choice
border: 4mm ridge rgb(211 220 50 / 0.6);
```

```html interactive-example
<section class="default-example" id="default-example">
  <div class="transition-all" id="example-element">
    これは周囲に境界線があるボックスです。
  </div>
</section>
```

```css interactive-example
#example-element {
  background-color: #eeeeee;
  color: darkmagenta;
  padding: 0.75em;
  width: 80%;
  height: 100px;
}
```

## 構成要素のプロパティ

このプロパティは以下の CSS プロパティの一括指定です。

- {{cssxref("border-width")}}
- {{cssxref("border-style")}}
- {{cssxref("border-color")}}

### リセットのみのサブプロパティ

このプロパティは、以下の CSS プロパティを初期値にリセットします。

- {{cssxref("border-image-outset")}}
- {{cssxref("border-image-repeat")}}
- {{cssxref("border-image-slice")}}
- {{cssxref("border-image-source")}}
- {{cssxref("border-image-width")}}

## 構文

```css
/* 種類 */
border: solid;

/* 幅 | 種類 */
border: 2px dotted;

/* 種類 | 色 */
border: outset #ff3333;

/* 幅 | 種類 | 色 */
border: medium dashed green;

/* グローバル値 */
border: inherit;
border: initial;
border: revert;
border: revert-layer;
border: unset;
```

### 値

このプロパティには、以下の値の 1 ～ 3 個を空白区切りで指定します。

- `<line-width>`
  - : 境界線の太さを設定します。指定されなかった場合はデフォルトで `medium` になります。 {{Cssxref("border-width")}} を参照してください。
- {{cssxref("&lt;line-style&gt;")}}
  - : 境界線の種類を設定します。指定されなかった場合はデフォルトで `none` になります。 {{Cssxref("border-style")}} を参照してください。
- {{cssxref("&lt;color&gt;")}}
  - : 境界線の色を設定します。指定されなかった場合はデフォルトで `currentColor` になります。 {{Cssxref("border-color")}} を参照してください。

## 解説

一括指定の `border` プロパティは、要素の境界線の 4 辺すべてに幅、種類、色を設定します。構成要素のプロパティの値を 1 ～ 3 個、順不同で指定します。

省略された部分値は[初期値](/ja/docs/Web/CSS/Guides/Cascade/Property_value_processing#初期値)に設定されます。境界線を表示するには、`<line-style>` の値を指定する必要があります。種類のデフォルト値が `none` だからです。

なお、一括指定の `border` プロパティでは、{{cssxref("border-image")}} のカスタム値は指定できず、初期値の `none` にリセットされます。

`border` による一括指定は、四辺をすべて同じに設定したい場合に特に便利です。しかし、それぞれが異なる場合は、それぞれの辺に異なる値を設定できる個別指定の {{cssxref("border-width")}}、 {{cssxref("border-style")}}、 {{cssxref("border-color")}} プロパティを使用してください。他に、一度に一つの境界線を対象とした、物理的 ({{cssxref("border-top")}} など) や論理的 ({{cssxref("border-block-start")}} など) な境界線プロパティを使用することもできます。

### 境界線と輪郭線

境界線と[輪郭線](/ja/docs/Web/CSS/Reference/Properties/outline)はよく似ています。しかし、輪郭線は以下の点で境界線とは異なります。

- 輪郭線は領域を占有せず、要素のコンテンツの外側に描画されます。
- 輪郭線は普通は矩形ですが、仕様によれば、矩形である必要はありません。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### ピンク色の出っ張った境界の設定

#### HTML

```html-nolint
<div>ここには境界線、輪郭線、ボックスシャドウがあります！すごいと思いませんか？</div>
```

#### CSS

```css
div {
  border: 0.5rem outset pink;
  outline: 0.5rem solid khaki;
  box-shadow: 0 0 0 2rem skyblue;
  border-radius: 12px;
  font: bold 1rem sans-serif;
  margin: 2rem;
  padding: 1rem;
  outline-offset: 0.5rem;
}
```

#### 結果

{{EmbedLiveSample('ピンク色の出っ張った境界の設定')}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{Cssxref("border-width")}}
- {{Cssxref("border-style")}}
- {{Cssxref("border-color")}}
- {{Cssxref("outline")}}
- [背景と境界](/ja/docs/Web/CSS/Guides/Backgrounds_and_borders)
- [CSS の学習: 背景と境界](/ja/docs/Learn_web_development/Core/Styling_basics/Backgrounds_and_borders)
