---
title: "`outline-width` プロパティ"
short-title: outline-width
slug: Web/CSS/Reference/Properties/outline-width
l10n:
  sourceCommit: 3fb9ea0187429234b47cb0385a9515a69757fe63
---

[CSS](/ja/docs/Web/CSS) の **`outline-width`** プロパティは、要素の輪郭線の太さを設定します。輪郭線とは要素の周りに描かれる線のことで、 {{cssxref("border")}} よりも外側です。

輪郭線の見た目を定義する場合は、たいてい一括指定プロパティの {{cssxref("outline")}} を使用したほうが便利です。

{{InteractiveExample("CSS デモ: outline-width")}}

```css interactive-example-choice
outline-width: 12px;
```

```css interactive-example-choice
outline-width: thin;
```

```css interactive-example-choice
outline-width: medium;
```

```css interactive-example-choice
outline-width: thick;
```

```html interactive-example
<section class="default-example" id="default-example">
  <div class="transition-all" id="example-element">
    これは周囲に輪郭線があるボックスです。
  </div>
</section>
```

```css interactive-example
#example-element {
  outline: 0.75em solid;
  padding: 0.75em;
  width: 80%;
  height: 100px;
}
```

## 構文

```css
/* キーワード値 */
outline-width: thin;
outline-width: medium;
outline-width: thick;

/* <length> 値 */
outline-width: 1px;
outline-width: 0.1em;

/* グローバル値 */
outline-width: inherit;
outline-width: initial;
outline-width: revert;
outline-width: revert-layer;
outline-width: unset;
```

### 値

このプロパティは、1 個の `<line-width>` 値で指定します。

- {{cssxref("&lt;line-width&gt;")}}
  - : 輪郭線の幅を、負でない具体的な {{cssxref("&lt;length&gt;")}} または `thin`、`medium`、`thick` のキーワードで定義します。デフォルト値は `medium` です。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### 要素の輪郭線の幅の設定

#### HTML

```html live-sample___setting_an_elements_outline_width
<span id="thin">thin</span>
<span id="medium">medium</span>
<span id="thick">thick</span>
<span id="twopixels">2px</span>
<span id="oneex">1ex</span>
<span id="em">1.2em</span>
```

#### CSS

```css live-sample___setting_an_elements_outline_width
span {
  outline-style: solid;
  display: inline-block;
  margin: 20px;
}

#thin {
  outline-width: thin;
}

#medium {
  outline-width: medium;
}

#thick {
  outline-width: thick;
}

#twopixels {
  outline-width: 2px;
}

#oneex {
  outline-width: 1ex;
}

#em {
  outline-width: 1.2em;
}
```

#### 結果

{{EmbedLiveSample('Setting_an_elements_outline_width', '100%', '80')}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("outline")}}
- {{cssxref("outline-style")}}
- {{cssxref("outline-color")}}
