---
title: "CSSRuleList: length プロパティ"
short-title: length
slug: Web/API/CSSRuleList/length
l10n:
  sourceCommit: 53b1989260054e651bcf001bacee9b843b8ca9c8
---

{{ APIRef("CSSOM") }}

**`length`** は {{domxref("CSSRuleList")}} インターフェイスのプロパティで、リスト内の {{domxref("CSSRule")}} オブジェクトの数を返します。

## 値

整数です。

## 例

以下の例では、`myRules` という名前の {{domxref("CSSRuleList")}} 内の項目数をコンソールに出力します。

```js
let myRules = document.styleSheets[0].cssRules;
console.log(myRules.length);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
