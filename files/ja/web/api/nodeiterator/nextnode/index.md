---
title: "NodeIterator: nextNode() メソッド"
short-title: nextNode()
slug: Web/API/NodeIterator/nextNode
l10n:
  sourceCommit: bb48907e64eb4bf60f17efd7d39b46c771d220a0
---

{{APIRef("DOM")}}

**`NodeIterator.nextNode()`** メソッドは、{{domxref("NodeIterator")}} が表す集合内の次のノードを返し、集合内におけるイテレーターの位置を進めます。
`nextNode()` を最初に呼び出すと、集合内の最初のノードが返されます。

集合内に残っているノードがない場合、このメソッドは `null` を返します。

古い仕様バージョンで定められているように、古いブラウザーでは、{{domxref("NodeIterator.detach()")}} メソッドの呼び出し後にこのメソッドを呼び出すと `INVALID_STATE_ERR` {{domxref("DOMException")}} が発生する可能性があります。
最近のブラウザーでは発生しません。

## 構文

```js-nolint
nextNode()
```

### 引数

なし。

### 返値

この `NodeIterator` が表す集合内の現在のノードの次のノードを表す {{domxref("Node")}}、または現在のノードが集合内の最後のノードである場合は `null`。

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
currentNode = nodeIterator.nextNode(); // 次のノードを返す
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- このメソッドが属するインターフェイス: {{domxref("NodeIterator")}}
