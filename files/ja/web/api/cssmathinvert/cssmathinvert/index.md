---
title: "CSSMathInvert: CSSMathInvert() コンストラクター"
short-title: CSSMathInvert()
slug: Web/API/CSSMathInvert/CSSMathInvert
l10n:
  sourceCommit: 3e9a4ed4d90d0b1793999940290293df7feebba2
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSMathInvert()`** コンストラクターは、{{domxref("CSSNumericValue")}} の逆数を表す新しい {{domxref("CSSMathInvert")}} オブジェクトを生成します。

## 構文

```js-nolint
new CSSMathInvert(arg)
```

### 引数

- `arg`
  - : 逆数にする値を表す数値または {{domxref("CSSNumericValue")}} です。

### 例外

なし。

## 例

### 基本的な使い方

以下のコードは、パーセント値から `CSSMathInvert` オブジェクトを生成し、コンストラクター名、`value`、オブジェクトのシリアライズ（{{domxref("CSSStyleValue/toString", "toString()")}}）を出力します。

```js
const inverted = new CSSMathInvert(CSS.percent(4));

console.log(inverted.constructor.name); // "CSSMathInvert"
console.log(inverted.value); // CSSUnitValue {value: 4, unit: "percent"}
console.log(inverted.toString()); // "calc(1 / 4%)"
```

単位のない数値を `arg` に渡すと、単位が `"number"` の {{domxref("CSSUnitValue")}} に変換されることに注意してください。

```js
const invertedNumber = new CSSMathInvert(4);

console.log(invertedNumber.value); // CSSUnitValue {value: 4, unit: "number"}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
