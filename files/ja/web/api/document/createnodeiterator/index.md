---
title: "Document: createNodeIterator() メソッド"
short-title: createNodeIterator()
slug: Web/API/Document/createNodeIterator
l10n:
  sourceCommit: acfe8c9f1f4145f77653a2bc64a9744b001358dc
---

{{APIRef("DOM")}}

**`Document.createNodeIterator()`** メソッドは、新しい [`NodeIterator`](/ja/docs/Web/API/NodeIterator) オブジェクトを返します。

## 構文

```js-nolint
createNodeIterator(root)
createNodeIterator(root, whatToShow)
createNodeIterator(root, whatToShow, filter)
```

### 引数

- `root`
  - : {{ domxref("NodeIterator") }} の走査を開始するルートノードです。

- `whatToShow` {{optional_inline}}
  - : オプションの `unsigned long` 値で、 `NodeFilter` の定数プロパティを組み合わせて作られたビットマスクを表します。
    これは特定の種類のノードを絞り込みするのに便利な方法です。既定値は `0xFFFFFFFF` で、 `SHOW_ALL` 定数を表します。

    | 定数                                                     | 数値         | 説明                                                      |
    | -------------------------------------------------------- | ------------ | --------------------------------------------------------- |
    | `NodeFilter.SHOW_ALL`                                    | `0xFFFFFFFF` | すべてのノードを表示します。                              |
    | `NodeFilter.SHOW_ATTRIBUTE`                              | `0x2`        | {{domxref("Attr")}} ノードを表示します。                  |
    | `NodeFilter.SHOW_CDATA_SECTION`                          | `0x8`        | {{domxref("CDATASection")}} ノードを表示します。          |
    | `NodeFilter.SHOW_COMMENT`                                | `0x80`       | {{domxref("Comment")}} ノードを表示します。               |
    | `NodeFilter.SHOW_DOCUMENT`                               | `0x100`      | {{domxref("Document")}} ノードを表示します。              |
    | `NodeFilter.SHOW_DOCUMENT_FRAGMENT`                      | `0x400`      | {{domxref("DocumentFragment")}} ノードを表示します。      |
    | `NodeFilter.SHOW_DOCUMENT_TYPE`                          | `0x200`      | {{domxref("DocumentType")}} ノードを表示します。          |
    | `NodeFilter.SHOW_ELEMENT`                                | `0x1`        | {{domxref("Element")}} ノードを表示します。               |
    | `NodeFilter.SHOW_ENTITY` {{deprecated_inline}}           | `0x20`       | 古いもので、現在は無効です。                              |
    | `NodeFilter.SHOW_ENTITY_REFERENCE` {{deprecated_inline}} | `0x10`       | 古いもので、現在は無効です。                              |
    | `NodeFilter.SHOW_NOTATION` {{deprecated_inline}}         | `0x800`      | 古いもので、現在は無効です。                              |
    | `NodeFilter.SHOW_PROCESSING_INSTRUCTION`                 | `0x40`       | {{domxref("ProcessingInstruction")}} ノードを表示します。 |
    | `NodeFilter.SHOW_TEXT`                                   | `0x4`        | {{domxref("Text")}} ノードを表示します。                  |

    > [!NOTE]
    > `NodeFilter.SHOW_ATTRIBUTE` 定数は、ルートが属性ノードである場合にのみ有効です。`Attr` ノードの親は常に `null` であるため、{{DOMXref("TreeWalker.nextNode()")}} と {{DOMXref("TreeWalker.previousNode()")}} は `Attr` ノードを返しません。`Attr` ノードを走査するには、{{DOMXref("Element.attributes")}} を使用してください。

- `filter` {{optional_inline}}
  - : コールバック関数または `acceptNode()` メソッドを持つオブジェクトです。この関数またはメソッドは、ルートを基点とするサブツリー内の各ノードに対して、whatToShow フラグによって含まれると受け入れられたノードかどうかを判定するために呼び出され、反復可能ノードのリストに含めるかを決定します。このメソッドは `NodeFilter.FILTER_ACCEPT`、`NodeFilter.FILTER_REJECT`、`NodeFilter.FILTER_SKIP` のいずれかを返す必要があります。[例](#例)を参照してください。

    `createNodeIterator` の場合、`NodeFilter.FILTER_REJECT` と `NodeFilter.FILTER_SKIP` の値は等価です。このノードは反復可能ノードのリストに含まれませんが、その子ノードは引き続き反復されます。

### 返値

新しい [`NodeIterator`](/ja/docs/Web/API/NodeIterator) オブジェクトです。

## 例

```js
const nodeIterator = document.createNodeIterator(
  document.body,
  NodeFilter.SHOW_ELEMENT,
  (node) =>
    node.nodeName.toLowerCase() === "p"
      ? NodeFilter.FILTER_ACCEPT
      : NodeFilter.FILTER_REJECT,
);
const pars = [];
let currentNode;

while ((currentNode = nodeIterator.nextNode())) {
  pars.push(currentNode);
}
```

同じ動作ですが、`acceptNode()` メソッドを持つオブジェクトを使用しています。

```js
const nodeIterator = document.createNodeIterator(
  document.body,
  NodeFilter.SHOW_ELEMENT,
  {
    acceptNode(node) {
      return node.nodeName.toLowerCase() === "p"
        ? NodeFilter.FILTER_ACCEPT
        : NodeFilter.FILTER_REJECT;
    },
  },
);
const pars = [];
let currentNode;

while ((currentNode = nodeIterator.nextNode())) {
  pars.push(currentNode);
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
