---
title: "CSSRotate: angle プロパティ"
short-title: angle
slug: Web/API/CSSRotate/angle
l10n:
  sourceCommit: b9426971d8a2176ad015a0fd01df59ec79760898
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`angle`** は {{domxref("CSSRotate")}} インターフェイスのプロパティで、回転角を表します。
正の角度は時計回りの回転、負の角度は反時計回りの回転を表します。

## 値

{{domxref("CSSNumericValue")}} です。

## 例

### 回転角の読み取りと設定

```js
const rotate = new CSSRotate(CSS.deg(45));

console.log(rotate.angle.value); // 45
console.log(rotate.angle.unit); // "deg"

rotate.angle = CSS.deg(90);
console.log(rotate.toString()); // "rotate(90deg)"
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSRotate.CSSRotate", "CSSRotate()")}}
- {{domxref("CSSRotate.x")}}
- {{domxref("CSSRotate.y")}}
- {{domxref("CSSRotate.z")}}
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
- [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API)
