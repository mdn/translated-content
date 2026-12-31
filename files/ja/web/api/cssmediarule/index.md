---
title: CSSMediaRule
slug: Web/API/CSSMediaRule
l10n:
  sourceCommit: 56bbf59f4ea2566d64ad2e5c669a7a597626b7f3
---

{{ APIRef("CSSOM") }}

**`CSSMediaRule`** は、単一の CSS の {{cssxref("@media")}} ルールを表すインターフェイスです。

{{InheritanceDiagram}}

## インスタンスプロパティ

_祖先である {{domxref("CSSConditionRule")}}、{{domxref("CSSGroupingRule")}}、{{domxref("CSSRule")}} から継承したプロパティもあります。_

- {{domxref("CSSMediaRule.media")}} {{ReadOnlyInline}}
  - : スタイル情報の出力先メディアを表す {{domxref("MediaList")}} を返します。

## インスタンスメソッド

_固有のメソッドはありません。祖先である {{domxref("CSSConditionRule")}}、{{domxref("CSSGroupingRule")}}、{{domxref("CSSRule")}} から継承したメソッドがあります。_

## 例

以下の CSS には、単一のスタイルルールを持つメディアクエリーが含まれています。
MDN の[ライブサンプル基盤](/ja/docs/MDN/Writing_guidelines/Page_structures/Live_samples)では、例内のすべての CSS ブロックを `css-output` という id を持つ単一のインラインスタイルに結合します。まず {{domxref("document.getElementById()")}} を使用してそのスタイルシートを取得します。
`myRules[0]` は `CSSMediaRule` オブジェクトを返し、その `mediaText` を取得できます。

```html
<p id="log"></p>
```

```css
@media (width >= 500px) {
  body {
    color: blue;
  }
}
```

```js
const log = document.getElementById("log");
const myRules = document.getElementById("css-output").sheet.cssRules;
const mediaList = myRules[0]; // メディアクエリーを表す CSSMediaRule
log.textContent += ` ${mediaList.media.mediaText}`;
```

{{EmbedLiveSample("Examples", "100%", "50px")}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
