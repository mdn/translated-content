---
title: "CSSRotate: CSSRotate() コンストラクター"
short-title: CSSRotate()
slug: Web/API/CSSRotate/CSSRotate
l10n:
  sourceCommit: ca4b3f28ed0e1ae9817e84a2eab11c2184a0603b
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSRotate()`** コンストラクターは、CSS の個々の {{cssxref("transform")}} プロパティの {{cssxref("transform-function/rotate", "rotate()")}} 値を表す新しい {{domxref("CSSRotate")}} オブジェクトを生成します。

特定の角度での二次元回転、または特定の軸の周りの角度による三次元回転として指定できます。

## 構文

```js-nolint
new CSSRotate(angle)
new CSSRotate(x, y, z, angle)
```

### 引数

- {{domxref("CSSRotate.angle", "angle")}}
  - : 生成される {{domxref("CSSRotate")}} オブジェクトの回転角の値です。
    これは {{domxref("CSSNumericValue")}} である必要があります。
- {{domxref("CSSRotate.x", "x")}} {{optional_inline}}
  - : 生成される {{domxref("CSSRotate")}} オブジェクトの回転軸ベクトルの x 座標を示す数値または {{domxref("CSSNumericValue")}} 値です。
    三次元回転を生成する場合にのみ使用され、必須です。引数 2 つの形式は、z 軸である回転軸 `(0, 0, 1)` を暗示します。
- {{domxref("CSSRotate.y", "y")}} {{optional_inline}}
  - : 生成される {{domxref("CSSRotate")}} オブジェクトの回転軸ベクトルの y 座標を示す数値または {{domxref("CSSNumericValue")}} 値です。
    三次元回転を生成する場合にのみ使用され、必須です。
- {{domxref("CSSRotate.z", "z")}} {{optional_inline}}
  - : 生成される {{domxref("CSSRotate")}} オブジェクトの回転軸ベクトルの z 座標を示す数値または {{domxref("CSSNumericValue")}} 値です。
    三次元回転を生成する場合にのみ使用され、必須です。

### 例外

- {{jsxref("TypeError")}}
  - : `angle` プロパティの値が [`<angle>`](/ja/docs/Web/CSS/Reference/Values/angle) 値でない場合、または `CSSRotate.x`、`CSSRotate.y`、`CSSRotate.z` が [`<number>`](/ja/docs/Web/CSS/Reference/Values/number) 値でない場合に発生します。

## 例

### 二次元回転の生成

引数 2 つの形式は角度のみを受け取り、z 軸の周りの回転を暗示します（`rotate3d(0, 0, 1, angle)` と等価です）。

```js
const rotate2D = new CSSRotate(CSS.deg(45));

console.log(rotate2D.is2D); // true
console.log(rotate2D.toString()); // "rotate(45deg)"
```

### 三次元回転の生成

引数 4 つの形式は、回転軸の座標に続けて角度を受け取ります。

```js
const rotate3D = new CSSRotate(1, 1, 0, CSS.deg(45));

console.log(rotate3D.is2D); // false
console.log(rotate3D.toString()); // "rotate3d(1, 1, 0,45deg)"
```

### 無効な角度の処理

```js
try {
  const rotate = new CSSRotate(CSS.px(45));
} catch (e) {
  console.log(e); // TypeError: px is not an angle
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSRotate.angle")}}
- {{domxref("CSSRotate.x")}}
- {{domxref("CSSRotate.y")}}
- {{domxref("CSSRotate.z")}}
- {{domxref("CSSTransformComponent")}}
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
- [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API)
