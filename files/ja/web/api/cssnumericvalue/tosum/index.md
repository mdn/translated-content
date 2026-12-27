---
title: "CSSNumericValue: toSum() メソッド"
short-title: toSum()
slug: Web/API/CSSNumericValue/toSum
l10n:
  sourceCommit: 3e9a4ed4d90d0b1793999940290293df7feebba2
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`toSum()`** は {{domxref("CSSNumericValue")}} インターフェイスのメソッドで、指定された単位の {{domxref("CSSUnitValue")}} オブジェクトを項として持つ {{domxref("CSSMathSum")}} に `CSSNumericValue` を変換します。

## 構文

```js-nolint
toSum()
toSum(unit1)
toSum(unit1, unit2)
toSum(unit1, unit2, /* …, */ unitN)
```

### 引数

- `unit1`、…、`unitN` {{optional_inline}}
  - : `"px"` や `"percent"` のように、結果の項に使用する単位名を指定する文字列です。

### 返値

項がすべて `CSSUnitValue` オブジェクトである {{domxref("CSSMathSum")}} です。

### 例外

- `SyntaxError` {{domxref("DOMException")}}
  - : `unit1`、…、`unitN` のいずれかが有効な CSS 単位でない場合に発生します。
- {{jsxref("TypeError")}}
  - : 次の場合に発生します。
    - 値を単一の値の和として表せない場合。
      例えば、`CSS.px(1).mul(CSS.s(1))` のように二つの単位を乗算する項は、`CSSUnitValue` として表せません。
    - 単位を指定したとき、値に指定された単位のいずれにも変換できない項が含まれる場合。例えば、`"px"` のみを指定した場合の `em` の項です。
    - 指定された単位を互いに加算できない場合。例えば、`"px"` と `"s"` です。

## 解説

このメソッドは最初に、{{domxref("CSSNumericValue.to()", "to()")}} と同様に、同じ単位に変換できる `CSSNumericValue` の項を結合します。
例えば、`1px` と `1in` は `97px` に結合されます。

単位を指定した場合、結果には指定された順序で単位ごとに項が一つずつ含まれます。
値のそれぞれの項は、互換性のある単位に変換されます。
指定された単位に変換できる項がない場合、結果ではその単位の値が `0` の項になります。
例えば、`CSS.px(1).toSum("px", "percent")` は `calc(1px + 0%)` を返します。

単位を指定しない場合、結合後に残る単位ごとに項が一つずつ含まれます。
項は単位名でアルファベット順に並べ替えられます。`%` の名前は `"percent"` です。
例えば、`calc(10px + 2em + 5px)` は `calc(2em + 15px)` になります。

## 例

### 和を特定の単位に変換

```js
const value = CSS.px(100).add(CSS.percent(10)).add(CSS.in(1));
console.log(value.toString()); // "calc(100px + 10% + 1in)"
console.log(value.toSum("px", "percent").toString()); // "calc(196px + 10%)"

console.log(CSS.px(1).toSum("px", "percent").toString()); // "calc(1px + 0%)"
```

### 和を簡略化

単位を指定しない場合、同じ単位の項が結合され、項が単位名で並べ替えられます。

```js
const value = CSS.px(10).add(CSS.em(2), CSS.px(5));
console.log(value.toString()); // "calc(10px + 2em + 5px)"
console.log(value.toSum().toString()); // "calc(2em + 15px)"
```

### 変換できない値

`em` の項を持つ和は、`px` のみに変換できません。

```js
try {
  CSS.px(1).add(CSS.em(1)).toSum("px");
} catch (e) {
  console.log(e instanceof TypeError); // true
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSNumericValue.to()")}}
- {{domxref("CSSMathSum")}}
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
