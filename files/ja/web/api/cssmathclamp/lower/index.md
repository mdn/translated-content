---
title: "CSSMathClamp: lower プロパティ"
short-title: lower
slug: Web/API/CSSMathClamp/lower
l10n:
  sourceCommit: dd7010ad7ca5647b43f68b66578835b974bf4e70
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`lower`** は {{domxref("CSSMathClamp")}} インターフェイスの読み取り専用プロパティで、最小値を表す {{domxref("CSSNumericValue")}} オブジェクトを返します。

## 値

{{domxref("CSSNumericValue")}} です。

## 例

### 基本的な使い方

以下のコードは、`CSSMathClamp` オブジェクトを生成し、`lower` の値を読み取ります。

```js
const clamp = new CSSMathClamp(CSS.px(10), CSS.percent(50), CSS.px(500));

console.log(clamp.lower); // CSSUnitValue {value: 10, unit: "px"}
console.log(clamp.lower.value); // 10
console.log(clamp.lower.unit); // "px"
```

`lower` はコンストラクターに渡された {{domxref("CSSNumericValue")}} をそのまま返します。ここでは `CSS.px(10)` が `CSSUnitValue` であるため、{{domxref("CSSUnitValue")}} です。
`CSS.px(10).add(CSS.em(2))`（{{domxref("CSSMathSum")}}）など、より複雑な式を渡すと、代わりにその `CSSMathSum` が `lower` から返されます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSMathClamp.value")}}
- {{domxref("CSSMathClamp.upper")}}
