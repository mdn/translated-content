---
title: "CSSRuleList: item() メソッド"
short-title: item()
slug: Web/API/CSSRuleList/item
l10n:
  sourceCommit: 53b1989260054e651bcf001bacee9b843b8ca9c8
---

{{APIRef("CSSOM")}}

**`item()`** は {{domxref("CSSRuleList")}} インターフェイスのメソッドで、指定された `index` の位置にある {{domxref("CSSRule")}} オブジェクトを返し、指定された `index` が存在しない場合は `null` を返します。

## 構文

```js-nolint
item(index)
```

### 引数

- `index`
  - : 整数です。

### 返値

{{domxref("CSSRule")}} オブジェクトです。

## 例

以下の例では、`myRules` リストに 3 つだけ項目があるものとします。

```js
let myRules = document.styleSheets[0].cssRules;
console.log(myRules.item(0)); // リスト内の最初の CSSRule 項目を出力

// このメソッドを使用して存在しない項目にアクセスすると、undefined の代わりに null を返す
console.log(myRules.item(5)); // null
console.log(myRules[5]); // undefined
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
