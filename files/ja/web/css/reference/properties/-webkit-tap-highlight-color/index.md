---
title: "`-webkit-tap-highlight-color` プロパティ (CSS)"
short-title: -webkit-tap-highlight-color
slug: Web/CSS/Reference/Properties/-webkit-tap-highlight-color
l10n:
  sourceCommit: 6354422058e438a2599e4eab71eaec8eb40850fa
---

{{Non-standard_header}}

**`-webkit-tap-highlight-color`** は CSS の標準外のプロパティで、リンクをタップしている間に表示される強調色を設定します。この強調表示は、ユーザーのタップが正常に認識されたことを示すとともに、どの要素をタップしているかを示します。

## 構文

```css
-webkit-tap-highlight-color: red;
-webkit-tap-highlight-color: transparent; /* 強調をなくす */

/* グローバル値 */
-webkit-tap-highlight-color: inherit;
-webkit-tap-highlight-color: initial;
-webkit-tap-highlight-color: revert;
-webkit-tap-highlight-color: revert-layer;
-webkit-tap-highlight-color: unset;
```

### 値

このプロパティは、次の値で指定します。

- {{Cssxref("&lt;color&gt;")}}
  - : 強調表示の色を定義します。

## 公式定義

{{CSSInfo}}

## 形式文法

{{CSSSyntaxRaw(`-webkit-tap-highlight-color = <color>`)}}

## 仕様書

標準には含まれていません。Apple は [Safari Web Content Guide の説明](https://developer.apple.com/library/archive/documentation/AppleApplications/Reference/SafariWebContent/AdjustingtheTextSize/AdjustingtheTextSize.html#//apple_ref/doc/uid/TP40006510-SW5)を提供しています。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [WebKit CSS 拡張](/ja/docs/Web/CSS/Reference/Webkit_extensions)
- 関連する CSS 擬似クラス:
  - {{cssxref(":hover")}}
  - {{cssxref(":active")}}
  - {{cssxref(":visited")}}
