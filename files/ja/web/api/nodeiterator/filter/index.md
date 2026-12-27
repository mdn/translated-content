---
title: "NodeIterator: filter プロパティ"
short-title: filter
slug: Web/API/NodeIterator/filter
l10n:
  sourceCommit: 56c76424a5edb45f6716ac4ee48861dac8e7ae38
---

{{APIRef("DOM")}}

**`NodeIterator.filter`** は読み取り専用プロパティで、ノードを選別するために使用される `acceptNode(node)` メソッドを実装するオブジェクトである `NodeFilter` オブジェクトを返します。

{{domxref("NodeIterator")}} の作成時には、フィルターオブジェクトが第三引数として渡され、オブジェクトのメソッド `acceptNode(node)` がすべてのノードに対して呼び出され、受け入れるかどうかが判定されます。
この関数は、ノードを受け入れる場合は定数 `NodeFilter.FILTER_ACCEPT` を、ノードを拒否する場合は定数 `NodeFilter.FILTER_REJECT` を返す必要があります。

## 値

`NodeFilter` オブジェクトです。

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
nodeFilter = nodeIterator.filter;
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- このプロパティが属するインターフェイス: {{domxref("NodeIterator")}}
