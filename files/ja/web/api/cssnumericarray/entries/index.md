---
title: "CSSNumericArray: entries() メソッド"
short-title: entries()
slug: Web/API/CSSNumericArray/entries
l10n:
  sourceCommit: b9426971d8a2176ad015a0fd01df59ec79760898
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`entries()`** は {{domxref("CSSNumericArray")}} インターフェイスのメソッドで、オブジェクト内の各項目について `[index, value]` のペアを返す新しい配列イテレーターを返します。

## 構文

```js-nolint
entries()
```

### 引数

なし。

### 返値

新しい[反復可能イテレーターオブジェクト](/ja/docs/Web/JavaScript/Reference/Global_Objects/Iterator)です。

## 例

### 添字と値のペアを反復処理

```js
const sum = new CSSMathSum(CSS.px(10), CSS.em(5), CSS.percent(50));

for (const [index, value] of sum.values.entries()) {
  console.log(index, value.toString());
}
// 0 "10px"
// 1 "5em"
// 2 "50%"
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSNumericArray.forEach()")}}
- {{domxref("CSSNumericArray.keys()")}}
- {{domxref("CSSNumericArray.length")}}
- {{domxref("CSSNumericArray.values()")}}
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
- [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API)
