---
title: "CSSUnitValue: unit プロパティ"
short-title: unit
slug: Web/API/CSSUnitValue/unit
l10n:
  sourceCommit: 875807e56bc01cc7cb65b1d2217de5b9dfa476d9
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`unit`** は {{domxref("CSSUnitValue")}} インターフェイスの読み取り専用プロパティで、[単位型](/ja/docs/Web/CSS/Guides/Values_and_units#単位)を示す文字列を返します。

## 値

`"em"`、`"px"`、`"percent"` など、単位の型を示す文字列です。

## 例

### 基本的な使い方

以下のコードは、個別の `CSSUnitValue` コンストラクターから {{domxref("CSSPositionValue")}} を生成し、`CSSUnitValue.unit` を照会します。

```js
const pos = new CSSPositionValue(
  new CSSUnitValue(5, "px"),
  new CSSUnitValue(10, "em"),
);

console.log(pos.x.unit); // "px"
console.log(pos.y.unit); // "em"
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref('CSSUnitValue.value')}}
- [CSS 数値データ型](/ja/docs/Web/CSS/Guides/Values_and_units/Numeric_data_types)
- [CSS の値と単位](/ja/docs/Web/CSS/Guides/Values_and_units)（利用可能なすべての単位型の一覧）
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
- [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API)
