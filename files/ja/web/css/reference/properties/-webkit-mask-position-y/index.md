---
title: "`-webkit-mask-position-y` プロパティ (CSS)"
short-title: -webkit-mask-position-y
slug: Web/CSS/Reference/Properties/-webkit-mask-position-y
l10n:
  sourceCommit: 22c0b3059ff71d769af670478cc41605581108d1
---

{{Non-standard_header}}

`-webkit-mask-position-y` は CSS のプロパティで、マスク画像の初期の垂直方向の位置を設定します。

## 構文

```css
/* キーワード値 */
-webkit-mask-position-y: top;
-webkit-mask-position-y: center;
-webkit-mask-position-y: bottom;

/* <percentage> 値 */
-webkit-mask-position-y: 100%;
-webkit-mask-position-y: -50%;

/* <length> 値 */
-webkit-mask-position-y: 50px;
-webkit-mask-position-y: -1cm;

/* 複数の値 */
-webkit-mask-position-y:
  50px,
  25%,
  -3em;

/* グローバル値 */
-webkit-mask-position-y: inherit;
-webkit-mask-position-y: initial;
-webkit-mask-position-y: revert;
-webkit-mask-position-y: revert-layer;
-webkit-mask-position-y: unset;
```

### 値

このプロパティは、1 つ以上の値をカンマ区切りで指定します。

- `<length-percentage>`
  - : ボックスの上パディングの辺から見た画像の上端の位置を示す長さです。パーセント値の場合は、ボックスのパディング領域の垂直方向の寸法に対して計算されます。 `0%` という値は、画像の上端がボックスの上パディングの辺と一致していることを意味し、`100%` という値は、画像の下端がボックスの下パディングの辺と一致していることを意味します。
- `top`
  - : `0%` と同等です。
- `bottom`
  - : `100%` と同等です。
- `center`
  - : `50%` と同等です。

## 公式定義

{{CSSInfo}}

## 形式文法

{{CSSSyntaxRaw(`-webkit-mask-position-y = [ <length-percentage> | top | center | bottom ]#`)}}

## 例

### マスク画像の垂直方向の位置指定

```css
.exampleOne {
  -webkit-mask-image: url("mask.png");
  -webkit-mask-position-y: bottom;
}

.exampleTwo {
  -webkit-mask-image: url("mask.png");
  -webkit-mask-position-y: 25%;
}
```

## 仕様書

標準には含まれていません。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("mask-position", "-webkit-mask-position")}}
- {{cssxref("-webkit-mask-position-x")}}
- {{cssxref("mask-origin", "-webkit-mask-origin")}}
