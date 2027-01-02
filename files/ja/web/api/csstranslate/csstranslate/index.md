---
title: "CSSTranslate: CSSTranslate() コンストラクター"
short-title: CSSTranslate()
slug: Web/API/CSSTranslate/CSSTranslate
l10n:
  sourceCommit: ca4b3f28ed0e1ae9817e84a2eab11c2184a0603b
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSTranslate()`** コンストラクターは、CSS の個々の {{CSSXRef("transform")}} プロパティの {{cssxref("transform-function/translate", "translate()")}} 値を表す新しい {{domxref("CSSTranslate")}} オブジェクトを生成します。

## 構文

```js-nolint
new CSSTranslate(x, y)
new CSSTranslate(x, y, z)
```

### 引数

- {{domxref("CSSTranslate.x", "x")}}
  - : 生成する {{domxref("CSSTranslate")}} オブジェクトの x 軸の値です。
    これは {{cssxref("length-percentage")}} である必要があります。
- {{domxref("CSSTranslate.y", "y")}}
  - : 生成する {{domxref("CSSTranslate")}} オブジェクトの y 軸の値です。
    これは {{cssxref("length-percentage")}} である必要があります。
- {{domxref("CSSTranslate.z", "z")}} {{optional_inline}}
  - : 生成する {{domxref("CSSTranslate")}} オブジェクトの z 軸の値です。
    これは {{cssxref("length")}} である必要があります。

    `z` 軸に値が渡された場合は、三次元座標変換になります。
    `is2D` の値は `false` に設定されます。

### 例外

- {{jsxref("TypeError")}}
  - : `CSSTranslate.x` または `CSSTranslate.y` の値が {{cssxref("length-percentage")}} でない場合、または `CSSTranslate.z` の値が存在するものの {{cssxref("length")}} でない場合に発生します。

## 例

未作成。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
