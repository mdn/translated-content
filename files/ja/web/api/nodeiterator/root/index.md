---
title: "NodeIterator: root プロパティ"
short-title: root
slug: Web/API/NodeIterator/root
l10n:
  sourceCommit: acfe8c9f1f4145f77653a2bc64a9744b001358dc
---

{{APIRef("DOM")}}

**`NodeIterator.root`** 読み取り専用プロパティは、{{DOMxref("NodeIterator")}} が走査する対象のルートである {{DOMxref("Node")}} を表します。

## 値

{{DOMxref("Node")}} オブジェクトです。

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
root = nodeIterator.root; // この場合は document.body
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- このプロパティが属するインターフェイス: {{domxref("NodeIterator")}}
