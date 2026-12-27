---
title: CSSNumericArray
slug: Web/API/CSSNumericArray
l10n:
  sourceCommit: e03cdadd99259770aefef875de5a988aeda6aff0
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSNumericArray`** は [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Object_Model) のインターフェイスで、{{domxref("CSSNumericValue")}} を基にしたオブジェクトの反復可能オブジェクトを表します。

この型のオブジェクトは、{{domxref("CSSMathSum")}}、{{domxref("CSSMathProduct")}}、{{domxref("CSSMathMin")}}、{{domxref("CSSMathMax")}} の `values` プロパティにおいて、数学演算のオペランドを表すために使用されます。

項目には添字 (`array[0]`) でアクセスでき、反復可能オブジェクトであるため、{{jsxref("Statements/for...of", "for...of")}} ループまたはスプレッド構文で使用できます。

## インスタンスプロパティ

- {{domxref("CSSNumericArray.length")}} {{ReadOnlyInline}}
  - : オブジェクト内の項目数を返します。

## インスタンスメソッド

- {{domxref("CSSNumericArray.entries()")}}
  - : オブジェクト内の各項目について `[index, value]` のペアを返す新しい配列イテレーターを返します。
- {{domxref("CSSNumericArray.forEach()")}}
  - : オブジェクト内の各項目について、指定された関数を一度ずつ実行します。
- {{domxref("CSSNumericArray.keys()")}}
  - : オブジェクト内の各項目の添字を返す新しい配列イテレーターを返します。
- {{domxref("CSSNumericArray.values()")}}
  - : オブジェクト内の各項目を返す新しい配列イテレーターを返します。

## 例

### `CSSMathSum` の項を読み取る

{{domxref("CSSMathSum")}} の `values` プロパティは、和の項を含む `CSSNumericArray` です。
この例では `CSSMathSum` を生成し、`length`、添字アクセス、反復処理を使用して `values` を読み取ります。

```js
const sum = new CSSMathSum(CSS.px(10), CSS.em(5), CSS.percent(50));
const values = sum.values;

console.log(values.length); // 3
console.log(values[0]); // CSSUnitValue {value: 10, unit: "px"}

for (const value of values) {
  console.log(value.toString());
}
// "10px"
// "5em"
// "50%"
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSMathSum")}}
- {{domxref("CSSMathProduct")}}
- {{domxref("CSSMathMin")}}
- {{domxref("CSSMathMax")}}
- {{domxref("CSSNumericValue")}}
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
- [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API)
