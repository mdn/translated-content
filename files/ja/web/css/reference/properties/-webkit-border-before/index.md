---
title: "`-webkit-border-before` プロパティ (CSS)"
short-title: -webkit-border-before
slug: Web/CSS/Reference/Properties/-webkit-border-before
l10n:
  sourceCommit: 6354422058e438a2599e4eab71eaec8eb40850fa
---

{{Non-standard_header}}

**`-webkit-border-before`** は [CSS](/ja/docs/Web/CSS) の[一括指定プロパティ](/ja/docs/Web/CSS/Guides/Cascade/Shorthand_properties)で、個々の論理ブロックの境界の先頭側のプロパティ値をスタイルシートの一箇所で設定します。

## 構成要素のプロパティ

このプロパティは、以下の CSS プロパティの一括指定です。

- {{cssxref("-webkit-border-before-color")}}
- {{cssxref("-webkit-border-before-style")}}
- {{cssxref("-webkit-border-before-width")}}

## 構文

```css
/* border の値 */
-webkit-border-before: 1px;
-webkit-border-before: 2px dotted;
-webkit-border-before: medium dashed blue;

/* グローバル値 */
-webkit-border-before: inherit;
-webkit-border-before: initial;
-webkit-border-before: revert;
-webkit-border-before: revert-layer;
-webkit-border-before: unset;
```

### 値

このプロパティは、以下の値を空白区切りで 1 つから 3 つ指定します。

- `<'border-width'>`
  - : See {{cssxref("border-width")}}
- `<'border-style'>`
  - : See {{cssxref("border-style")}}
- `<'color'>`
  - : See {{cssxref("color")}}

## 説明

`-webkit-border-before` プロパティは、その要素の書字方向やテキストの向きに応じて、物理的な境界に対応付けられます。これは {{cssxref("border-top")}}, {{cssxref("border-right")}}, {{cssxref("border-bottom")}}, {{cssxref("border-left")}} の各プロパティに、 {{cssxref("writing-mode")}}, {{cssxref("direction")}}, {{cssxref("text-orientation")}} で定義された値に基づいて対応付けられます。

これは要素の他の境界を定義する {{cssxref("-webkit-border-after")}}, {{cssxref("-webkit-border-start")}}, {{cssxref("-webkit-border-end")}} に関連しています。

このプロパティは {{cssxref("border-block-start")}} として標準化過程にあります。

## 公式定義

{{CSSInfo}}

## 形式文法

{{CSSSyntaxRaw(`-webkit-border-before = <'border-width'> || <'border-style'> || <color>`)}}

## 例

### 縦書きテキストに境界を適用

#### HTML

```html
<div>
  <p class="exampleText">Example text</p>
</div>
```

#### CSS

```css
div {
  background-color: yellow;
  width: 120px;
  height: 120px;
}

.exampleText {
  writing-mode: vertical-rl;
  -webkit-border-before: 5px dashed blue;
}
```

#### 結果

{{EmbedLiveSample("Applying_a_border_with_vertical_text", 140, 140)}}

## 仕様書

標準には含まれていませんが、標準化過程にある {{cssxref("border-block-start")}} プロパティに関連しています。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("border-block-start")}}
- 対応付けられる物理的プロパティ: {{cssxref("border-top")}}, {{cssxref("border-right")}}, {{cssxref("border-bottom")}}, {{cssxref("border-left")}}
- {{cssxref("writing-mode")}}, {{cssxref("direction")}}, {{cssxref("text-orientation")}}
