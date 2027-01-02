---
title: "CSSMathProduct: values プロパティ"
short-title: values
slug: Web/API/CSSMathProduct/values
l10n:
  sourceCommit: 793b293c6c43b480bf060c2f98ca9240712f461e
---

{{APIRef("CSS Typed Object Model API")}}{{AvailableInWorkers}}

**`values`** は {{domxref("CSSMathProduct")}} インターフェイスの読み取り専用プロパティで、互いに乗算される {{domxref("CSSNumericValue")}} オブジェクトを含む {{domxref("CSSNumericArray")}} を返します。

## 値

{{domxref("CSSNumericArray")}} です。

## 例

### 基本的な使い方

以下のコードは、`CSSMathProduct` オブジェクトを生成し、`values` とその長さを出力します。

```js
const product = new CSSMathProduct(CSS.px(10), CSS.percent(50));

console.log(product.values);
// CSSNumericArray {0: CSSUnitValue, 1: CSSUnitValue, length: 2}
console.log(product.values.length); // 2
```

次に `values` を反復処理し、それぞれの型、値、単位、文字列化されたテキストを出力します。
それぞれは、コンストラクターに渡された {{domxref("CSSNumericValue")}} オブジェクト（または表される乗算／除算の項）と同じ順序で一致します。

```js
for (const value of product.values) {
  console.log(
    `${value.constructor.name}: ${value.value} ${value.unit} (${value})`,
  );
}

// CSSUnitValue: 10 px (10px)
// CSSUnitValue: 50 percent (50%)
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
