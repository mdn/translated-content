---
title: "`-webkit-box-reflect` プロパティ (CSS)"
short-title: -webkit-box-reflect
slug: Web/CSS/Reference/Properties/-webkit-box-reflect
l10n:
  sourceCommit: 22c0b3059ff71d769af670478cc41605581108d1
---

{{Non-standard_Header}}

**`-webkit-box-reflect`** は [CSS](/ja/docs/Web/CSS) のプロパティで、要素の内容を特定の方向に反射させることができます。

## 構文

```css
/* 方向の値 */
-webkit-box-reflect: above;
-webkit-box-reflect: below;
-webkit-box-reflect: left;
-webkit-box-reflect: right;

/* オフセット値 */
-webkit-box-reflect: below 10px;

/* マスク値 */
-webkit-box-reflect: below 0 linear-gradient(transparent, white);

/* グローバル値 */
-webkit-box-reflect: inherit;
-webkit-box-reflect: initial;
-webkit-box-reflect: revert;
-webkit-box-reflect: revert-layer;
-webkit-box-reflect: unset;
```

### 値

このプロパティは、以下の値の空白区切りのリストとして指定します。

- `above`, `below`, `right`, `left`
  - : どの方向に反射するかを示すキーワードです。
- {{CSSxRef("&lt;length&gt;")}}
  - : 反射の大きさを示します。
- {{cssxref("image")}}
  - : 反射に適用されるマスクを記述します。

## 公式定義

{{CSSInfo}}

## 形式文法

{{CSSSyntaxRaw(`-webkit-box-reflect = [ above | below | right | left ]? <length>? <image>?`)}}

## 仕様書

標準には含まれていません。反射効果を CSS で実現する標準の方法は、 CSS の {{CSSxRef("element()", "element()")}} 関数を使用することです。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- Apple の[ドキュメント](https://developer.apple.com/library/archive/documentation/AppleApplications/Reference/SafariCSSRef/Articles/StandardCSSProperties.html)
- WebKit の[仕様書](https://webkit.org/blog/182/css-reflections/)
