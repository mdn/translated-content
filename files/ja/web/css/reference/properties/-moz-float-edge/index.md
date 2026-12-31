---
title: "`-moz-float-edge` プロパティ (CSS)"
short-title: -moz-float-edge
slug: Web/CSS/Reference/Properties/-moz-float-edge
l10n:
  sourceCommit: 22c0b3059ff71d769af670478cc41605581108d1
---

{{Non-standard_header}}

標準外の **`-moz-float-edge`** [CSS](/ja/docs/Web/CSS) プロパティは、要素の高さと幅のプロパティに、マージン、境界、パディングの太さが含まれるかどうかを指定します。

## 構文

```css
/* キーワード値 */
-moz-float-edge: content-box;
-moz-float-edge: margin-box;

/* グローバル値 */
-moz-float-edge: inherit;
-moz-float-edge: initial;
-moz-float-edge: revert;
-moz-float-edge: revert-layer;
-moz-float-edge: unset;
```

### 値

このプロパティは、次のキーワード値のうち 1 つを指定します。

- `content-box`
  - : 高さと幅のプロパティにはコンテンツが含まれますが、パディング、境界、マージンは含まれません。
- `margin-box`
  - : 高さと幅のプロパティにはコンテンツ、パディング、境界、マージンが含まれます。

## 公式定義

{{CSSInfo}}

## 形式文法

{{CSSSyntaxRaw(`-moz-float-edge = content-box | margin-box`)}}

## 例

### HTML

```html
<div class="box">
  <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
</div>
```

### CSS

```css
.box {
  display: block;
  height: 5px;
  margin: 0.5em auto;
  color: gray;
  -moz-float-edge: margin-box;
  box-sizing: border-box;
}
```

## 結果

{{ EmbedLiveSample('Examples') }}

## 仕様書

どの標準にも含まれていません。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Firefox バグ 432891](https://bugzil.la/432891)
