---
title: "CSSPerspective: CSSPerspective() コンストラクター"
short-title: CSSPerspective()
slug: Web/API/CSSPerspective/CSSPerspective
l10n:
  sourceCommit: ca4b3f28ed0e1ae9817e84a2eab11c2184a0603b
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSPerspective()`** コンストラクターは、CSS の個々の {{CSSXRef("transform")}} プロパティの {{cssxref("transform-function/perspective", "perspective()")}} 値を表す新しい {{domxref("CSSPerspective")}} オブジェクトを生成します。

## 構文

```js-nolint
new CSSPerspective(length)
```

### 引数

- {{domxref("CSSPerspective.length", "length")}}
  - : 生成する {{domxref("CSSPerspective")}} オブジェクトの z=0 からの距離の値です。
    これは {{cssxref("length")}} である必要があります。

### 例外

- {{jsxref("TypeError")}}
  - : `CSSPerspective.length` の値が存在するものの、{{cssxref("length")}} ではない場合に発生します。

## 例

未作成。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
