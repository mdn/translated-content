---
title: "CSSScale: CSSScale() コンストラクター"
short-title: CSSScale()
slug: Web/API/CSSScale/CSSScale
l10n:
  sourceCommit: 285179734bb0505a755c76aa556b6cb12d81b643
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSScale()`** コンストラクターは、CSS の個々の {{CSSXRef("transform")}} プロパティの {{cssxref("transform-function/scale", "scale()")}} 値および {{cssxref("transform-function/scale3d", "scale3d()")}} 値を表す新しい {{domxref("CSSScale")}} オブジェクトを生成します。

## 構文

```js-nolint
new CSSScale(x, y)
new CSSScale(x, y, z)
```

### 引数

- {{domxref("CSSScale.x", "x")}}
  - : 生成する {{domxref("CSSScale")}} オブジェクトの x 軸の値です。
    これは数値（`unit: "number"` の {{domxref("CSSUnitValue")}} にラップされます）または {{domxref("CSSNumericValue")}} のいずれかである必要があります。
- {{domxref("CSSScale.y", "y")}}
  - : 生成する {{domxref("CSSScale")}} オブジェクトの y 軸の値です。
    これは数値（`unit: "number"` の {{domxref("CSSUnitValue")}} にラップされます）または {{domxref("CSSNumericValue")}} のいずれかである必要があります。
- {{domxref("CSSScale.z", "z")}} {{optional_inline}}
  - : 生成する {{domxref("CSSScale")}} オブジェクトの z 軸の値です。
    これは数値（`unit: "number"` の {{domxref("CSSUnitValue")}} にラップされます）または {{domxref("CSSNumericValue")}} のいずれかである必要があります。値が渡された場合、`is2D` の値は `false` に設定されます。

## 例

未作成。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
