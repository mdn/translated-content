---
title: "CSSMathClamp: upper プロパティ"
short-title: upper
slug: Web/API/CSSMathClamp/upper
l10n:
  sourceCommit: dd7010ad7ca5647b43f68b66578835b974bf4e70
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`upper`** は {{domxref("CSSMathClamp")}} インターフェイスの読み取り専用プロパティで、最大値を表す {{domxref("CSSNumericValue")}} オブジェクトを返します。

## 値

{{domxref("CSSNumericValue")}} です。

## 例

### 基本的な使い方

以下のコードは、`CSSMathClamp` オブジェクトを生成し、`upper` の値を読み取ります。

```js
const clamp = new CSSMathClamp(CSS.px(10), CSS.percent(50), CSS.px(500));

console.log(clamp.upper); // CSSUnitValue {value: 500, unit: "px"}
console.log(clamp.upper.value); // 500
console.log(clamp.upper.unit); // "px"
```

`upper` はコンストラクターに渡された {{domxref("CSSNumericValue")}} をそのまま返します。ここでは `CSS.px(500)` が `CSSUnitValue` であるため、{{domxref("CSSUnitValue")}} です。
`CSS.px(500).add(CSS.em(2))` ({{domxref("CSSMathSum")}}) など、より複雑な式を渡すと、代わりにその `CSSMathSum` が `upper` から返されます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSMathClamp.lower")}}
- {{domxref("CSSMathClamp.value")}}
