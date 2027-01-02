---
title: "CSSRotate: y プロパティ"
short-title: y
slug: Web/API/CSSRotate/y
l10n:
  sourceCommit: b9426971d8a2176ad015a0fd01df59ec79760898
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`y`** は {{domxref("CSSRotate")}} インターフェイスのプロパティで、回転軸を示すベクトルの y 座標を表します。

## 値

{{domxref("CSSNumericValue")}} です。数値に設定すると、`unit: "number"` の {{domxref("CSSUnitValue")}} にラップされます。

## 例

### 回転軸の読み取りと設定

```js
const rotate = new CSSRotate(1, 1, 0, CSS.deg(45));

console.log(rotate.y.value); // 1

rotate.y = 0;
console.log(rotate.y); // CSSUnitValue {value: 0, unit: "number"}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSRotate.CSSRotate", "CSSRotate()")}}
- {{domxref("CSSRotate.x")}}
- {{domxref("CSSRotate.z")}}
- {{domxref("CSSRotate.angle")}}
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
- [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API)
