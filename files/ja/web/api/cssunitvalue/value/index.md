---
title: "CSSUnitValue: value プロパティ"
short-title: value
slug: Web/API/CSSUnitValue/value
l10n:
  sourceCommit: dd7010ad7ca5647b43f68b66578835b974bf4e70
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`value`** は {{domxref("CSSUnitValue")}} インターフェイスのプロパティで、単位の数を表します。

## 値

数値です。

## 例

### 基本的な使い方

以下のコードは、個別の `CSSUnitValue` コンストラクターから {{domxref("CSSPositionValue")}} を生成し、`CSSUnitValue.value` を照会します。

```js
const pos = new CSSPositionValue(
  new CSSUnitValue(5, "px"),
  new CSSUnitValue(10, "px"),
);

console.log(pos.x.value); // 5
console.log(pos.y.value); // 10
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref('CSSUnitValue.unit')}}
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
- [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API)
