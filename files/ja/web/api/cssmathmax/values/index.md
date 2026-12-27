---
title: "CSSMathMax: values プロパティ"
short-title: values
slug: Web/API/CSSMathMax/values
l10n:
  sourceCommit: 793b293c6c43b480bf060c2f98ca9240712f461e
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`values`** は {{domxref("CSSMathMax")}} インターフェイスの読み取り専用プロパティで、最大値を求めるために比較される {{domxref("CSSNumericValue")}} オブジェクトを含む {{domxref("CSSNumericArray")}} を返します。

## 値

{{domxref("CSSNumericArray")}} です。

## 例

### 基本的な使い方

以下のコードは、`CSSMathMax` オブジェクトを生成し、`values` とその長さを出力します。

```js
const max = new CSSMathMax(CSS.px(10), CSS.em(5), CSS.percent(50));

console.log(max.values);
// CSSNumericArray {0: CSSUnitValue, 1: CSSUnitValue, 2: CSSUnitValue, length: 3}
console.log(max.values.length); // 3
```

次に `values` を反復処理し、それぞれの型、値、単位、文字列化されたテキストを出力します。
それぞれは、コンストラクターに渡された {{domxref("CSSNumericValue")}} オブジェクト（または表される CSS の {{cssxref("max", "max()")}} 関数のオペランド）と同じ順序で一致します。

```js
for (const value of max.values) {
  console.log(
    `${value.constructor.name}: ${value.value} ${value.unit} (${value})`,
  );
}

// CSSUnitValue: 10 px (10px)
// CSSUnitValue: 5 em (5em)
// CSSUnitValue: 50 percent (50%)
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
