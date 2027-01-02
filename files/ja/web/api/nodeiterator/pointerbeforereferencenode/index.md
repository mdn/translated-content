---
title: "NodeIterator: pointerBeforeReferenceNode プロパティ"
short-title: pointerBeforeReferenceNode
slug: Web/API/NodeIterator/pointerBeforeReferenceNode
l10n:
  sourceCommit: 56c76424a5edb45f6716ac4ee48861dac8e7ae38
---

{{APIRef("DOM")}}

**`NodeIterator.pointerBeforeReferenceNode`** は読み取り専用プロパティで、`NodeFilter` が {{domxref("NodeIterator.referenceNode")}} プロパティで示されるアンカーノードの前（この値が `true` の場合）または後（この値が `false` の場合）にアンカーされているかを示す論理値のフラグを返します。

## 値

論理値です。

## 例

```js
const nodeIterator = document.createNodeIterator(
  document.body,
  NodeFilter.SHOW_ELEMENT,
  {
    acceptNode(node) {
      return NodeFilter.FILTER_ACCEPT;
    },
  },
);
flag = nodeIterator.pointerBeforeReferenceNode;
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- このプロパティが属するインターフェイス: {{domxref("NodeIterator")}}
