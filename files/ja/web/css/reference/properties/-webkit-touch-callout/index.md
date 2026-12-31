---
title: "`-webkit-touch-callout` プロパティ (CSS)"
short-title: -webkit-touch-callout
slug: Web/CSS/Reference/Properties/-webkit-touch-callout
l10n:
  sourceCommit: 22c0b3059ff71d769af670478cc41605581108d1
---

{{Non-standard_header}}

`-webkit-touch-callout` は [CSS](/ja/docs/Web/CSS) のプロパティで、タッチ対象を長押ししたときに表示されるデフォルトのコールアウト表示を制御します。

iOS 上で対象が長押しされたとき、 Safari はそのリンクに関する情報をコールアウトで表示します。このプロパティではそういった挙動を無効にできます。

## 構文

```css
/* キーワード値 */
-webkit-touch-callout: default;
-webkit-touch-callout: none;

/* グローバル値 */
-webkit-touch-callout: initial;
-webkit-touch-callout: inherit;
-webkit-touch-callout: revert;
-webkit-touch-callout: revert-layer;
-webkit-touch-callout: unset;
```

### 値

このプロパティは、次のキーワード値のうち 1 つを指定します。

- `default`
  - : デフォルトのコールアウトが表示されます。
- `none`
  - : コールアウト表示が無効になります。

## 公式定義

{{CSSInfo}}

## 形式文法

{{CSSSyntaxRaw(`-webkit-touch-callout = default | none`)}}

## 例

### タッチ時のコールアウトを無効にする

```css
.example {
  -webkit-touch-callout: none;
}
```

## 仕様書

どの仕様書でも定義されていません。 Apple は [Safari CSS リファレンス](https://developer.apple.com/library/safari/documentation/AppleApplications/Reference/SafariCSSRef/Articles/StandardCSSProperties.html#//apple_ref/doc/uid/TP30001266-_webkit_touch_callout) に説明を載せています。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [WebKit CSS 拡張](/ja/docs/Web/CSS/Reference/Webkit_extensions)
- [Apple の開発者ドキュメントにおける -webkit-touch-callout](https://developer.apple.com/library/archive/documentation/AppleApplications/Reference/SafariCSSRef/Articles/StandardCSSProperties.html#//apple_ref/doc/uid/TP30001266-_webkit_touch_callout)
