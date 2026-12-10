---
title: "`scrollbar-width` プロパティ"
short-title: scrollbar-width
slug: Web/CSS/Reference/Properties/scrollbar-width
l10n:
  sourceCommit: 7484d45816002fbf082a59c5d95c38a1eb2b2e4b
---

**`scrollbar-width`** プロパティは、要素のスクロールバーが表示されるときの太さを指定します。

`scrollbar-width` の目的は、ページまたは要素上でスクロールバーが占める空間を最適化することです。スクロールバーの見栄えとは無関係です。 `scrollbar-width` の定義済みキーワード値は、通常のスクロールバーをレンダリングすべきか、小さいスクロールバーをレンダリングすべきかをユーザーエージェントに示します。スクロールバーを非表示にすると[アクセシビリティ](#アクセシビリティ)に悪影響を与えるため、 `none` の使用は避けてください。

> [!NOTE]
> プログラムによってのみスクロール可能であり、ユーザーの直接の操作ではスクロールできない要素には、 `scrollbar-width: none` ではなく、値 `hidden` を指定した {{cssxref("overflow")}} プロパティを使用してください。

> [!NOTE]
> `scrollbar-width` の計算値が `auto` 以外の場合、その要素ではブラウザーは標準外の {{cssxref("::-webkit-scrollbar")}} 擬似要素群を無視します。
> {{cssxref("scrollbar-color")}} とは異なり、`scrollbar-width` は継承されないため、祖先要素の値は子孫要素に影響しません。
> 要素に `scrollbar-width: auto` を設定すると、その要素の `::-webkit-scrollbar-*` のスタイルが復元されます。
> 詳しくは[スクロールバースタイルに代替設定を追加](/ja/docs/Web/CSS/Reference/Selectors/::-webkit-scrollbar#スクロールバースタイルに代替設定を追加)を参照してください。

## 構文

```css
/* キーワード値 */
scrollbar-width: auto;
scrollbar-width: thin;
scrollbar-width: none;

/* グローバル値 */
scrollbar-width: inherit;
scrollbar-width: initial;
scrollbar-width: revert;
scrollbar-width: revert-layer;
scrollbar-width: unset;
```

### 値

- `auto`
  - : プラットフォームのデフォルトのスクロールバーの幅です。
- `thin`
  - : プラットフォームが提供している細いスクロールバー、またはプラットフォームのデフォルトのスクロールバーよりも細いスクロールバーです。
- `none`
  - : スクロールバーが表示されませんが、要素はスクロール可能です。

> [!NOTE]
> ユーザーエージェントは、ビューポートのルート要素に何らかの `scrollbar-width` の値を設定する必要があります。

## アクセシビリティ

このプロパティは注意して使用してください。 — `scrollbar-width` を `thin` または `none` に設定すると、作者が別なスクロールの仕組みを提供していない限り、スクロールすることが困難または不可能になります。そのようなコンテンツはスワイプのジェスチャーやマウスホイールでスクロールできるものの、端末によっては代替スクロール手段がないことがあります。

WCAG 基準 2.1.1 (キーボード) は、長らく基本的なキーボードのアクセシビリティを勧告してきており、これはコンテンツ領域のスクロールも含みます。また、 WCAG 2.1 で導入された基準 2.5.5 (対象の寸法) では、タッチ対象の幅と高さを 44px 以上にすることを推奨しています （ただし、この問題は高解像度の画面ではさらに複雑になるため、十分なテストが必要です）。

- [MDN WCAG の理解、ガイドライン 2.1 の説明](/ja/docs/Web/Accessibility/Guides/Understanding_WCAG/Operable#ガイドライン_2.1_—_キーボードアクセス可能_キーボードから全ての機能を利用可能にする)
- [MDN WCAG の理解、ガイドライン 2.5 の説明](/ja/docs/Web/Accessibility/Guides/Understanding_WCAG/Operable#ガイドライン_2.5_—_入力様式_キーボードを超えた様々な入力を通して機能をユーザーが操作しやすくする)
- [Understanding Success Criterion 2.1.1 | W3C Understanding WCAG 2.1](https://www.w3.org/WAI/WCAG21/Understanding/keyboard)
- [Understanding Success Criterion 2.5.5 | W3C Understanding WCAG 2.1](https://www.w3.org/WAI/WCAG21/Understanding/target-size.html)

## 公式定義

{{CSSInfo}}

## 形式文法

{{CSSSyntax}}

## 例

### オーバーフローのスクロールバーの大きさを調整

#### HTML

```html
<div class="scroller">
  Veggies es bonus vobis, proinde vos postulo essum magis kohlrabi welsh onion
  daikon amaranth tatsoi tomatillo melon azuki bean garlic. Gumbo beet greens
  corn soko endive gumbo gourd. Parsley shallot courgette tatsoi pea sprouts
  fava bean collard greens dandelion okra wakame tomato. Dandelion cucumber
  earthnut pea peanut soko zucchini.
</div>
```

#### CSS

```css
.scroller {
  width: 300px;
  height: 100px;
  overflow-y: scroll;
  scrollbar-width: thin;
}
```

#### 結果

{{EmbedLiveSample("Sizing_overflow_scrollbars")}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [CSS オーバーフロー](/ja/docs/Web/CSS/Guides/Overflow)モジュール
- [CSS スクロールバースタイル設定](/ja/docs/Web/CSS/Guides/Scrollbars_styling)モジュール
- {{CSSxRef("overflow")}}
- {{CSSxRef("scrollbar-gutter")}}
- {{CSSxRef("scrollbar-color")}}
