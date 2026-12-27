---
title: "NodeIterator: referenceNode プロパティ"
short-title: referenceNode
slug: Web/API/NodeIterator/referenceNode
l10n:
  sourceCommit: acfe8c9f1f4145f77653a2bc64a9744b001358dc
---

{{APIRef("DOM")}}

**`NodeIterator.referenceNode`** 読み取り専用プロパティは、イテレーターがアンカーされている {{domxref("Node")}} を返します。新しいノードが挿入されても、このプロパティで指定されたリファレンスノードにアンカーされたままになります。

## 値

{{domxref("Node")}} オブジェクトです。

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
node = nodeIterator.referenceNode;
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- このプロパティが属するインターフェイス: {{domxref("NodeIterator")}}
