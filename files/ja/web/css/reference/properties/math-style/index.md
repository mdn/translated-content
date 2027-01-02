---
title: "`math-style` プロパティ"
short-title: math-style
slug: Web/CSS/Reference/Properties/math-style
l10n:
  sourceCommit: 7484d45816002fbf082a59c5d95c38a1eb2b2e4b
---

`math-style` プロパティは、MathML の数式を通常の高さで表示するか、コンパクトな高さで表示するかを示します。

## 構文

```css
/* キーワード値 */
math-style: normal;
math-style: compact;

/* グローバル値 */
math-style: inherit;
math-style: initial;
math-style: revert;
math-style: revert-layer;
math-style: unset;
```

### 値

このプロパティには、次のいずれかのキーワード値を指定します。

- `normal`
  - : 初期値であり、通常のレンダリングを示します。
- `compact`
  - : 子孫の数式のレイアウトの論理高を最小化しようとします。

## 公式定義

{{cssinfo}}

## 形式文法

{{CSSSyntax}}

## 例

### 数式のスタイルを compact に変更

#### HTML

```html
<p>
  通常の高さで表示された
  <math>
    <mrow>
      <munderover>
        <mo>∑</mo>
        <mrow>
          <mi>n</mi>
          <mo>=</mo>
          <mn>1</mn>
        </mrow>
        <mrow>
          <mo>+</mo>
          <mn>∞</mn>
        </mrow>
      </munderover>
    </mrow>
  </math>
  数式と、コンパクトな高さで表示された
  <math class="compact">
    <mrow>
      <munderover>
        <mo>∑</mo>
        <mrow>
          <mi>n</mi>
          <mo>=</mo>
          <mn>1</mn>
        </mrow>
        <mrow>
          <mo>+</mo>
          <mn>∞</mn>
        </mrow>
      </munderover>
    </mrow>
  </math>
  数式。
</p>
```

#### CSS

```css
math {
  math-style: normal;
}
.compact {
  math-style: compact;
}
```

#### 結果

{{EmbedLiveSample("Examples")}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("math-depth")}}
- {{cssxref("font-size")}}
