---
title: "CSSUnitValue: CSSUnitValue() コンストラクター"
short-title: CSSUnitValue()
slug: Web/API/CSSUnitValue/CSSUnitValue
l10n:
  sourceCommit: dd7010ad7ca5647b43f68b66578835b974bf4e70
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSUnitValue()`** コンストラクターは、単一の単位型を持つ値を表す新しい {{domxref("CSSUnitValue")}} オブジェクトを生成します。
例えば、"42px" は `CSSNumericValue` で表されます。

## 構文

```js-nolint
new CSSUnitValue(value, unit)
```

### 引数

- `value`
  - : 単位の数を表す数値です。
- `unit`
  - : 単位の型を示す文字列です。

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

- {{domxref('CSSUnitValue.unit')}}
- {{domxref('CSSUnitValue.value')}}
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
- [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API)
