---
title: "CSSMathMax: CSSMathMax() コンストラクター"
short-title: CSSMathMax()
slug: Web/API/CSSMathMax/CSSMathMax
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSMathMax()`** コンストラクターは、CSS の {{CSSXref("max", "max()")}} 関数を表す新しい {{domxref("CSSMathMax")}} オブジェクトを生成します。

## 構文

```js-nolint
new CSSMathMax(arg1)
new CSSMathMax(arg1, arg2)
new CSSMathMax(arg1, arg2, /* …, */ argN)
```

### 引数

- `arg1`, …, `argN`
  - : 数値または {{domxref("CSSNumericValue")}} オブジェクトのリストです。

### 例外

- `SyntaxError` {{domxref("DOMException")}}
  - : 引数が渡されない場合に発生します。
- {{jsxref("TypeError")}}
  - : 比較用の共通の型を特定できないほど、`arg1`, …, `argN` の型が互換性がない場合に発生します（例えば、{{cssxref("length")}} と {{cssxref("angle")}} を混在させた場合）。

## 例

### 基本的な使い方

以下のコードは、3 つの値から `CSSMathMax` インスタンスを生成し、`operator` プロパティと `values` プロパティを読み戻します。

```js
const max = new CSSMathMax(CSS.px(10), CSS.em(5), CSS.percent(50));

console.log(max.constructor.name); // "CSSMathMax"
console.log(max.operator); // 'max'
console.log(max.values); // CSSNumericArray {0: CSSUnitValue, 1: CSSUnitValue, 2: CSSUnitValue, length: 3}
console.log(max.values[0]); // CSSUnitValue {value: 10, unit: "px"}
```

### 互換性のない型の扱い

値が互換性のある型に解決されない場合、コンストラクターは `TypeError` を発生させます。
以下のコードでは、長さと時間を混在させ、エラーを出力します。

```js
try {
  // 長さ (px) と時間 (s) を混在: 互換性のない型
  new CSSMathMax(CSS.px(10), CSS.s(2));
} catch (e) {
  console.log(e instanceof TypeError); // true
  console.log(e.message);
}
```

### 引数なし

引数なしで呼び出すと、コンストラクターは `SyntaxError` を発生させます。

```js
try {
  new CSSMathMax();
} catch (e) {
  console.log(e instanceof DOMException); // true
  console.log(e.name); // "SyntaxError"
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
