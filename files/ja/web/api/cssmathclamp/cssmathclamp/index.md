---
title: "CSSMathClamp: CSSMathClamp() コンストラクター"
short-title: CSSMathClamp()
slug: Web/API/CSSMathClamp/CSSMathClamp
l10n:
  sourceCommit: ca4b3f28ed0e1ae9817e84a2eab11c2184a0603b
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSMathClamp()`** コンストラクターは、CSS の {{CSSXref("clamp", "clamp()")}} 関数を表す新しい {{domxref("CSSMathClamp")}} オブジェクトを生成します。

## 構文

```js-nolint
new CSSMathClamp(lower, value, upper)
```

### 引数

- `lower`
  - : 最小値を表す数値または {{domxref("CSSNumericValue")}} です。
- `value`
  - : 推奨値を表す数値または {{domxref("CSSNumericValue")}} です。
- `upper`
  - : 最大値を表す数値または {{domxref("CSSNumericValue")}} です。

### 例外

- {{jsxref("TypeError")}}
  - : 引数の単位型が競合する場合に発生します。
    例えば、長さの値と時間の値を混在させた場合です。

## 例

### 基本的な使い方

以下のコードは、3 つの長さから `CSSMathClamp` インスタンスを生成し、`lower`、`value`、`upper` プロパティを読み戻します。

```js
const clamp = new CSSMathClamp(CSS.px(10), CSS.percent(50), CSS.px(500));

console.log(clamp.constructor.name); // "CSSMathClamp"
console.log(clamp.lower); // CSSUnitValue {value: 10, unit: "px"}
console.log(clamp.value); // CSSUnitValue {value: 50, unit: "percent"}
console.log(clamp.upper); // CSSUnitValue {value: 500, unit: "px"}
```

### 互換性のない型の扱い

3 つの引数が互換性のある型に解決されない場合、コンストラクターは `TypeError` を発生させます。
以下のコードでは、長さと時間を混在させ、エラーを出力します。

```js
try {
  // 長さ (px) と時間 (s) を混在: 互換性のない型
  new CSSMathClamp(CSS.px(10), CSS.s(2), CSS.px(500));
} catch (e) {
  console.log(e instanceof TypeError); // true
  console.log(e.message);
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
