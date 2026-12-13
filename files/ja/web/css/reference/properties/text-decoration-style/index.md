---
title: "`text-decoration-style` プロパティ"
short-title: text-decoration-style
slug: Web/CSS/Reference/Properties/text-decoration-style
l10n:
  sourceCommit: 7484d45816002fbf082a59c5d95c38a1eb2b2e4b
---

**`text-decoration-style`** は [CSS](/ja/docs/Web/CSS) のプロパティで、 {{ cssxref("text-decoration-line") }} で指定された線の種類を設定します。線の種類はすべての線に適用され `text-decoration-line` で定義された線ごとに異なる種類を定義する方法はありません。

{{InteractiveExample("CSS デモ: text-decoration-style")}}

```css interactive-example-choice
text-decoration-style: solid;
```

```css interactive-example-choice
text-decoration-style: double;
```

```css interactive-example-choice
text-decoration-style: dotted;
```

```css interactive-example-choice
text-decoration-style: dashed;
```

```css interactive-example-choice
text-decoration-style: wavy;
```

```html interactive-example
<section id="default-example">
  <p>
    いつでも正しいことより
    <span class="transition-all" id="example-element">幸せでいたい</span>。
  </p>
</section>
```

```css interactive-example
p {
  font: 1.5em sans-serif;
}

#example-element {
  text-decoration-line: underline;
}
```

指定された装飾が特定の意味を持つ場合（例えば、取り消し線がテキストの削除を示す場合）、 {{ HTMLElement("del") }} や {{ HTMLElement("s") }} などの HTML タグを使用してその意味を示すことが推奨されます。ブラウザーがスタイルを無効にする場合でも、意味は失われません。

線の装飾に関する複数のプロパティを一度に設定するときは、代わりに一括指定の {{cssxref("text-decoration")}} プロパティを使用したほうが便利かもしれません。

## 構文

```css
/* キーワード値 */
text-decoration-style: solid;
text-decoration-style: double;
text-decoration-style: dotted;
text-decoration-style: dashed;
text-decoration-style: wavy;

/* グローバル値 */
text-decoration-style: inherit;
text-decoration-style: initial;
text-decoration-style: revert;
text-decoration-style: revert-layer;
text-decoration-style: unset;
```

### 値

- solid
  - : 単線を描画します。
- double
  - : 二重線を描画します。
- dotted
  - : 点線を描画します。
- dashed
  - : 破線を描画します。
- wavy
  - : 波線を描画します。
- \-moz-none
  - : 線を描画しません。代わりに {{cssxref("text-decoration-line", "text-decoration-line: none")}} を使用してください。

## 公式定義

{{CSSInfo}}

## 形式文法

{{csssyntax}}

## 例

### 波線の下線を設定

次の例は、赤い波線の下線を生成します。

#### HTML

```html
<p class="wavy">このテキストの下に赤い波線があります。</p>
```

#### CSS

```css
.wavy {
  text-decoration-line: underline;
  text-decoration-style: wavy;
  text-decoration-color: red;
}
```

#### 結果

{{EmbedLiveSample('Setting_a_wavy_underline')}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- 複数の行内装飾プロパティを一度に設定するときは、代わりに一括指定の {{cssxref("text-decoration")}} プロパティを使った方が便利かもしれません。
- {{cssxref("text-decoration-line")}}
- {{cssxref("text-decoration-color")}}
- {{cssxref("text-decoration-thickness")}}
- {{cssxref("text-underline-offset")}}
