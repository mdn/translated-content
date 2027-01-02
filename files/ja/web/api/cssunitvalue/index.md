---
title: CSSUnitValue
slug: Web/API/CSSUnitValue
l10n:
  sourceCommit: 793b293c6c43b480bf060c2f98ca9240712f461e
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSUnitValue`** は [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API) のインターフェイスで、単一の[単位型](/ja/docs/Web/CSS/Guides/Values_and_units#単位)を持つ値を表します。

例えば、値 `42px` ({{cssxref("&lt;dimension&gt;")}}) は `CSSNumericValue` で表されます。

{{InheritanceDiagram}}

## コンストラクター

- {{domxref("CSSUnitValue.CSSUnitValue", "CSSUnitValue()")}}
  - : 新しい `CSSUnitValue` オブジェクトを生成します。

## インスタンスプロパティ

- {{domxref('CSSUnitValue.value')}}
  - : 単位の数を表す数値です。
    `42px` を表す `CSSNumericValue` の場合、これは `42` になります。
- {{domxref('CSSUnitValue.unit')}} {{ReadOnlyInline}}
  - : 単位の型を示す文字列を返します。`42px` を表す `CSSNumericValue` の場合、これは `"px"` になります。

## 静的メソッド

親インターフェイスである {{DOMxRef("CSSNumericValue")}} からメソッドを継承しています。

## インスタンスメソッド

親インターフェイスである {{DOMxRef("CSSNumericValue")}} からメソッドを継承しています。

## 例

### 基本的な使い方

以下は、個別の `CSSUnitValue` コンストラクターから {{domxref("CSSPositionValue")}} を生成する方法を示しています。

```js
let pos = new CSSPositionValue(
  new CSSUnitValue(5, "px"),
  new CSSUnitValue(10, "px"),
);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [CSS 数値データ型](/ja/docs/Web/CSS/Guides/Values_and_units/Numeric_data_types)
- [CSS の値と単位](/ja/docs/Web/CSS/Guides/Values_and_units)（利用可能なすべての単位とデータ型の一覧）
