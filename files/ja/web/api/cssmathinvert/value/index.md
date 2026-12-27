---
title: "CSSMathInvert: value プロパティ"
short-title: value
slug: Web/API/CSSMathInvert/value
l10n:
  sourceCommit: 542f8a0bccdf6258fb687ee878b87513e4fd1711
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`value`** は {{domxref("CSSMathInvert")}} インターフェイスの読み取り専用プロパティで、逆数にされる {{domxref("CSSNumericValue")}} を返します。

これはオブジェクトの生成時にコンストラクターへ渡された引数です。

## 値

{{domxref("CSSNumericValue")}} またはその派生型です。

## 例

### 基本的な使い方

以下のコードは、`CSSMathInvert` オブジェクトを生成し、`value` を読み取ります。

```js
const inverted = new CSSMathInvert(CSS.percent(4));

console.log(inverted.value); // CSSUnitValue {value: 4, unit: "percent"}
```

`value` は、コンストラクターの `arg` に渡されたものをそのまま返します。
この場合は `CSS.percent(4)` を渡したため、`value` は {{domxref("CSSUnitValue")}} になります。
`CSS.percent(4).add(CSS.em(2))` などの式を渡すと、`value` は {{domxref("CSSMathSum")}} を返します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSMathNegate.value")}}
