---
title: "CSSRotate: z プロパティ"
short-title: z
slug: Web/API/CSSRotate/z
l10n:
  sourceCommit: b9426971d8a2176ad015a0fd01df59ec79760898
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`z`** は {{domxref("CSSRotate")}} インターフェイスのプロパティで、回転軸を示すベクトルの z 座標を表します。

## 値

{{domxref("CSSNumericValue")}} です。数値に設定すると、`unit: "number"` の {{domxref("CSSUnitValue")}} にラップされます。

## 例

### 回転軸の読み取りと設定

```js
const rotate = new CSSRotate(1, 1, 0, CSS.deg(45));

console.log(rotate.z.value); // 0

rotate.z = 1;
console.log(rotate.z); // CSSUnitValue {value: 1, unit: "number"}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSRotate.CSSRotate", "CSSRotate()")}}
- {{domxref("CSSRotate.x")}}
- {{domxref("CSSRotate.y")}}
- {{domxref("CSSRotate.angle")}}
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
- [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API)
