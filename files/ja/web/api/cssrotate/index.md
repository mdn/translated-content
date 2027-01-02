---
title: CSSRotate
slug: Web/API/CSSRotate
l10n:
  sourceCommit: b7e9f482c51817d3a885e26092f8219fd0d9d278
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSRotate`** は [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Object_Model) のインターフェイスで、CSS の {{cssxref("transform")}} プロパティにおける回転関数の値を表します。

{{InheritanceDiagram}}

## コンストラクター

- {{domxref("CSSRotate.CSSRotate", "CSSRotate()")}}
  - : 新しい `CSSRotate` オブジェクトを生成します。

## インスタンスプロパティ

_親インターフェイスである {{domxref("CSSTransformComponent")}} から継承したプロパティがあります。_

- {{domxref("CSSRotate.angle", "angle")}}
  - : 回転角を表します。
- {{domxref("CSSRotate.x", "x")}}
  - : 回転軸ベクトルの x 座標を表します。
- {{domxref("CSSRotate.y", "y")}}
  - : 回転軸ベクトルの y 座標を表します。
- {{domxref("CSSRotate.z", "z")}}
  - : 回転軸ベクトルの z 座標を表します。

## インスタンスメソッド

_親インターフェイスである {{domxref("CSSTransformComponent")}} から継承したメソッドがあります。_

## 解説

**`CSSRotate`** インターフェイスは、CSS の {{cssxref("transform")}} プロパティに定義された {{cssxref("transform-function")}} のリスト内で回転関数を表すために使用します。
これには、{{cssxref("transform-function/rotate", "rotate()")}}、{{cssxref("transform-function/rotate3d", "rotate3d()")}}、{{cssxref("transform-function/rotateX", "rotateX()")}}、{{cssxref("transform-function/rotateY", "rotateY()")}}、{{cssxref("transform-function/rotateZ", "rotateZ()")}} を使用して宣言された回転が含まれます。

リスト自体は {{domxref("CSSTransformValue")}} オブジェクトで表され、反復処理して各関数を表すオブジェクトを取得できます（他の変形を表すオブジェクトも含むことがあります）。

回転は、軸ベクトル (`x`, `y`, `z`) とその軸の周りの回転角 `angle` によって定義されます。
引数 2 つのコンストラクター形式は z 軸の周りの回転の短縮形で、軸を `(0, 0, 1)` に設定します。そのため、二次元の CSS の {{cssxref("transform-function/rotate", "rotate()")}} は `rotate3d(0, 0, 1, angle)` と等価です。
引数 4 つの形式では任意の軸を指定でき、任意の三次元回転を表せます。

## 例

### 基本的な使い方

この例は `CSSRotate` を生成し、その構造とプロパティを出力します。

```js
const rotate = new CSSRotate(CSS.deg(45));

console.log(rotate); // CSSRotate {x: CSSUnitValue, y: CSSUnitValue, z: CSSUnitValue, angle: CSSUnitValue, is2D: true}
console.log(rotate.angle.value, rotate.angle.unit); // 45 "deg"
console.log(rotate.x.value, rotate.y.value, rotate.z.value); // 0 0 1
console.log(rotate.toString()); // "rotate(45deg)"
```

### 回転を増加

この例は、`CSSRotate` の使用方法を示します。

なお、例とは直接関係のない隠しログコードがあります。

#### HTML

まず、回転するボックスの要素と、それを回転させるために使用するボタンを定義します。

```html
<div id="increment-box"></div>
<button id="increment-button">15° 回転</button>
```

```html hidden
<pre id="log"></pre>
```

#### CSS

回転するボックスの CSS を以下に示します。
ボックスは最初に 15 度回転しています。

```css
#increment-box {
  width: 100px;
  height: 100px;
  margin-bottom: 1rem;
  background-color: #6666dd;
  transform: rotate(15deg);
  transition: transform 0.3s ease;
}
```

```css hidden
#log {
  height: 80px;
  overflow: scroll;
  padding: 0.5rem;
  border: 1px solid black;
}
```

#### JavaScript

```js hidden
const logElement = document.querySelector("#log");
function log(text) {
  logElement.innerText = `${logElement.innerText}${text}\n`;
  logElement.scrollTop = logElement.scrollHeight;
}
```

このコードは最初に回転するボックスへの参照を取得し、{{domxref("Element.computedStyleMap", "computedStyleMap()")}} を使用して初期の変形角を取得して出力します。

```js
const incrementBox = document.getElementById("increment-box");

let angle = incrementBox.computedStyleMap().get("transform")[0].angle.value;
log(`初期角度: ${angle}deg`);
```

次にボタンを取得し、ボタンがクリックされるたびに 15 度回転させるハンドラーを追加します。
`CSSRotate` を使用して回転を定義し、それを {{domxref("CSSTransformValue")}} に追加し、ボックスのスタイルとして設定します。

```js
const incrementButton = document.getElementById("increment-button");
incrementButton.addEventListener("click", () => {
  angle = (angle + 15) % 360;
  const rotate = new CSSRotate(CSS.deg(angle));

  incrementBox.attributeStyleMap.set(
    "transform",
    new CSSTransformValue([rotate]),
  );
  log(`角度: ${angle}deg`);
});
```

#### 結果

この例では、CSS でボックスをすでに `15deg` 回転させた状態から始めます。
ボタンをクリックして回転させてください。

{{EmbedLiveSample("回転を増加", 120, 300)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSTransformComponent")}}
- {{domxref("CSSTransformValue")}}
- {{domxref("CSSTranslate")}}
- {{domxref("CSSScale")}}
- {{domxref("CSSSkew")}}
- {{domxref("CSSSkewX")}}
- {{domxref("CSSSkewY")}}
- {{domxref("CSSPerspective")}}
- {{domxref("CSSMatrixComponent")}}
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
- [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API)
