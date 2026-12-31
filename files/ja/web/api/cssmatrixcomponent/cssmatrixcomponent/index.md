---
title: "CSSMatrixComponent: CSSMatrixComponent() コンストラクター"
short-title: CSSMatrixComponent()
slug: Web/API/CSSMatrixComponent/CSSMatrixComponent
l10n:
  sourceCommit: 793b293c6c43b480bf060c2f98ca9240712f461e
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSMatrixComponent()`** コンストラクターは、CSS の個々の {{CSSXRef("transform")}} プロパティの {{cssxref("transform-function/matrix", "matrix()")}} 値および {{cssxref("transform-function/matrix3d", "matrix3d()")}} 値を表す新しい {{domxref("CSSMatrixComponent")}} オブジェクトを生成します。

## 構文

```js-nolint
new CSSMatrixComponent(matrix)
new CSSMatrixComponent(matrix, options)
```

### 引数

- {{domxref("CSSMatrixComponent.matrix", "matrix")}}
  - : 二次元または三次元の行列です。
- `options` {{optional_inline}}
  - : 次のプロパティを持つオブジェクトです。
    - `is2D`
      - : 生成される `CSSMatrixComponent` を二次元行列として扱うかどうかを示す論理値です。省略した場合、`matrix` 自身の {{domxref("DOMMatrixReadOnly.is2D", "is2D")}} プロパティの値がデフォルトになります。

## 例

未作成。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
