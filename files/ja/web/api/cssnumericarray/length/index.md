---
title: "CSSNumericArray: length プロパティ"
short-title: length
slug: Web/API/CSSNumericArray/length
l10n:
  sourceCommit: e03cdadd99259770aefef875de5a988aeda6aff0
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`length`** は {{domxref("CSSNumericArray")}} インターフェイスの読み取り専用プロパティで、オブジェクト内の項目数を返します。

## 値

整数です。

## 例

### 基本的な使い方

この例では、{{domxref("CSSMathSum")}} の `values` プロパティが返す {{domxref("CSSNumericArray")}} の `length` を読み取ります。

```js
const sum = new CSSMathSum(CSS.px(10), CSS.em(5), CSS.percent(50));

console.log(sum.values.length); // 3
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSNumericArray.entries()")}}
- {{domxref("CSSNumericArray.forEach()")}}
- {{domxref("CSSNumericArray.keys()")}}
- {{domxref("CSSNumericArray.values()")}}
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
- [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API)
