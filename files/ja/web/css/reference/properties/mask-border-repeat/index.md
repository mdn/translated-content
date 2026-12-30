---
title: "`mask-border-repeat` プロパティ"
short-title: mask-border-repeat
slug: Web/CSS/Reference/Properties/mask-border-repeat
l10n:
  sourceCommit: 880c2c4b113c6fe127ca3ae3603a56ef7a2eb9a6
---

**`mask-border-repeat`** は [CSS](/ja/docs/Web/CSS) のプロパティで、[マスク境界画像](/ja/docs/Web/CSS/Reference/Properties/mask-border)の辺と中央部分の変倍およびタイル表示の方法を指定します。

## 構文

```css
/* キーワード値 */
mask-border-repeat: stretch;
mask-border-repeat: repeat;
mask-border-repeat: round;
mask-border-repeat: space;

/* 上下 | 左右 */
mask-border-repeat: round stretch;

/* グローバル値 */
mask-border-repeat: inherit;
mask-border-repeat: initial;
mask-border-repeat: revert;
mask-border-repeat: revert-layer;
mask-border-repeat: unset;
```

`mask-border-repeat` プロパティは、以下の値のリストから 1 つまたは 2 つの値を使用して指定します。

- **1 つ**の値が指定されると、**全 4 辺**に同じ動作が適用されます。
- **2 つ**の値が指定されると、最初の値は**上と下**の辺に、二番目の値は**左と右**の辺に適用されます。

### 値

- `stretch`
  - : ソース画像の辺の領域は、各境界の間の隙間を埋めるように引き伸ばされます。
- `repeat`
  - : ソース画像の辺の領域は、各境界の間の隙間を埋めるようにタイル状に繰り返されます。タイルは適切に収まるように切り取られることがあります。
- `round`
  - : ソース画像の辺の領域は、各境界の間の隙間を埋めるようにタイル状に繰り返されます。タイルは適切に収まるように引き伸ばされることがあります。
- `space`
  - : ソース画像の辺の領域は、各境界の間の隙間を埋めるようにタイル状に繰り返されます。適切に収まるよう、タイル間に余白が配分されます。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### 基本的な使用

このプロパティは、まだどこでも対応されていないようです。このプロパティが対応されるようになれば、境界マスクのスライスが境界の周りでどのように繰り返されるかを定義することができるようになります。 — つまり、ただ繰り返すのか、スライスの全体数が収まるように少しだけ拡大縮小するのか、1 つのスライスが収まるように引き伸ばすのか、ということです。

```css
mask-border-repeat: round;
```

Chromium ベースのブラウザーは、このプロパティの古い版 — `mask-box-image-repeat` — に接頭辞つきで対応しています。

```css
-webkit-mask-box-image-repeat: round;
```

> [!NOTE]
> {{cssxref("mask-border")}} ページでは動作する例を (Chromium で対応している古い接頭辞つきの境界マスクプロパティを使用して) 挙げていますので、効果について分かるでしょう。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("mask-border")}}
- {{cssxref("mask-border-mode")}}
- {{cssxref("mask-border-outset")}}
- {{cssxref("mask-border-source")}}
- {{cssxref("mask-border-width")}}
