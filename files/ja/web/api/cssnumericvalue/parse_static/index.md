---
title: "CSSNumericValue: parse() 静的メソッド"
short-title: parse()
slug: Web/API/CSSNumericValue/parse_static
l10n:
  sourceCommit: 3e9a4ed4d90d0b1793999940290293df7feebba2
---

{{APIRef("CSS Typed Object Model API")}}

**`parse()`** は {{domxref("CSSNumericValue")}} インターフェイスの静的メソッドで、CSS の文字列（`"42px"` や `"calc(50% + 10px)"` など）から `CSSNumericValue` を作成します。

> [!NOTE]
> このメソッドは {{domxref("Window")}} コンテキストでのみ使用でき、{{domxref("Worker")}} や {{domxref("Worklet")}} コンテキストでは使用できません。
> `CSSNumericValue` インターフェイスのほかのすべてのメソッドは、ワーカーやワークレットで使用できます。

## 構文

```js-nolint
CSSNumericValue.parse(cssText)
```

### 引数

- `cssText`
  - : 単一の CSS 数値、パーセント値、寸法（`42px` などの数値と単位）、または `calc()`、`min()`、`max()`、`clamp()` などの数学関数を含む文字列です。

### 返値

{{domxref('CSSNumericValue')}} オブジェクトです。
数値、パーセント値、寸法の場合は {{domxref("CSSUnitValue")}}、数学関数の場合は {{domxref("CSSMathValue")}} サブタイプのいずれかです。

### 例外

- `SyntaxError` {{domxref("DOMException")}}
  - : `cssText` が単一の数値、パーセント値、寸法、数学関数でない場合（`"auto"`、`"10px 20px"`、`"var(--size)"` など）、不明な単位を使用している場合（`"10foo"` など）、または無効な計算を含む場合（`"calc(1px + 1s)"` など）は発生します。

## 解説

文字列はスタイルシート内の値と同じ方法で構文解析されます。
値の前後の空白やコメントは無視され、単位名は大文字・小文字を区別しないため、`" 10PX "` は `"10px"` と同じ結果になります。
単位のない `"7"` などの数値は、単位が `"number"` の `CSSUnitValue` になります。

数学関数もスタイルシート内と同じ方法で簡略化されます。結合できる項は結合されます。
例えば、`"calc(1px + 2px)"` は単一の項 `3px` を持つ {{domxref("CSSMathSum")}} になります。
レイアウトまで結合できない `50%` と `10px` などの項は個別に保持されます。

## 例

### 単一の値を構文解析

数値、パーセント値、寸法は `CSSUnitValue` に構文解析されます。

```js
const length = CSSNumericValue.parse("42.0px");
console.log(length.constructor.name); // "CSSUnitValue"
console.log(length.value); // 42
console.log(length.unit); // "px"

const percentage = CSSNumericValue.parse("50%");
console.log(percentage.unit); // "percent"
```

### 計算式を構文解析

数学関数は、`CSSMathValue` サブタイプの一つに構文解析されます。
結合できる項は結合されるため、`calc(1px + 2px)` は単一の項を持つ和に簡略化されます。

```js
const sum = CSSNumericValue.parse("calc(50% + 10px)");
console.log(sum.constructor.name); // "CSSMathSum"
console.log(sum.toString()); // "calc(50% + 10px)"

const simplified = CSSNumericValue.parse("calc(1px + 2px)");
console.log(simplified.toString()); // "calc(3px)"
```

### 数値ではない文字列を処理

```js
try {
  CSSNumericValue.parse("auto");
} catch (e) {
  console.log(e.name); // "SyntaxError"
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSStyleValue.parse_static", "CSSStyleValue.parse()")}}
- [数値ファクトリー関数](/ja/docs/Web/API/CSS/factory_functions_static)
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
