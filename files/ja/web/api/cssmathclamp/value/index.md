---
title: "CSSMathClamp: value プロパティ"
short-title: value
slug: Web/API/CSSMathClamp/value
l10n:
  sourceCommit: dd7010ad7ca5647b43f68b66578835b974bf4e70
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`value`** は {{domxref("CSSMathClamp")}} インターフェイスの読み取り専用プロパティで、推奨値を表す {{domxref("CSSNumericValue")}} インスタンスを返します。

## 値

{{domxref("CSSNumericValue")}} です。

## 例

### 基本的な使い方

以下のコードは、`CSSMathClamp` オブジェクトを生成し、`value` を読み取ります。

```js
const clamp = new CSSMathClamp(CSS.px(10), CSS.percent(50), CSS.px(500));

console.log(clamp.value); // CSSUnitValue {value: 50, unit: "percent"}
console.log(clamp.value.value); // 50
console.log(clamp.value.unit); // "percent"
```

`value` はコンストラクターに渡された {{domxref("CSSNumericValue")}} をそのまま返します。ここでは `CSS.percent(50)` が `CSSUnitValue` であるため、{{domxref("CSSUnitValue")}} です。
`CSS.percent(50).add(CSS.em(2))` ({{domxref("CSSMathSum")}}) など、より複雑な式を渡すと、代わりにその `CSSMathSum` が `value` から返されます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSMathClamp.lower")}}
- {{domxref("CSSMathClamp.upper")}}
