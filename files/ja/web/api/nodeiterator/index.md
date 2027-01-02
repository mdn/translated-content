---
title: NodeIterator
slug: Web/API/NodeIterator
l10n:
  sourceCommit: 30ae43a0c98ab92f750fd571d7a3a8ee8b15b4c0
---

{{APIRef("DOM")}}

**`NodeIterator`** インターフェイスは、文書内の順序で DOM のサブツリー内のノードを走査するイテレーターを表します。

`NodeIterator` は、次のように {{domxref("Document.createNodeIterator()")}} メソッドを使用して作成できます。

```js
const nodeIterator = document.createNodeIterator(root, whatToShow, filter);
```

## インスタンスプロパティ

_このインターフェイスが継承するプロパティはありません。_

- {{domxref("NodeIterator.root")}} {{readonlyInline}}
  - : `NodeIterator` を作成したときに指定したルートノードを表す {{domxref("Node")}} を返します。
- {{domxref("NodeIterator.whatToShow")}} {{readonlyInline}}
  - : `unsigned long` のビットマスクで、照合する {{domxref("Node")}} の型を返します。一致しないノードはスキップされますが、関連する子ノードが含まれる場合があります。

- {{domxref("NodeIterator.filter")}} {{readonlyInline}}
  - : 関連するノードを選択するために使用した `NodeFilter` を返します。
- {{domxref("NodeIterator.referenceNode")}} {{readonlyInline}}
  - : イテレーターが結び付けられている {{domxref("Node")}} を返します。
- {{domxref("NodeIterator.pointerBeforeReferenceNode")}} {{readonlyInline}}
  - : `NodeIterator` が {{domxref("NodeIterator.referenceNode")}} の_前_にアンカーされているかどうかを示す論理値を返します。`false` の場合は、リファレンスノードの_後_にアンカーされていることを示します。

## インスタンスメソッド

_このインターフェイスが継承するメソッドはありません。_

- {{domxref("NodeIterator.detach()")}} {{deprecated_inline}}
  - : 古いメソッドで、現在は効果がありません。
    以前は、`NodeIterator` を破棄済みとしてマークし、ガベージコレクションで回収できるようにするために使用されました。
- {{domxref("NodeIterator.previousNode()")}}
  - : 文書内で前の {{domxref("Node")}} を返します。ノードがない場合は `null` を返します。
- {{domxref("NodeIterator.nextNode()")}}
  - : 文書内で次の {{domxref("Node")}} を返します。ノードがない場合は `null` を返します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- 作成メソッド: {{domxref("Document.createNodeIterator()")}}
- 関連インターフェイス: {{domxref("TreeWalker")}}
